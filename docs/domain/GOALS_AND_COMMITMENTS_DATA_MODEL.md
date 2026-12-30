# AmasOS Goals and Commitments Logical Data Model

## 1. Status and purpose

**Status:** Approved logical data model specification.

**Section review status:** All 22 sections reviewed; consolidated document approved.
**Document approval:** Approved by owner on 2026-12-30.
**Domain decision coverage:** GOAL-001 through GOAL-059.
**Aggregate decisions:** AGG-001 through AGG-007.
**Transaction decisions:** TXN-001 through TXN-011.
**Implementation status:** Not authorized.

This document translates the approved Goals and Commitments domain specification into a logical persistence model.

It defines logical entities, responsibilities, aggregate boundaries, relationships, ownership, historical integrity, persistence requirements, transaction requirements and cross-module integration boundaries.

It does not authorize:
- Production PostgreSQL table creation.
- SQLAlchemy model implementation.
- Alembic migrations.
- API implementation.
- User-interface implementation.
- Background worker implementation.
- Cloud infrastructure provisioning.

The physical database schema requires a separate design and approval stage.

## 2. Scope and design principles

The model follows these principles:

1. Preserve the approved domain boundaries.
2. Use backend-generated UUIDv7 identifiers.
3. Enforce single-owner data isolation.
4. Preserve historical business records.
5. Represent cross-aggregate relationships through identifiers and explicit application operations.
6. Enforce critical integrity rules at database level wherever practical.
7. Support explicit transaction boundaries and concurrency protection.
8. Preserve recurrence and scheduling history.
9. Support reliable domain event publication.
10. Remain compatible with PostgreSQL and SQLAlchemy 2.x.
11. Avoid duplicating records owned by other AmasOS modules.
12. Avoid introducing multi-user, team or organization concepts.
13. Distinguish logical entities from physical storage structures.

The architecture remains a modular monolith.

## 3. Governing architectural decisions

The following decisions govern this model.

| Decision group | Approved scope |
|---|---|
| Domain | GOAL-001 through GOAL-059 |
| Aggregate boundaries | AGG-001 through AGG-007 |
| Transaction boundaries | TXN-001 through TXN-011 |
| Database architecture | DB-001 through DB-006 |

Relevant database decisions include:

- DB-001: Explicit ownership for owner-scoped records.
- DB-002: Backend-generated UUIDv7 identifiers.
- DB-003: PostgreSQL NUMERIC and Python Decimal for monetary values.
- DB-004: Explicit archive, soft-delete and permanent-delete policies.
- DB-005: UTC instants, TIMESTAMPTZ and explicit IANA timezones.
- DB-006: PostgreSQL Row-Level Security for owner-scoped records.

These existing decisions remain authoritative. This document does not redefine them.

## 4. Aggregate boundaries

Four primary aggregate roots are approved.

| Aggregate | Responsibility |
|---|---|
| Goal | Goal identity, lifecycle, priority, target and progress policy |
| Milestone | Milestone lifecycle, target and completion history |
| Commitment | Ongoing responsibility, recurrence, scheduling, completion criteria and lifecycle |
| Commitment Occurrence | Individual scheduled execution, progress and outcome |

Supporting aggregates are:

- Category.
- Tag.
- Template.

Goal Templates and Commitment Templates have separate responsibilities and configurations.

Aggregate boundaries do not change approved domain ownership.

Cross-aggregate relationships use identifiers and explicit application-level operations. Domain rules remain within their owning aggregates.

A Commitment Occurrence snapshots the relevant configuration of its originating Commitment.

Completing an occurrence does not automatically complete its parent Commitment or any associated Goal.

## 5. Logical entity catalogue

The catalogue identifies logical business records and supporting structures. It does not prescribe a one-to-one relationship between logical entities and physical database tables.

### 5.1 Core entities

| Entity | Responsibility |
|---|---|
| Goal | Represents a personal goal. |
| Milestone | Represents a milestone belonging to one Goal. |
| Commitment | Represents an ongoing personal responsibility. |
| Commitment Occurrence | Represents one scheduled instance of a Commitment. |

### 5.2 Progress and historical entities

| Entity | Responsibility |
|---|---|
| Commitment Progress Entry | Records partial progress against an occurrence. |
| Goal Progress Snapshot | Preserves historical Goal progress. |
| Progress Correction | Preserves traceable corrections to original measurements. |
| Recurrence Version | Preserves recurrence configuration history. |
| Occurrence Postponement | Preserves individual postponement history. |

