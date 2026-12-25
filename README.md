# AmasOS

**AmasOS — Personal Operating System**

AmasOS is a modular personal operating system intended to bring personal
workflows, information, and tools into one coherent, secure application.

## Project status

Early foundation stage. Product requirements and architecture are being
established before application implementation.

## Engineering principles

- Privacy and security by design.
- Modular monolith before distributed services.
- Clear boundaries between frontend, backend, and domain modules.
- Documented decisions and incremental delivery.
- Automated tests and verification before releases.
- No secrets, personal records, or production data in source control.

## Planned technology baseline

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI, Pydantic |
| Persistence | PostgreSQL, SQLAlchemy 2.x, Alembic |
| Testing | Pytest and frontend testing tools |
| Delivery | GitHub and container-based workflows where appropriate |

Technology versions and dependencies will be pinned when implementation
begins.

## Repository layout

- `frontend/` — web application.
- `backend/` — API and domain services.
- `infrastructure/` — local and deployment infrastructure.
- `tests/` — unit, integration, and end-to-end tests.
- `docs/` — requirements, architecture, security, and engineering decisions.

## Documentation

Start with:

1. [Product requirements](docs/PRODUCT_REQUIREMENTS.md)
2. [System architecture](docs/SYSTEM_ARCHITECTURE.md)
3. [Database schema strategy](docs/DATABASE_SCHEMA.md)
4. [API contracts](docs/API_CONTRACTS.md)
5. [Security](SECURITY.md)
6. [Development guide](docs/DEVELOPMENT_GUIDE.md)
7. [Deployment guide](docs/DEPLOYMENT_GUIDE.md)
8. [Testing strategy](docs/TESTING_STRATEGY.md)
9. [Implementation progress](docs/IMPLEMENTATION_PROGRESS.md)
10. [Architecture decisions](docs/decisions/)

## Development status

See [IMPLEMENTATION_PROGRESS.md](docs/IMPLEMENTATION_PROGRESS.md).

## License

No license has been selected yet. All rights are reserved by default.
