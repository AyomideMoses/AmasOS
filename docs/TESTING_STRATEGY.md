# Testing Strategy

## Test layers

- Unit: domain rules and isolated application logic.
- Integration: database, persistence, and API behavior.
- End-to-end: critical user workflows.
- Security: authorization boundaries, validation, and sensitive-data handling.

## Quality gates

Before merging a meaningful change:

- Formatting and lint checks pass.
- Type checks pass where applicable.
- Relevant automated tests pass.
- Database migrations are reviewed.
- No secrets or private data are included.
- Documentation reflects externally visible changes.

Test data must be synthetic. Never use private personal records as fixtures.