### 5.3 Relationship entities

| Entity | Responsibility |
|---|---|
| Goal–Commitment Link | Associates Goals and Commitments. |
| Commitment Dependency | Represents prerequisite relationships between Commitments. |
| Milestone Dependency | Represents prerequisite relationships between Milestones. |
| Commitment Tag Link | Associates Commitments and Tags. |

### 5.4 Classification and templates

| Entity | Responsibility |
|---|---|
| Category | Commitment classification. |
| Tag | Reusable user-defined label. |
| Goal Template | Starting configuration for creating Goals. |
| Commitment Template | Starting configuration for creating Commitments. |

### 5.5 Operational and integration records

| Entity | Responsibility |
|---|---|
| Domain Audit Record | Preserves significant domain changes through shared auditing infrastructure. |
| Outbox Event | Reliably records events for asynchronous publication. |
| Attachment Association | Links domain records to File Management-owned files. |

## 6. Entity responsibilities

Each entity has one clearly defined responsibility.

| Entity | Key responsibilities |
|---|---|
| Goal | Identity, lifecycle, priority, target and progress policy |
| Milestone | Goal ownership, target, lifecycle and completion |
| Commitment | Recurrence, scheduling, criteria, lifecycle and priority |
| Commitment Occurrence | Execution, scheduling snapshot and outcome |
| Commitment Progress Entry | Occurrence-level measurements |
| Goal Progress Snapshot | Historical Goal progress |
| Progress Correction | Traceable measurement correction |
| Recurrence Version | Versioned recurrence configuration |
| Occurrence Postponement | Postponement history |
| Goal–Commitment Link | Goal and Commitment association |
| Commitment Dependency | Commitment prerequisites |
| Milestone Dependency | Milestone prerequisites |
| Category | Commitment classification |
| Tag | Reusable labels |
| Commitment Tag Link | Tag association |
| Goal Template | Goal creation configuration |
| Commitment Template | Commitment creation configuration |
| Domain Audit Record | Significant change history |
| Outbox Event | Reliable event publication |
| Attachment Association | File references |

### 6.1 Responsibility restrictions

- Projects owns project execution and progress.
- Calendar owns reminder scheduling and timing.
- Notifications owns notification delivery.
- File Management owns file content, metadata and storage lifecycle.
- Shared Auditing owns audit infrastructure.
- Goals and Commitments owns its business records and attachment associations.
- Analytics consumes information without modifying authoritative records.
- Dashboard presents information without becoming a source of truth.

## 7. Relationship and cardinality model

### 7.1 Goal relationships

- One Goal may have zero or more Milestones.
- Every Milestone belongs to exactly one Goal.
- One Goal may have zero or more Goal Progress Snapshots.
- Goals and Commitments have a many-to-many relationship through Goal–Commitment Link.
- Goals may reference Projects-owned records through approved cross-module interfaces. The precise relationship cardinality and persistence representation are not established by the approved domain specification.

### 7.2 Commitment relationships

- One Commitment may have zero or more Commitment Occurrences.
- Every Occurrence belongs to exactly one Commitment.
- An Occurrence may have zero or more Progress Entries.
- A Commitment may have zero or more Recurrence Versions.
- A Commitment may have zero or more Tags.
- A Commitment may have at most one primary Category.
- A Commitment may reference one Projects-owned Project record.
- A Commitment may reference relevant Milestones. The precise cardinality and persistence representation of Commitment–Milestone references remain unresolved and must not be inferred.

### 7.3 Dependency relationships

- A Commitment may depend on zero or more other Commitments.
- A Milestone may depend on zero or more other Milestones.
- Both dependency types are directed relationships.
- Dependency graphs must not contain cycles.
- The two dependency types remain separate.

### 7.4 Historical relationships

- Every Progress Correction references its original measurement.
- Every Postponement belongs to one Occurrence.
- Every Attachment Association references one supported domain record and one File Management-owned file.

### 7.5 Ownership rules

Every Milestone must belong to exactly one Goal.

Moving a Milestone between Goals requires an explicit audited operation.

Every Commitment Occurrence belongs permanently to its originating Commitment. Occurrences cannot be reassigned.

