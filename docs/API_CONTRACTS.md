# API Contracts

## Status

API endpoints have not yet been finalized.

## Baseline conventions

- REST-style HTTP API through FastAPI.
- Pydantic request and response schemas.
- Explicit input validation.
- Consistent error response structure.
- Authentication and authorization enforced server-side.
- Versioning strategy documented before incompatible changes.
- Pagination and filtering conventions defined consistently.
- OpenAPI documentation generated from approved API schemas.

## Contract requirements

Each endpoint must document its purpose, method, path, authentication,
authorization, request schema, response schema, error cases, and tests.

Frontend code must consume the API contract rather than duplicate
backend business rules.
