# Booking SaaS

Multi-tenant booking backend built with FastAPI and PostgreSQL. Tenants own bookable resources, users reserve time slots, and the database itself guarantees that two bookings can never overlap.

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-async-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00?logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![uv](https://img.shields.io/badge/uv-package%20manager-DE5FE9?logo=uv&logoColor=white)](https://docs.astral.sh/uv/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Features

- **Multi-tenancy** — every tenant-scoped request carries an `X-Tenant: <slug>` header; resources and bookings are always queried by `tenant_id`.
- **Overlap-proof bookings** — a PostgreSQL `EXCLUDE USING gist` constraint rejects overlapping active bookings for the same resource, even under concurrent requests. Conflicts return `409 Conflict`.
- **Idempotent booking creation** — an optional `Idempotency-Key` header replays the original response instead of creating a duplicate.
- **JWT authentication** — OAuth2 password flow (`/auth/login`), bcrypt password hashing, signed access tokens.
- **Role-based access** — three levels: public, active user, superuser (admin). Admins manage users, roles and tenants.
- **Login rate limiting** — Redis counter per client IP with a configurable window.
- **Redis caching** — tenant resource lists are cached and invalidated on write; Redis failures degrade gracefully to the database.
- **Structured JSON logging** — one log record per request with a request ID (`X-Request-ID` response header), masked secrets and per-request SQL query timings.
- **Consistent error format** — a domain exception hierarchy mapped to HTTP status codes: `{"error": "...", "message": "..."}`.
- **Alembic migrations**, Docker Compose environment with health checks, pytest suite.

## Architecture

```mermaid
flowchart LR
    client([Client]) -->|HTTP + JWT<br/>X-Tenant header| api

    subgraph compose [Docker Compose]
        api["backend<br/>FastAPI + Uvicorn<br/>:8000"]
        db[("db<br/>PostgreSQL 16")]
        redis[("redis<br/>Redis 7")]
    end

    api -->|async SQLAlchemy / asyncpg| db
    api -->|cache · rate limit · idempotency keys| redis
```

Each feature lives in its own module under `app/modules/` and follows the same layering:

```
routes.py → dependencies.py → service.py → repository.py → SQLAlchemy → PostgreSQL
```

### Project structure

```
.
├── app/
│   ├── main.py                 # FastAPI app, lifespan (Redis init/close), routers
│   ├── core/                   # config, security (JWT, bcrypt), exceptions,
│   │   └── middleware/         #   error handlers, JSON logging, request logging
│   ├── infra/
│   │   ├── db/                 # async engine/session, SQL timing, ORM models
│   │   ├── redis/              # client + fault-tolerant cache helpers
│   │   └── celery/             # placeholder package (not wired up yet)
│   └── modules/
│       ├── auth/               # login, current-user and role dependencies
│       ├── users/              # registration, profile, admin user management
│       ├── tenants/            # tenant creation, X-Tenant resolution
│       ├── resources/          # bookable resources (cached list)
│       ├── bookings/           # create / cancel bookings
│       └── health/             # liveness and DB checks
├── alembic/versions/           # database migrations
├── tests/                      # pytest suite
├── create_superuser.py         # bootstrap an admin account
├── docker-compose.yml
├── Dockerfile
└── pyproject.toml
```

## Key design decisions

**Concurrency-safe booking.** Overlaps are prevented by the database, not by a read-then-write check in Python, so there is no race window. The migration `alembic/versions/d6a632185e5a_tenant_resource_booking.py` enables `btree_gist` and adds `bookings_no_overlap`: `EXCLUDE USING gist (resource_id WITH =, tstzrange(start_at, end_at, '[)') WITH &&) WHERE (status IN ('pending', 'confirmed'))`. Ranges are half-open, so back-to-back slots are allowed, and cancelled bookings free their slot. `app/modules/bookings/service.py` turns the resulting `IntegrityError` into `BookingOverlapError` → `409`.

**Idempotent creation.** `POST /bookings` accepts an `Idempotency-Key` header (`app/modules/bookings/routes.py`). The first successful response is stored in Redis under `idempotency:<key>` for `IDEMPOTENCY_TTL` seconds, and a retry with the same key returns it with `200 OK` instead of `201`.

**Authentication and roles.** `app/core/security.py` issues HS256 (configurable) JWTs with `sub`, `iat` and `exp` claims; passwords are hashed with bcrypt via passlib. `app/modules/auth/dependencies.py` builds a dependency chain: `get_current_user` → `require_active_user` (blocks deactivated accounts) → `require_superuser` (admin-only routes). Login is rate-limited per IP in Redis (`rate_limit:login:<ip>`).

**Caching strategy.** `GET /resources` caches the serialized list per tenant under `resources:<tenant_slug>` with a `CACHE_RESOURCES_TTL` expiry; `POST /resources` deletes that key so the next read is fresh (`app/modules/resources/routes.py`). The helpers in `app/infra/redis/cache.py` catch `RedisError` and log a warning, so a Redis outage falls back to the database instead of failing the request.

**Observability.** `RequestLoggingMiddleware` (`app/core/middleware/request_logging.py`) emits one JSON record per request with method, path, status, duration, a request ID and every SQL statement with its timing (`app/infra/db/instrumentation.py`). The `Authorization` and `Cookie` headers and fields such as `password` or `token` are masked.

## API overview

Interactive documentation is available at **`http://localhost:8000/docs`** (Swagger UI) and `/redoc` once the app is running.

| Method | Path | Access | Purpose |
|---|---|---|---|
| `GET` | `/health` | public | Liveness check |
| `GET` | `/health/db` | public | Database connectivity check (`SELECT 1`) |
| `POST` | `/users/register` | public | Create an account |
| `POST` | `/auth/login` | public, rate-limited | OAuth2 password form (`username` = email) → access token |
| `GET` | `/auth/me` · `/users/me` | active user | Current user profile |
| `POST` | `/users/me/change-password` | active user | Change own password |
| `GET` | `/users` | superuser | List users (`skip`, `limit`) |
| `PATCH` | `/users/{user_id}/role` | superuser | Grant or revoke admin rights |
| `PATCH` | `/users/{user_id}/active` | superuser | Activate or deactivate a user |
| `POST` | `/tenants` | superuser | Create a tenant (unique `slug`) |
| `POST` | `/resources` | active user + `X-Tenant` | Create a bookable resource |
| `GET` | `/resources` | active user + `X-Tenant` | List active resources (cached) |
| `POST` | `/bookings` | active user + `X-Tenant` | Book a time slot (optional `Idempotency-Key`) |
| `POST` | `/bookings/{booking_id}/cancel` | owner or superuser + `X-Tenant` | Cancel a booking |

Example flow:

```bash
# 1. Log in (form-encoded, as required by the OAuth2 password flow)
TOKEN=$(curl -s -X POST http://localhost:8000/auth/login \
  -d "username=admin@example.com&password=admin123" | jq -r .access_token)

# 2. Create a tenant (superuser only)
curl -X POST http://localhost:8000/tenants \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name": "Acme Studio", "slug": "acme"}'

# 3. Create a resource inside the tenant
curl -X POST http://localhost:8000/resources \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant: acme" -H "Content-Type: application/json" \
  -d '{"name": "Meeting room A", "capacity": 6}'

# 4. Book it; repeating the call with the same Idempotency-Key returns the same booking
curl -X POST http://localhost:8000/bookings \
  -H "Authorization: Bearer $TOKEN" -H "X-Tenant: acme" -H "Content-Type: application/json" \
  -H "Idempotency-Key: 7f9c2b1e-booking-1" \
  -d '{"resource_id": "<resource-id>", "start_at": "2026-03-01T10:00:00Z", "end_at": "2026-03-01T11:00:00Z"}'
```

## Getting started

### Prerequisites

- Docker with Docker Compose
- [uv](https://docs.astral.sh/uv/) and Python 3.12 (only for running outside Docker)

### Run with Docker Compose

```bash
git clone https://github.com/Korniev/Booking-SaaS.git
cd Booking-SaaS
cp .env.example .env
```

Fill in `.env`. Inside Compose the backend reaches the other services by their service names, for example:

```dotenv
DB_HOST=db
DB_PORT=5432
DB_LOCAL_PORT=5432
DB_NAME=booking
DB_USER=booking
DB_PASSWORD=change-me
JWT_SECRET=<a long random string>
JWT_ALGORITHM=HS256
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=60
REDIS_URL=redis://redis:6379/0
```

Then start the stack, apply migrations and create an admin:

```bash
docker compose up --build -d
docker compose exec backend uv run alembic upgrade head
docker compose exec backend uv run python create_superuser.py
```

The API is now at <http://localhost:8000> and Swagger UI at <http://localhost:8000/docs>.

> `create_superuser.py` creates `admin@example.com` / `admin123` for local development. Change the password (`POST /users/me/change-password`) before exposing the service anywhere.

### Run locally without Docker for the app

```bash
uv sync --extra dev
docker compose up -d db redis      # start only the infrastructure
# in .env: DB_HOST=localhost, DB_PORT=<DB_LOCAL_PORT>, REDIS_URL=redis://localhost:6379/0
uv run alembic upgrade head
uv run uvicorn app.main:app --reload
```

### Tests and code quality

```bash
uv run pytest            # settings are read from .env, so create it first
uv run ruff check .
uv run black --check .
uv run mypy .
```

The current tests use FastAPI's `TestClient` with dependency overrides, so they need neither a running database nor Redis.

## Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `APP_ENV` | `local` | Environment name |
| `LOG_LEVEL` | `INFO` | Root log level |
| `DB_HOST` | — | PostgreSQL host (`db` inside Compose) |
| `DB_PORT` | `5432` | PostgreSQL port the app connects to |
| `DB_LOCAL_PORT` | — | Host port mapped to the Postgres container |
| `DB_NAME` | — | Database name |
| `DB_USER` | — | Database user |
| `DB_PASSWORD` | — | Database password |
| `JWT_SECRET` | — | Secret used to sign access tokens |
| `JWT_ALGORITHM` | `HS256` | JWT signing algorithm |
| `JWT_ACCESS_TOKEN_EXPIRE_MINUTES` | `60` | Access token lifetime |
| `REDIS_URL` | `redis://localhost:6379/0` | Redis connection URL (`redis://redis:6379/0` inside Compose) |
| `REDIS_LOCAL_PORT` | `6379` | Host port mapped to the Redis container |
| `CACHE_RESOURCES_TTL` | `60` | TTL in seconds for the cached resource list |
| `RATE_LIMIT_LOGIN_MAX` | `5` | Login attempts allowed per IP per window |
| `RATE_LIMIT_LOGIN_WINDOW` | `60` | Rate-limit window in seconds |
| `IDEMPOTENCY_TTL` | `86400` | How long idempotency keys are remembered, in seconds |

## Roadmap

- Background notifications with Celery: the `app/infra/celery/` package is in place but not implemented yet.
- Refresh tokens alongside the current access tokens.
- A booking confirmation endpoint: the `confirmed` status already exists in the model and the overlap constraint.

## License

Distributed under the MIT License. See [LICENSE](LICENSE).