Removing a Goal–Commitment association does not delete either aggregate or rewrite historical occurrences.

Cross-module references must preserve the authoritative ownership of the referenced record. A Commitment's Project reference remains Commitment-owned as a reference to a Projects-owned record. It does not create a Projects-owned Commitment or Task-to-Commitment relationship.

Goals and Projects may reference one another through approved interfaces without duplicating authoritative records. Projects retains ownership of project execution and progress; Goals and Commitments retains ownership of goal progress and its calculation.

## 8. Ownership and referential integrity

### 8.1 Ownership

Every owner-scoped aggregate root and standalone owner-scoped business record must carry a non-null owner identifier.

Ownership must be enforced through:

1. Application service authorization.
2. Persistence and repository validation.
3. Database constraints where applicable.
4. PostgreSQL Row-Level Security.

Supporting records may inherit their ownership boundary through a parent relationship where the database design reliably enforces it.

### 8.2 Referential integrity

The database must prevent:

- A Milestone referencing a Goal belonging to another owner.
- A Commitment referencing another owner's Goal.
- An Occurrence referencing another owner's Commitment.
- A Progress Entry referencing another owner's Occurrence.
- Dependencies crossing ownership boundaries.
- Attachments referencing unauthorized files.

Composite foreign keys containing owner identifiers and record identifiers should be used where necessary.

### 8.3 Deletion behaviour

Foreign-key deletion behaviour must be explicit.

- Archiving a Commitment must not delete historical Occurrences.
- Archiving a Goal must not delete historical progress.
- Removing a relationship must not delete participating aggregates.
- Removing an attachment association must not automatically delete a shared file.
- Permanent deletion must follow the approved retention policy.
- Indiscriminate cascading deletion is prohibited.

## 9. Historical integrity

Historical records provide authoritative evidence of past business activity.

| Record | Preservation requirement |
|---|---|
| Commitment Occurrence | Original schedule, configuration and outcome |
| Commitment Progress Entry | Original measurement |
| Progress Correction | Original and correction history |
| Goal Progress Snapshot | Historical calculation context |
| Recurrence Version | Previous recurrence rules |
| Occurrence Postponement | Each postponement |
| Domain Audit Record | Significant changes |
| Outbox Event | Event identity and delivery history |

### 9.1 Correction strategy

Corrections are independent records linked to their original measurements.

A correction must preserve:

- Original measurement identity.
- Corrected value or correction details.
- Reason.
- Timestamp.
- Owner context.

The original record must remain available for historical interpretation.

Multiple corrections must remain traceable.

A correction must not silently overwrite or erase the original value.

### 9.2 Historical snapshots

A Goal Progress Snapshot must preserve sufficient context to interpret its original result:

- Progress value.
- Target where applicable.
- Measurement unit.
- Calculation method.
- Snapshot timestamp.
- Relevant calculation context.

Changing current targets or calculation rules must not rewrite previous snapshots.

Historical snapshots are immutable under ordinary operations.

## 10. Recurrence and scheduling persistence

### 10.1 Recurrence versions

Each Recurrence Version identifies:

- Its parent Commitment.
- Recurrence rule.
- Effective-from date.
- Optional effective-until date.
- Applicable IANA timezone.
- Creation timestamp.
- Relevant change context.

A recurrence change creates a new version rather than overwriting the previous version.

Effective periods must not overlap.

The database design must ultimately enforce this invariant. The precise interpretation of effective-period boundaries remains a detailed-design decision and must be consistent across recurrence selection, generation and reconciliation.

### 10.2 Occurrence snapshots

Each generated Occurrence preserves relevant configuration at generation time:

- Scheduling mode.
- Scheduled date and time or flexible window.
- Timezone.
- Priority.
- Completion criteria.
- Target and measurement unit where applicable.
- Deadline and grace-period configuration where applicable.
- Applicable recurrence version reference.
- Relevant classification values needed to interpret the occurrence historically.

The snapshot must preserve sufficient context to interpret what was expected when the occurrence was generated. The exact snapshot attributes and versioning representation remain detailed-design decisions.

Changing the parent Commitment must not rewrite historical occurrences.

### 10.3 Postponement history

Each Postponement preserves:

- Original scheduled value.
- Revised scheduled value.
- Postponement timestamp.
- Reason where supplied.
- Occurrence reference.

