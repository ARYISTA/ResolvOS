# ResolvOS

ResolvOS is a multi-tenant prototype for resolving refund and dispute cases with AI. **The LLM only recommends. Deterministic rules allow, deny or escalate each refund, and a person reviews the escalated cases.**

## Structure

| Folder | What it is | Technology |
|---|---|---|
| [`frontend/`](frontend/) | Web app for cases, reviews, policies and audit log | Next.js 16, React 19, TypeScript |
| [`backend/`](backend/) | Authentication, data, policy search, enforcement and refunds | Java 21, Spring Boot 4.1, PostgreSQL 16, pgvector |
| [`engine/`](engine/) | The case workflow (state machine) and LLM calls | Python 3.12, LangGraph, gRPC |
| [`docs/`](docs/ARCHITECTURE.md) | Architecture, trust boundaries and failure behaviour | |

The three services run as separate processes:

```
Browser -- REST + WebSocket --> backend --> PostgreSQL + pgvector
                                 |   ^
                            gRPC v   | gRPC callbacks
                                engine --> LLM provider (or the built-in mock)
```

## Workflow

`INTAKE -> VALIDATION -> POLICY_RETRIEVAL -> DECISION -> RISK -> ENFORCEMENT -> HUMAN_REVIEW (if escalated) -> EXECUTION`

- **LLM steps:** intake, decision and risk, each with a validated output format.
- **Grounding:** a refund recommendation must cite policy clauses retrieved for that case.
- **Enforcement:** seven rules run in the backend, outside the model.
- **Human review:** high or unknown risk, low confidence and high amounts are escalated. The paused case is checkpointed and resumes after the decision.
- **Payment:** only the exact amount that was allowed or approved can be paid.

## Run it

You need Docker, Java 21, Maven 3.9+, Node.js 24 and [uv](https://docs.astral.sh/uv/).

**Frontend only (mock data):**

```bash
cd frontend
npm ci
npm run dev
```

**All services:**

1. Copy `backend/.env.example` to `backend/.env` and `engine/.env.example` to `engine/.env`. Set `JWT_SECRET` in the backend file, and the same `SERVICE_AUTH_TOKEN` (at least 32 characters) in both.
2. Start the database:
   ```bash
   cd backend && docker compose up -d postgres
   ```
3. Start the engine in a second terminal:
   ```bash
   cd engine && uv sync --frozen && uv run resolvos-engine
   ```
4. Start the backend in a third terminal, with the values of `backend/.env` loaded as environment variables:
   ```bash
   cd backend
   set -a; source .env; set +a
   mvn spring-boot:run -Dspring-boot.run.profiles=dev,grpc,demo
   ```
5. Start the frontend as above, open http://localhost:3000/settings and switch to **Live**.

The `demo` profile adds sample data and a demo login. Never use it on a public server.

## Tests

| Service | Command | Needs |
|---|---|---|
| Frontend | `npm run build && npm run test:e2e` | Playwright Chromium |
| Backend | `mvn verify` | Docker |
| Engine | `uv sync --frozen --extra dev && uv run pytest` | |

GitHub Actions runs the checks of each service when its files change.

## Current limits

- This is a prototype, not a production system. The payment gateway is a mock and moves no money.
- The default embeddings are a simple stand-in, not a trained model.
- The Security Lab and Architecture Comparison pages show simulated results.
- gRPC traffic is not encrypted, so keep the backend and engine on one host or a private network.
