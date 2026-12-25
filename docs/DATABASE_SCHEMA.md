# Database Schema Strategy

## Status

Conceptual only. No production schema or migrations have been approved.

## Principles

- PostgreSQL is the planned primary relational database.
- SQLAlchemy 2.x defines persistence mappings.
- Alembic manages versioned schema migrations.
- Foreign keys and database constraints enforce data integrity.
- Timestamps should be stored consistently in UTC.
- User-owned records must have explicit ownership and authorization rules.
- Sensitive fields require a documented protection strategy.
- Deletion and retention behavior must be specified per data category.

## Before schema implementation

Define entity ownership, relationships, uniqueness, indexing, lifecycle,
retention, audit requirements, and migration/rollback strategy.

Never commit real user data or database dumps to this repository.
