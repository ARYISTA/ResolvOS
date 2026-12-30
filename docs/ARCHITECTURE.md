# Architecture

**Last reviewed:** 2026-12-21.

**Design rule:** the LLM recommends, deterministic controls validate, and the transaction service executes.

## 1. Components

```
Browser ── HTTPS/REST + WebSocket (JWT) ──► Spring Boot backend ──► PostgreSQL 16 + pgvector (RLS)
                                               │   ▲
                       gRPC Resolve/Resume     │   │  gRPC callbacks (5)
                       + service token         ▼   │  + service token
                                            Python LangGraph engine ──► SQLite checkpoints
                                                                     └─► LLM provider (mock | OpenAI-compatible | Ollama)
```

| Component | Folder | Technology | Responsibility |
|---|---|---|---|
| Frontend | `frontend` | Next.js 16, React 19, Zod 4, TanStack Query | Case creation, live case timeline, review queue, policies, audit log. Mock mode for offline demos. |
| Backend | `backend` | Spring Boot 4.1.1, Java 21, JPA, Flyway V1–V9, Spring gRPC | Owner of all state and all money movement: tenants, auth, cases, validation, enforcement, refunds, outbox, audit, WebSockets |
| Engine | `engine` | Python 3.12, LangGraph, gRPC, Pydantic, uv | 8-node workflow. Makes the LLM calls and asks the backend for every fact, check and payment. |
| Simulated engine | backend, profile `!grpc` | Java | The same workflow, in process, for demos without Python |

## 2. Case workflow

Nodes: `INTAKE → VALIDATION → POLICY_RETRIEVAL → DECISION → RISK → ENFORCEMENT → (EXECUTION | HUMAN_REVIEW | end)`, with `HUMAN_REVIEW → (EXECUTION | end)`.

1. **Create** (`POST /api/tickets`): the customer and transaction must belong to the caller's tenant and to each other. The amount needs at most 2 decimals.
2. **Resolve:** the ticket moves `RECEIVED → PROCESSING` atomically, and a `RESOLVE_REQUESTED` event is written to `outbox_events` in the same transaction.
3. **Outbox poller:** claims one event at a time (`UPDATE … FOR UPDATE SKIP LOCKED`, 300 s lease, at most 5 attempts) and calls the engine.
   - Events whose case has moved on are skipped.
   - A poller that lost its lease cannot finish the event.
   - After the last attempt, the case is marked `FAILED` and can be retried.
4. **Engine** (gRPC stream): emits node events. The backend stores and broadcasts them over `/ws/cases/{id}`. Facts come only from callbacks:
   - `GetCaseContext`
   - `ValidateCase`: 5 checks, including earlier refunds on the same transaction.
   - `SearchPolicyChunks`: pgvector.
5. **Decision:** the LLM output must cite retrieved clauses. Otherwise the engine abstains with `NEEDS_INFO` and confidence 0.
6. **Enforcement** (`EnforceDecision`): `EnforcementService` runs the 7-rule Policy Enforcement Point on facts recomputed from the database.
   - Unknown decisions, risk levels or amounts DENY or ESCALATE.
   - The case must be `PROCESSING`, and the amount may not exceed the request.
   - An ALLOW is stored **with its exact amount** (`enforcement_results.authorized_amount`).
7. **Human review:** on ESCALATE, the case waits as `AWAITING_HUMAN`.
   - One reviewer wins (conditional `UPDATE`); others get 409.
   - The decision is written to the outbox as `RESUME_REQUESTED`.
   - Retrying a decided case replays the decision; it never asks the AI again.
8. **Execution** (`ExecuteRefund` → `RefundService`): the backend pays only the human-approved amount, or, without a review, the ALLOW amount.
   - **Reserve** (transaction 1): tenant, customer and transaction locked; cumulative limits checked; `PENDING` row with idempotency key `refund:{ticket}` committed.
   - **Pay** (transaction 2): gateway called; the row becomes `SUCCESS` or `FAILED`.
   - A timeout or crash leaves it `PENDING`. It still counts towards limits, and a retry reuses the key.
   - A decline gets a new key `refund:{ticket}:{attempt}` on the next attempt.
9. **Completion:** a final event sets `COMPLETED` with outcome `AUTO_APPROVED`, `DENIED`, `HUMAN_APPROVED` or `HUMAN_REJECTED`. A stream that ends without an outcome fails the case. An unusable event cancels the engine call, so the engine cannot go on to pay.

## 3. Trust boundaries

| Boundary | Control |
|---|---|
| Browser → backend | JWT (HS256, 15 min) in `Authorization`; refresh token in an HttpOnly cookie, rotated once per use; `@PreAuthorize` per role; tenant from the token only |
| Browser → WebSocket | `?access_token=`; 401 without a valid token; 403 for another tenant's case; origin limited to `FRONTEND_ORIGIN` |
| Backend ↔ engine | `x-resolvos-service-token` (≥ 32 printable characters) both ways, constant-time compare; health `Check` exempt; loopback by default; **no TLS** |
| Engine → money | The engine never moves money itself. A payment needs a stored ALLOW or human approval, for exactly that amount, on a `PROCESSING` case. |
| Backend → database | Runtime role `resolvos_app` (NOBYPASSRLS). Every transaction runs `SET LOCAL ROLE resolvos_app` and sets `app.tenant_id`. Repositories of RLS tables always open a transaction. Audit log is append-only. |
| Signed policy-file URL | HMAC over tenant, policy, version and expiry (5 min); verified before any lookup |

RLS tables: `customers`, `transactions`, `policies`, `policy_chunks`, `tickets`, `refunds`, `audit_logs`, `tenant_settings`. The other tables are reached through tenant-checked tickets.

## 4. Data stores

- **PostgreSQL:** all business state. Migration V9 adds `enforcement_results.authorized_amount`, `refunds.attempt` and `outbox_events.locked_until`.
- **SQLite** (engine): LangGraph checkpoints with `synchronous=FULL`, written before the next node starts. A case paused for human review survives an engine restart.
- **Local disk:** uploaded policy PDFs under `POLICY_STORAGE_DIR`, in per-tenant directories.

## 5. Failure behaviour

| Failure | Behaviour |
|---|---|
| Engine down | The outbox retries up to 5 times. Then the case is `FAILED`, and Retry is available. |
| Backend dies while dispatching | The lease expires after 300 s, and another poller takes the event over |
| Engine answer incomplete or ends early | The case is `FAILED`, and the engine call is cancelled |
| Gateway timeout | The refund stays `PENDING` ("outcome unknown", 409). Retry reuses the key. |
| Gateway decline | The refund is `FAILED`. Retry uses a new key. |
| Duplicate Resolve or Resume | The engine replays its last outcome; the backend skips obsolete events. The refund is idempotent per ticket. |
| Hosted LLM failure | Typed error and a visible node failure. Never falls back to another provider. |

## 6. Interfaces

- REST and WebSocket contract: see the endpoint list in [the backend README](../backend/README.md).
- gRPC: [engine.proto and callback.proto](../backend/proto/resolvos/engine/v1/). Regenerate the engine's stubs with `engine/scripts/gen_protos.py`.