Multiple postponements remain independently traceable.

### 10.4 Generation integrity

Persistence must support:

- Rolling-window generation.
- Idempotent generation.
- Stable occurrence identity.
- Database-enforced occurrence uniqueness.
- Concurrent worker safety.
- Recurrence preview and atomic reconciliation.
- Future-only recurrence changes.
- Preservation of completed, missed and postponed history.

## 11. Progress and measurement persistence

### 11.1 Commitment progress

Commitment progress is occurrence-level.

Each Progress Entry must identify:

- Its UUIDv7 identifier.
- Its owner context.
- Its Commitment Occurrence.
- Measured value.
- Measurement unit.
- Recorded timestamp.
- Optional note.

An occurrence may have multiple progress entries.

Each entry belongs to exactly one occurrence.

Units must be compatible with the Commitment's completion criteria.

Partial progress does not automatically complete an occurrence.

### 11.2 Goal progress

Goal progress supports four approved methods:

- Milestone-based.
- Target-based.
- Manual.
- Untracked.

Snapshots preserve the progress value, target where applicable, unit, calculation method, timestamp and relevant context.

Linked Commitment progress must not automatically increase Goal progress unless the Goal's configured calculation method explicitly permits it.

Displayed progress may be capped at 100% while the underlying measured value remains greater than the target.

### 11.3 Progress corrections

Corrections are independently persisted and linked to original measurements.

They must preserve the original record, corrected value or details, reason and timestamp.

The current valid contribution must be calculated from the original measurement and its applicable corrections or reversals. The original measurement must never be silently overwritten. Correction and reversal history must remain independently traceable.

The precise correction and reversal representation remains a detailed-design decision.

## 12. Constraints and uniqueness

The physical PostgreSQL schema must eventually enforce these logical invariants.

| Area | Required invariant |
|---|---|
| Identifiers | Unique UUIDv7 primary identifiers |
| Ownership | Non-null ownership on owner-scoped records |
| Milestones | Exactly one valid parent Goal |
| Occurrences | Exactly one valid parent Commitment |
| Progress | Valid occurrence and Goal references |
| Categories | At most one primary Category per Commitment |
| Tags | No duplicate Commitment–Tag association |
| Dependencies | No self-dependencies or cycles |
| Recurrence | No overlapping effective versions |
| Occurrences | Unique stable occurrence identity |
| Postponements | Valid original and revised schedule |
| Corrections | Valid original measurement reference |
| Templates | Separate Goal and Commitment template identities |
| Attachments | Valid File Management references |

Additional requirements:

- Use foreign keys for valid relationships.
- Use composite foreign keys where ownership must be enforced across references.
- Use CHECK constraints for straightforward value and range validation.
- Use unique indexes for uniqueness requirements.
- Use transactional application validation for complex rules.
- Never rely exclusively on frontend validation.

Dependency-cycle prevention and complex recurrence invariants require carefully designed transactional enforcement.

## 13. Transaction and concurrency requirements

TXN-001 through TXN-011 govern this section.

| Decision | Requirement |
|---|---|
| TXN-001 | Application services coordinate cross-aggregate operations. |
| TXN-002 | Every business operation has an explicit atomicity boundary. |
| TXN-003 | Goal progress snapshots commit with progress-changing operations. |
| TXN-004 | Commitment lifecycle changes and eligible occurrence reconciliation are atomic. |
| TXN-005 | Recurrence changes and affected occurrence reconciliation are atomic. |
| TXN-006 | Optimistic locking protects ordinary aggregate updates. |
| TXN-007 | Pessimistic locking protects recurrence and lifecycle coordination. |
| TXN-008 | Database constraints enforce occurrence uniqueness. |
| TXN-009 | Domain events use a transactional outbox. |
| TXN-010 | Event consumers support idempotent processing. |
| TXN-011 | Progress corrections preserve original records. |

### 13.1 Transactional operations

Explicit transaction boundaries are required for:

- Goal progress updates.
- Milestone completion and corresponding Goal progress snapshots.
- Commitment pause and eligible occurrence cancellation.
- Commitment discontinuation and eligible occurrence cancellation.
- Recurrence changes and affected occurrence reconciliation.
- Occurrence completion and corresponding outbox event creation.
- Progress corrections and corresponding history records.
- Business changes and their required audit records, where applicable.
- Business changes and their Outbox Events in the same transaction, where domain events are required.

