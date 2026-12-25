# System Architecture

## 1. Architectural direction

AmasOS will begin as a modular monolith. Frontend and backend are separated
by a documented API contract, while backend domain modules remain within
one deployable application.

Microservices are not part of the initial architecture.

## 2. Technology baseline

- Frontend: Next.js, React, TypeScript, Tailwind CSS.
- Backend: FastAPI, Pydantic, SQLAlchemy 2.x.
- Database: PostgreSQL.
- Migrations: Alembic.
- Testing: Pytest and suitable frontend test tooling.

Exact versions will be selected and pinned during implementation.

## 3. Logical components

- Presentation: pages, layouts, and reusable UI components.
- API: request validation, authentication, authorization, and response models.
- Application: use cases and orchestration.
- Domain: business rules and domain models.
- Persistence: repositories and database access.
- Infrastructure: external integrations, notifications, and background work.

## 4. Architectural constraints

- Domain logic must not depend on HTTP handlers.
- Database access must be controlled through explicit persistence boundaries.
- Modules must not bypass authorization checks.
- External integrations must be isolated behind adapters.
- Cross-module dependencies must remain explicit.
- Background jobs must be safe to retry where practical.

## 5. Quality attributes

Security, privacy, data integrity, maintainability, testability,
accessibility, and operational simplicity are primary quality attributes.

## 6. Deployment direction

Local development comes first. Production hosting and paid cloud resources
require a separate cost and deployment decision.
