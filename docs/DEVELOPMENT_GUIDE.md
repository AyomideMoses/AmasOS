# Development Guide

## Current environment

Development currently takes place in Google Cloud Shell.

The GitHub repository is the source-control authority. Cloud Shell is a
development environment, not a production hosting environment.

## Planned setup

- Node.js for the frontend.
- Python for the backend.
- PostgreSQL for persistent application data.
- Git for source control.

Exact versions and setup commands will be documented when dependencies
and application scaffolding are selected.

## Workflow

1. Review the relevant requirements and architecture.
2. Create a focused change.
3. Add or update tests.
4. Run formatting, linting, type checks, and tests.
5. Review the diff for secrets and unintended changes.
6. Commit with a descriptive message.
7. Update implementation progress and relevant documentation.

## Storage and cost

Avoid unnecessary dependency caches and generated artifacts in Cloud Shell.
Do not provision paid cloud services without explicit approval.
