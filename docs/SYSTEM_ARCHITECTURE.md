# AmasOS System Architecture

## 1. Architectural direction

AmasOS will begin as a modular monolith.

The frontend and backend are separated by a documented API contract.
Backend domain modules remain within one deployable application codebase.

The API application and background worker will run as separate processes
using the shared backend codebase.

Microservices are not part of the initial architecture.

## 2. Technology baseline

- Frontend: Next.js, React, TypeScript, Tailwind CSS.
- Backend: FastAPI, Pydantic, SQLAlchemy 2.x.
- Database: PostgreSQL.
- Migrations: Alembic.
- Backend testing: Pytest.
- Frontend testing: suitable TypeScript-compatible test tooling.

Exact versions will be selected and pinned during implementation.

## 3. Application components

### 3.1 Frontend

Responsible for:

- Pages, layouts and reusable UI components.
- User interaction and presentation.
- API communication.
- Client-side state and validation for usability.
- Progressive Web App capabilities.
- Appropriate offline reading capabilities.

The frontend must not be treated as an authorization boundary.

### 3.2 Backend API

The FastAPI application is responsible for:

- HTTP request handling.
- Request and response validation.
- Authentication and server-side authorization.
- Application use-case execution.
- API contract enforcement.
- Coordinating domain operations.

### 3.3 Background worker

The worker is a separate process using the shared backend codebase.

It is responsible for:

- Scheduled reminders.
- Notification delivery.
- Retryable background operations.
- Processing due jobs.
- Recording job outcomes and failures.
- Recovering pending work after restarts.

The worker must:

- Use persistent job state.
- Support safe retries and idempotent processing.
- Avoid duplicate notification delivery where practical.
- Record delivery attempts and outcomes.
- Respect user preferences and timezone settings.
- Avoid depending on the frontend or browser being open.

The job queue and scheduling technology will be selected during
implementation design.

### 3.4 Database

PostgreSQL is the primary persistent data store.

It is responsible for:

- Application records.
- Referential integrity and database constraints.
- Transactional consistency.
- Persistent background-job state where appropriate.
- Data required for audit and historical records.

Database access must use explicit persistence boundaries.

## 4. Domain module boundaries

The backend will be organised around these functional modules:

1. Dashboard.
2. Goals and Commitments.
3. Reading.
4. Learning and Courses.
5. Finance.
6. Business and Career.
7. Projects.
8. Calendar and Reminders.
9. Journal and Reflection.
10. Analytics and Reports.

Each module owns its domain rules, application operations and
authoritative data.

Shared capabilities may include:

- Authentication and authorization.
- Notifications.
- Auditing.
- File management.
- Common infrastructure.

Shared capabilities must not become a source of duplicated
business rules across domain modules.

Dashboard and analytics should consume authoritative information
through explicit interfaces rather than independently maintaining
duplicate domain records.

## 5. Logical backend layers

- Presentation/API: HTTP routes, request validation and response models.
- Application: use cases, orchestration and transaction boundaries.
- Domain: business rules, entities and domain invariants.
- Persistence: repositories and database access.
- Infrastructure: external integrations, notifications and background work.

Domain logic must not depend on HTTP handlers or framework-specific
presentation concerns.

## 6. Security and privacy boundaries

- The initial application is private and single-owner.
- Authentication is mandatory for private application access.
- Authorization must be enforced on the server.
- Every private data operation must be restricted to the authenticated owner.
- Frontend visibility must never replace backend authorization.
- Secrets must be supplied through secure configuration.
- Sensitive information must not appear in application logs.
- External integrations must be isolated behind adapters.
- Backups and exports must be protected as sensitive data.

## 7. Data and integration constraints

- Each domain module owns its authoritative data and business rules.
- Cross-module dependencies must remain explicit.
- Modules must not bypass authorization or persistence boundaries.
- Database transactions must protect operations requiring consistency.
- External integrations must use clearly defined adapters.
- Important historical records must not be silently overwritten or discarded.

## 8. Reliability and background processing

- Background jobs must be safe to retry.
- Job processing must account for duplicate execution.
- Failures and delivery attempts must be observable.
- Pending work must survive worker restarts.
- API availability must not depend on a browser being open.
- Operational failures must not silently discard user data.

## 9. Offline and progressive web application

- The frontend should support Progressive Web App installation.
- Appropriate offline reading capabilities should be supported.
- Offline writes require explicit synchronization rules.
- Conflict-resolution behaviour must be defined before enabling offline writes.
- Unsynchronized user data must not be silently discarded.

## 10. Quality attributes

The primary architectural quality attributes are:

- Security and privacy.
- Data integrity.
- Reliability.
- Maintainability.
- Testability.
- Accessibility.
- Operational simplicity.

## 11. Deployment direction

Local development comes first.

The initial development environment should avoid unnecessary
infrastructure and paid cloud dependencies.

Production hosting and paid cloud resources require a separate
cost and deployment decision.

The API and worker may run as separate processes without requiring
separate microservice deployments.

## 12. Architecture decisions still requiring detail

The following decisions will be documented before their implementation:

- Exact frontend and backend dependency versions.
- Backend package and module directory structure.
- Authentication and session implementation.
- Database schema and transaction boundaries.
- Background-job queue and scheduling technology.
- Notification provider and delivery policies.
- Offline synchronization and conflict resolution.
- Production hosting, deployment and backup strategy.