### 13.2 Concurrency

Use:

- Optimistic locking for ordinary aggregate updates.
- Pessimistic locking for recurrence and lifecycle coordination.
- Database uniqueness constraints for occurrence generation.
- Idempotency for retryable operations.

### 13.3 Large operations

The initial strategy for lifecycle and recurrence reconciliation is an atomic database transaction using set-based operations where practical.

A recoverable multi-stage workflow should only be introduced if measured scale or operational constraints justify it.

## 14. Indexing and query requirements

Indexes must support actual application access patterns.

| Entity | Important query patterns |
|---|---|
| Goals | Owner, lifecycle, priority, target date |
| Milestones | Owner, Goal, lifecycle |
| Commitments | Owner, lifecycle, priority, Category |
| Commitment Occurrences | Owner, Commitment, scheduled date, state |
| Commitment Progress Entries | Occurrence, recorded timestamp |
| Goal Progress Snapshots | Goal, snapshot timestamp |
| Recurrence Versions | Commitment, effective period |
| Occurrence Postponements | Occurrence, postponement timestamp |
| Dependencies | Prerequisite and dependent identifiers |
| Tags | Owner, tag name, association |
| Audit Records | Owner, entity reference, timestamp |
| Outbox Events | Delivery status, creation timestamp |

Indexing principles:

1. Include ownership in indexes supporting owner-scoped queries.
2. Avoid unnecessary indexes that increase write costs.
3. Use composite indexes where query patterns justify them.
4. Evaluate partial indexes for frequently queried active records.
5. Validate indexes against PostgreSQL execution plans.
6. Support efficient pagination and chronological history retrieval.

No specific physical index implementation is approved by this document.

## 15. Security and Row-Level Security

### 15.1 Application security

Every operation must verify:

- Authentication.
- Ownership.
- Authorization.
- Valid aggregate relationships.
- Valid lifecycle transitions.

### 15.2 PostgreSQL RLS

Every owner-scoped table must have appropriate Row-Level Security policies.

The design must account for:

- Transaction-scoped owner context.
- Connection-pool isolation.
- Background worker ownership context.
- SELECT, INSERT, UPDATE and DELETE policies.
- Table-owner RLS bypass behaviour.
- Database roles without BYPASSRLS.

### 15.3 Sensitive information

- Do not expose private personal records through logs.
- Protect audit information.
- Validate imports and attachments.
- Keep exports private.
- Prevent cross-owner access.
- Audit sensitive operations.

RLS is defense-in-depth. It does not replace backend authorization or protect against a database credential capable of arbitrarily changing its owner context.

## 16. Domain events and transactional outbox

Goals and Commitments owns the generation of events arising from its business operations.

Examples include:

- Goal completed.
- Goal abandoned.
- Milestone completed.
- Commitment paused.
- Commitment discontinued.
- Commitment Occurrence completed.
- Commitment Occurrence missed.
- Commitment recurrence changed.

### 16.1 Outbox persistence

Every Outbox Event must preserve:

- Unique event identifier.
- Owner reference.
- Event type.
- Aggregate identifier.
- Aggregate type.
- Event creation timestamp.
- Necessary event payload.
- Delivery status.
- Retry information.

### 16.2 Delivery requirements

1. Business changes and outbox records commit in the same transaction.
2. Only committed events may be published.
3. Delivery failures support retries.
4. Consumers are idempotent.
5. Duplicate delivery does not duplicate business effects.
6. Out-of-order delivery is handled safely.
7. Sensitive personal information is not unnecessarily included in event payloads.

The transactional outbox is not a replacement for authoritative domain records.

## 17. Attachments and File Management

Goals and Commitments owns attachment associations.

File Management owns:

- File content.
- Physical or object storage.
- File metadata.
- Validation.
- Upload and download authorization.
- Storage lifecycle.

Supported attachment associations:

| Domain entity | Attachment support |
|---|---|
| Goal | Yes |
| Milestone | Yes |
| Commitment | Yes |
| Commitment Occurrence | Yes |

Integrity requirements:

- Every association references an existing File Management record.
- File ownership must be validated.
- Associations must not expose private files.
- Removing an association must not automatically delete a shared file.
- Attachment changes must be auditable.
- Attachment presence must never imply completion.

