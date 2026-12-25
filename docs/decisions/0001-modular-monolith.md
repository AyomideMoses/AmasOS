# ADR 0001: Start with a Modular Monolith

- Status: Proposed
- Date: 2026-12-25

## Context

AmasOS is at the beginning of development. Distributed services would add
operational, deployment, testing, and security complexity before there is
evidence that independent services are needed.

## Decision

Begin with a modular monolith. Keep domain boundaries explicit and expose
backend functionality through a documented API.

## Consequences

Positive:
- Simpler local development and deployment.
- Easier transactional consistency.
- Lower operational overhead.
- Clear path to test domain boundaries.

Trade-offs:
- Requires discipline to prevent tightly coupled modules.
- Independent scaling is limited initially.

Revisit this decision only when measurable requirements justify separation.
