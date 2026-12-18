# Multi-Tenant WhatsApp Business Platform

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-RLS-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-OIDC-4D4D4D?logo=keycloak&logoColor=white)
![Vault](https://img.shields.io/badge/HashiCorp%20Vault-FFEC6E?logo=vault&logoColor=black)

A backend that lets many companies (tenants), each organised into groups and teams, run their WhatsApp Business conversations from one platform on top of the **Meta WhatsApp Cloud API**.

Built for a company whose teams each serve their own group of customers: every incoming conversation lands in the right team's shared inbox, is claimed by one employee, and is tracked until it is closed.

---

## Highlights

**Multi-tenancy and isolation**
- Tenant resolved from the request hostname
- PostgreSQL **row-level security** plus tenant-scoped repositories, so one tenant can never read another tenant's data
- Cross-tenant access covered by tests

**Authentication and authorisation**
- **Keycloak OIDC** sessions (PKCE) and RS256 JWT validation
- Role-based access (platform admin, tenant admin, group admin, employee, integration) plus resource-level policies for groups and teams
- Service-to-service auth for integrations; tenant secrets kept in **HashiCorp Vault**

**Conversations**
- Lifecycle: queued → claimed → open → waiting → closed
- Atomic claiming with conditional database updates, so a conversation is never claimed twice under concurrent load
- Presence-based reassignment when the owner is unavailable
- Shared inbox per group and conversation search by customer, company or phone number

**Reliable messaging**
- **Transactional outbox** so database writes and published events never drift apart
- RabbitMQ workers with retry and **dead-letter queues**
- `Idempotency-Key` support so retried requests never send a message twice
- Delivery and read status tracking from Meta webhooks

**Integrations**
- **HMAC-verified** inbound Meta webhooks
- Signed outgoing webhooks to customer systems, with SSRF protection on target URLs
- Message templates: create, submit to Meta and sync status
- Media upload and download through S3-compatible storage with pre-signed URLs

**Operations**
- Per-tenant rate limiting, audit logs with payload redaction
- **Prometheus** metrics and alert rules, health endpoints, structured logging
- Database migrations with **Alembic**

---

## Architecture

```text
             Meta WhatsApp Cloud API
                │  ▲
     webhooks   │  │  outbound messages
   (HMAC check) ▼  │
┌──────────────────────────────┐        ┌──────────────┐
│        FastAPI (app/)        │◄──────►│   Keycloak   │  OIDC / JWT
│  REST API · auth · RBAC      │        └──────────────┘
│  tenant resolver · rate limit│        ┌──────────────┐
└──────┬───────────────┬───────┘◄──────►│    Vault     │  tenant secrets
       │               │                └──────────────┘
       ▼               ▼
┌─────────────┐  ┌──────────┐   outbox   ┌──────────────┐
│ PostgreSQL  │  │  Redis   │ ─────────► │   RabbitMQ   │
│ (RLS)       │  │ locks,   │            │ retry + DLQ  │
│ + outbox    │  │ presence │            └──────┬───────┘
└─────────────┘  └──────────┘                   ▼
                                     ┌────────────────────────┐
                                     │ Workers (app/workers/) │
                                     │ meta inbound / outbound│
                                     │ media · outgoing hooks │
                                     └────────────────────────┘
```

## Project structure

```text
app/
├── api/              # REST routes (v1), dependencies, Meta webhook, health, metrics
├── auth/             # OIDC, PKCE, JWT validation, permissions
├── authorization/    # role and resource-level policies
├── db/models/        # SQLAlchemy models
├── repositories/     # tenant-scoped data access
├── services/         # business logic (conversations, messages, templates, webhooks…)
├── integrations/     # Meta, RabbitMQ, Vault, S3, outgoing webhooks
├── workers/          # background consumers
├── observability/    # logging and Prometheus metrics
└── main.py           # FastAPI application factory
alembic/              # database migrations
infra/                # Keycloak realm, Prometheus alerts, Redis config
tests/                # unit and integration tests
```

## Getting started

Requirements: Python 3.12 and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/Moelswhikhy22/whatsapp-platform.git
cd whatsapp-platform
uv sync

# run the tests
uv run pytest

# apply migrations (needs DATABASE_URL)
uv run alembic upgrade head

# start the API
uv run fastapi dev app/main.py
```

Each background worker can be started on its own, for example:

```bash
uv run python -m app.workers.outbox
```

The `docker-compose.*.yml` files run individual workers next to PostgreSQL, Redis and RabbitMQ.

## Tests

The `tests/` folder holds unit and integration tests for tenant isolation, authentication, authorisation, rate limiting, the outbox, webhooks and the conversation lifecycle. Tests marked `integration` need the external services running.

---

**Author:** [Mostafa Mohamed](https://www.linkedin.com/in/mostafa-mohamed-561633276)