The physical representation of attachment associations remains open for PostgreSQL schema design.

## 18. Cross-module integration boundaries

| External module | Integration boundary |
|---|---|
| Projects | Supports approved Goal–Project references and the Commitment's optional reference to one Project-owned record. Projects owns project execution and progress; Goals and Commitments owns its Goal and Commitment records and their progress rules. |
| Calendar | Owns reminder schedules and timing. |
| Notifications | Owns notification delivery. |
| File Management | Owns file content and storage. |
| Auditing | Owns shared audit infrastructure. |
| Analytics | Consumes domain information; does not modify authoritative records. |
| Dashboard | Reads relevant domain information; does not become a source of truth. |

Integration requirements:

1. Cross-module references use stable identifiers.
2. No module duplicates another module's authoritative records.
3. Domain operations remain within the owning module.
4. Cross-module failures must not corrupt committed source records.
5. Event consumers must be idempotent.
6. Cross-module contracts must be explicit.

## 19. Decision traceability

The following traceability matrix maps every approved domain decision to the relevant logical model responsibility.

| Decision | Logical model coverage |
|---|---|
| GOAL-001 | Separate Commitment and Occurrence entities |
| GOAL-002 | Rolling-window occurrence generation |
| GOAL-003 | Versioned recurrence and future-only reconciliation |
| GOAL-004 | Occurrence Postponement history |
| GOAL-005 | Historical Missed state and late completion |
| GOAL-006 | Commitment lifecycle and occurrence reconciliation |
| GOAL-007 | Commitment discontinuation and history preservation |
| GOAL-008 | Completion confirmation and optional evidence associations |
| GOAL-009 | Occurrence cancellation and historical preservation |
| GOAL-010 | Deadline, grace and occurrence scheduling context |
| GOAL-011 | Scheduling modes and occurrence snapshots |
| GOAL-012 | Completion criteria and occurrence snapshots |
| GOAL-013 | Partial Commitment Progress Entries |
| GOAL-014 | Progress history and corrections |
| GOAL-015 | Measurement units and compatibility |
| GOAL-016 | Commitment and occurrence priority |
| GOAL-017 | Category classification |
| GOAL-018 | Reusable Tags |
| GOAL-019 | Goal and Commitment descriptive records |
| GOAL-020 | Ownership and cross-module references |
| GOAL-021 | Commitment start/end scheduling constraints |
| GOAL-022 | Commitment Dependency |
| GOAL-023 | Goal and Milestone relationships |
| GOAL-024 | Goal progress methods and snapshots |
| GOAL-025 | Goal lifecycle and history |
| GOAL-026 | Goal priority |
| GOAL-027 | Goal target dates |
| GOAL-028 | Goal and Commitment Templates |
| GOAL-029 | Calendar reminder ownership and Notifications delivery |
| GOAL-030 | Read-only analytics and historical measures |
| GOAL-031 | Versioned recurrence rules |
| GOAL-032 | IANA timezone and DST context |
| GOAL-033 | Recurrence exclusions and occurrence history |
| GOAL-034 | Stable occurrence identity and concurrency safety |
| GOAL-035 | Archival, retention and deletion integrity |
| GOAL-036 | Attachment associations and File Management ownership |
| GOAL-037 | Searchable entity attributes and ownership |
| GOAL-038 | Private export support |
| GOAL-039 | Import validation and transactional integrity |
| GOAL-040 | Domain audit records |
| GOAL-041 | Explicit Goal completion and historical snapshots |
| GOAL-042 | Goal abandonment and reopening history |
| GOAL-043 | Dashboard read requirements |
| GOAL-044 | Transactional and referential integrity |
| GOAL-045 | Accessibility requirements for consuming interfaces |
| GOAL-046 | Security, ownership and RLS |
| GOAL-047 | Query and indexing requirements |
| GOAL-048 | Offline synchronization and conflict requirements |
| GOAL-049 | Explicit archive restoration |
| GOAL-050 | Recurrence preview and atomic reconciliation |
| GOAL-051 | Commitment Occurrence state machine |
| GOAL-052 | Milestone state machine |
| GOAL-053 | Milestone Dependency |
| GOAL-054 | Goal and Milestone progress history |
| GOAL-055 | Cloning with fresh identifiers and no historical transfer |
| GOAL-056 | Bulk operations and per-record results |
| GOAL-057 | Validation requirements |
| GOAL-058 | Domain events and transactional outbox |
| GOAL-059 | Consolidated specification and approval before implementation |

