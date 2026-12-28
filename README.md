# FastAPI in Production

Part of the Unwrapping AI course family. Pure English, original lessons, beginner-detailed with a production bar: every concept starts with a story, then plain-English theory, a real-world case, build-along code, production rules, common mistakes, an exercise, and an interview angle.

This course is the production sequel to Core Module 1 (Python and Backend). Module 1 taught Python, validation, SQL basics, HTTP, an introductory FastAPI service, async basics, and Docker basics. None of that is repeated here - see `DUPLICATE-CHECK.md` and `lessons/00-start-here-reference-map.md` for exactly what is referenced instead of recreated.

## Outcome

Design, build, test, ship, scale, and operate a FastAPI service you could defend in a senior interview: clean architecture, PostgreSQL, Redis, JWT auth with refresh rotation, background jobs, Docker, CI/CD, scaling, observability, and security hardening.

## Lessons (15 + reference map)

0. Start here: reference map (what Module 1 already taught)
1. Production architecture and boundaries
2. App factory, settings, lifespan, dependency injection
3. PostgreSQL, SQLAlchemy async, Alembic, transactions, pooling
4. Redis: caching, rate limits, idempotency, queues
5. JWT, refresh rotation, password hashing, RBAC
6. API contracts, errors, pagination, filtering, versioning, OpenAPI
7. Background jobs, transactional outbox, webhooks, retries
8. Testing pyramid: unit, integration, contract, load
9. Docker and Compose for production
10. CI/CD with GitHub Actions
11. Scaling stateless services
12. Observability: logs, metrics, traces, SLOs
13. Security hardening
14. Performance profiling
15. Capstone: production readiness and runbooks

## GitHub project

`project/` is a complete, GitHub-ready production-style service (support-ticket API):

- `project/app/main.py` - real FastAPI app: factory, lifespan, routers, health/readiness, structured error envelope, pagination, CORS, request IDs
- `project/app/core/` - config, security (password hashing, tokens, refresh rotation, RBAC), cache, rate limiting, idempotency, outbox, observability
- `project/app/domain/` - ticket domain rules and state machine
- `project/app/repository/` - SQLite repository for offline tests; `project/db/schema.sql` is the PostgreSQL schema
- `project/tests/` - standard-library unit tests, no network, no third-party packages needed
- `Dockerfile`, `docker-compose.yml` (API + PostgreSQL + Redis), `.github/workflows/ci.yml`, `.env.example`

## Run

```bash
# Tests and metrics run offline with the standard library only
PYTHONPATH=project python3 -m unittest discover -s project/tests -v
PYTHONPATH=project python3 project/evaluate.py

# Full HTTP service (needs requirements.txt installed)
pip install -r requirements.txt
PYTHONPATH=project uvicorn app.main:app --host 0.0.0.0 --port 8000

# Or the whole stack
docker compose up --build
```

## Measured results

See `outputs/metrics.json`: a seeded synthetic workload (200 tickets, transitions, cached reads, rate-limit and idempotency probes, outbox relay with simulated failures). It is a smoke test and regression baseline, not a benchmark - no HTTP, PostgreSQL, or Redis is involved in those numbers.

## Honest limits

- Core modules are standard-library teaching implementations behind production-shaped interfaces. The FastAPI layer is real; users are in memory, persistence defaults to SQLite, and cache/rate-limit/refresh state is per-process until you wire the PostgreSQL and Redis adapters taught in Lessons 03-04.
- The HS256 token code is a labelled teaching implementation. Use PyJWT and pwdlib/Argon2 (both in `requirements.txt`) in real production.
- Nothing here has been load-tested against real PostgreSQL/Redis; Lesson 08 and Lesson 14 teach how to do that honestly.

## Extras

- `exercises/README.md` - 10 graded exercises
- `interview-questions.md` - 15 questions with model answers and traps
- `cheat-sheet.md` - one-page production checklist
- `DUPLICATE-CHECK.md` - proof of no duplication against Module 1

## Status

Prepared locally for Nitin approval before GitHub publishing. Nothing has been posted or published.