### 19.1 Aggregate decision traceability

| Decision | Coverage |
|---|---|
| AGG-001 | Goal aggregate root |
| AGG-002 | Milestone aggregate root |
| AGG-003 | Commitment aggregate root |
| AGG-004 | Commitment Occurrence aggregate root |
| AGG-005 | Category, Tag and Template supporting aggregates |
| AGG-006 | Identifier-based cross-aggregate relationships |
| AGG-007 | Preservation of domain ownership |

### 19.2 Transaction decision traceability

| Decision | Coverage |
|---|---|
| TXN-001 | Application service coordination |
| TXN-002 | Explicit atomicity boundaries |
| TXN-003 | Atomic Goal progress snapshots |
| TXN-004 | Commitment lifecycle reconciliation |
| TXN-005 | Atomic recurrence reconciliation |
| TXN-006 | Optimistic locking |
| TXN-007 | Pessimistic locking |
| TXN-008 | Database occurrence uniqueness |
| TXN-009 | Transactional outbox |
| TXN-010 | Idempotent event consumption |
| TXN-011 | Immutable original progress records |

### 19.3 Database decision traceability

DB-001 through DB-006 remain governing database architecture decisions. Their implementation details must be preserved during physical schema design.

## 20. Outstanding design questions

The logical model intentionally does not resolve every physical implementation detail.

| Question | Current position |
|---|---|
| Goal progress weighting and calculation details | Not fully specified; requires further design. |
| Goal–Project relationship cardinality and persistence | Cardinality and representation are not established by the approved domain specification. |
| Commitment–Milestone relationship cardinality and persistence | Cardinality and representation remain unresolved. |
| Nonexistent local times during DST transitions | Policy remains unresolved. |
| Ambiguous local times during DST transitions | A deterministic policy is required; the exact policy remains unresolved. |
| Deadline and grace evaluation by scheduling mode | Exact boundary and evaluation semantics require detailed design; no implicit deadline may be introduced. |
| Progress correction and reversal representation | The logical preservation and valid-contribution rules are established; the precise representation remains unresolved. |
| Recurrence effective-period boundary semantics | Inclusive or exclusive boundary interpretation remains unresolved and must be consistent across recurrence selection, generation and reconciliation. |
| Historical occurrence snapshot attributes and versioning | Required historical context is established; exact attributes and versioning representation remain detailed-design decisions. |
| Polymorphic attachment association persistence | Physical representation remains open. |
| Exact PostgreSQL index definitions | Deferred to physical schema design. |
| Exact SQL constraints for dependency-cycle prevention | Deferred to physical schema design. |
| Audit infrastructure table ownership | Shared Auditing owns infrastructure. |
| Outbox retention and delivery operations | Requires infrastructure-level design. |
| Discipline Record | Unresolved conceptual candidate; not an approved entity. |

These questions must not be silently converted into approved implementation decisions.

## 21. Acceptance criteria

The logical data model is ready for formal approval when:

1. All entities have documented responsibilities.
2. All aggregate boundaries are respected.
3. All established relationships and cardinalities are documented; unresolved cardinalities and persistence representations are explicitly identified as open design questions.
4. Ownership and referential integrity are defined.
5. Historical records have preservation rules.
6. Recurrence and occurrence persistence are addressed.
7. Progress and correction history are addressed.
8. Dependency integrity is addressed.
9. Transaction and concurrency requirements are documented.
10. Security and RLS requirements are included.
11. Domain events and outbox requirements are documented.
12. Attachment ownership is clearly defined.
13. Cross-module boundaries are respected.
14. All GOAL, AGG and TXN decisions are traceable.
15. Unresolved design questions are explicitly recorded.
16. The owner reviews and approves the consolidated document.

## 22. Implementation authorization boundary

Approval of this logical data model does not authorize physical implementation.

A separate design and approval stage is required for:

- PostgreSQL table definitions.
- Column types and nullability.
- Primary and foreign keys.
- Unique and CHECK constraints.
- Index definitions.
- RLS policies.
- SQLAlchemy mappings.
- Alembic migration strategy.

No production database changes or infrastructure provisioning may proceed without the relevant explicit approval.

---

**End of logical data model draft.**
