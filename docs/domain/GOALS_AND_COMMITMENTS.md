# AmasOS Goals and Commitments Domain Specification

## 1. Status, purpose and scope

**Status:** Approved domain specification.
**Decision coverage:** GOAL-001 through GOAL-059.
**Approval:** Approved by the owner on 2026-12-30.
**Implementation status:** Not authorized by this document alone.

This document consolidates the approved conceptual design decisions for the Goals and Commitments module. It defines domain responsibilities, concepts, lifecycle rules, scheduling behaviour, historical integrity, cross-module boundaries, and acceptance criteria.

It is a domain specification, not a production database schema or implementation design. It does not approve PostgreSQL tables, SQLAlchemy models, Alembic migrations, API endpoints, UI screens, queue technology, or deployment resources. Those require subsequent design and review.

### 1.1 Scope

The module manages:

- Personal goals and desired outcomes.
- Milestones and measurable checkpoints.
- Commitments and recurring responsibilities.
- Individual commitment occurrences.
- Progress records and completion history.
- Dependencies, categories, tags and templates.
- Goal and commitment reporting information.

The application remains private and single-owner. This specification does not introduce teams, organizations, invitations, shared workspaces, or collaboration.

### 1.2 Governing architecture

This specification must be read consistently with:

- `docs/PRODUCT_REQUIREMENTS.md`
- `docs/SYSTEM_ARCHITECTURE.md`
- `docs/DATABASE_SCHEMA.md`
- `docs/DOMAIN_MODEL.md`
- `docs/TESTING_STRATEGY.md`
- `SECURITY.md`

The module is part of the AmasOS modular monolith. It owns its domain rules and authoritative records. Other modules interact through explicit interfaces and references rather than duplicating its data.

## 2. Domain principles and terminology

### 2.1 Core concepts

| Concept | Meaning |
|---|---|
| Goal | A meaningful outcome the owner wants to achieve. |
| Milestone | A measurable or meaningful checkpoint contributing to a goal. |
| Commitment | An ongoing intention, responsibility, or repeated action. |
| Commitment occurrence | One specific scheduled instance of a commitment. |
| Progress entry | A timestamped record of measured progress against a commitment occurrence. |
| Completion | An explicit confirmation that the relevant goal, milestone, or occurrence has been completed. |
| Template | A reusable starting configuration, not an active goal or commitment. |

A goal describes an outcome. A commitment describes an action or responsibility. A milestone marks a checkpoint. An occurrence represents one instance of a commitment. These concepts must not be collapsed into one generic task record.

### 2.2 General invariants

- Every user-owned record is associated with the single AmasOS owner.
- Each domain entity has one authoritative owning module.
- Backend authorization is mandatory; frontend visibility is not an authorization boundary.
- Cross-module references must preserve owner boundaries.
- Historical facts must not be silently overwritten or discarded.
- State transitions and corrections must use approved domain operations.
- Derived summaries must not become competing authoritative records.
- Important operations must be transactional, auditable where specified, and safe under retries and concurrent execution.

## 3. Entity catalogue and ownership

The following is a conceptual catalogue. It does not prescribe physical tables or final aggregate boundaries.

| Concept | Authoritative owner | Responsibility |
|---|---|---|
| Goal | Goals and Commitments | Desired outcome, lifecycle, target and progress method. |
| Milestone | Goals and Commitments | Checkpoint belonging to a goal. |
| Commitment | Goals and Commitments | Ongoing responsibility and recurrence configuration. |
| Commitment occurrence | Goals and Commitments | One generated or individually created commitment instance. |
| Progress entry | Goals and Commitments | Timestamped measurement or progress record. |
| Goal progress snapshot | Goals and Commitments | Historical view of measurable goal progress at a point in time. |
| Category | Goals and Commitments | Primary classification for a commitment. |
| Tag | Goals and Commitments | Reusable user-created label. |
| Template | Goals and Commitments | Reusable starting configuration for goals or commitments. |
| Dependency | Goals and Commitments | Prerequisite relationship between commitments or milestones. |
| Reminder schedule | Calendar and Reminders | Timing and scheduling of reminders. |
| Notification delivery attempt | Shared Notifications | Delivery execution, result and failure history. |
| Attachment association | Goals and Commitments; Shared File Management | Goals and Commitments owns the domain association; Shared File Management owns private file content, validation and storage lifecycle. |
| Audit record | Shared Auditing capability | Historical record of significant changes, with domain-specific event information. |
| Project and task | Projects | Project execution records. Projects may reference goals through approved interfaces. Commitments may reference one project as defined in section 5.8. |
| Calendar event | Calendar and Reminders | Scheduled event that may be associated with a commitment. |
| Discipline Record | Unresolved candidate | Appears in the existing conceptual domain model but is not established here as a separate authoritative entity. Its scope, ownership and disposition require explicit design. |

The precise entity attributes, cardinalities, aggregate boundaries, and persistence mappings remain to be designed. File content and storage ownership must remain distinct from the domain-owned attachment association.

## 4. Goals, milestones and progress

### 4.1 Goal definition

A goal represents a desired outcome. A goal:

- Has a required title.
- May have a description.
- May have a target completion date.
- Has a priority.
- Has a lifecycle state.
- Selects a progress-tracking method, or is explicitly untracked.
- May contain multiple milestones.
- May reference commitments, projects and relevant activities without taking ownership of them.
- May exist without milestones.

### 4.2 Goal lifecycle

The approved goal states are:

- **Draft** — newly created goal not yet active.
- **Active** — currently pursued and included in active goal summaries.
- **Paused** — temporarily inactive while retaining its information and history.
- **Completed** — explicitly confirmed as achieved.
- **Abandoned** — explicitly discontinued without being achieved.
- **Archived** — retained but removed from ordinary active views.

New goals begin in Draft. Only Active goals contribute to active dashboard summaries by default. Archived and Abandoned goals remain available to historical reporting.

Restoring an archived goal is explicit and audited. Restoration preserves its identifier, milestones, progress and history. It does not automatically reactivate the goal or reactivate, resume or otherwise change related commitments and projects. The desired lifecycle state after restoration must be explicit and validated.

Pausing a goal preserves its milestones, commitments, progress and history. Goal lifecycle changes do not automatically delete, complete, abandon, pause or otherwise change related commitments or projects.

A goal may be reopened from Completed or Abandoned only through an explicit operation. Reopening must preserve the previous completion or abandonment history and be auditable. The precise resulting lifecycle state must be explicit in the operation and validated by the domain.

Abandoning a goal requires an explicit action and confirmation. An explanation is optional. The abandonment timestamp is recorded. Abandonment does not cascade to milestones, commitments or projects. Cancelling a Draft goal must remain distinguishable from abandoning an Active goal.

### 4.3 Goal completion

- Reaching 100% progress does not automatically complete a goal.
- The system may prompt the owner to confirm completion.
- Completion requires explicit user confirmation.
- Record the completion timestamp.
- An optional note or evidence may accompany completion.
- Completing all milestones does not automatically complete the goal.
- Reopening is explicit and preserves the prior completion history.
- Manual progress reaching 100% follows the same explicit confirmation rule.
- Goal completion does not automatically complete related commitments or projects.

### 4.4 Goal priority

Goal priority values are **Critical, High, Normal, Low**, with **Normal** as the default.

Priority may be changed regardless of lifecycle state. A priority change must not rewrite historical progress. A milestone may override its parent goal's priority. Priority may inform dashboard sorting and analytics but must not automatically change schedules, deadlines, or lifecycle state.

### 4.5 Goal target dates

A goal may have an optional target completion date. This is distinct from milestone target dates.

- A goal may have a target date even when its milestones do not.
- Milestones may have their own optional target dates.
- Changing a target date preserves the previous value in history.
- Passing a target date does not automatically complete or abandon the goal.
- Dashboard and analytics may identify overdue goals.
- Date interpretation must respect the configured timezone.

### 4.6 Milestones

A goal may contain zero or more milestones. A milestone has:

- A required title.
- An optional description.
- An optional target date.
- A lifecycle state.
- Optional references to relevant commitments and projects.

Approved milestone states are **Not Started, In Progress, Completed, Cancelled**.

Completing a milestone does not complete its parent goal. Completion is explicit and timestamped. Changes must preserve historical completion information. Cancelled milestones remain accessible for history and reporting.

### 4.7 Milestone state transitions

Approved transitions:

- Not Started → In Progress.
- Not Started → Cancelled.
- In Progress → Completed.
- In Progress → Cancelled.
- Completed → explicitly reopened.
- Cancelled → explicitly reopened.

The backend validates every transition. Completion is explicit and timestamped. Reopening preserves the previous completion record. Reopening a cancelled milestone is explicit. A cancelled milestone remains accessible. No milestone transition automatically changes the parent goal's lifecycle.

The exact target state selected during a reopen operation must be explicit and validated; it must not be guessed by the UI or persistence layer.

### 4.8 Milestone dependencies

A milestone may depend on one or more other milestones.

- Dependencies must reference milestones valid for the owner.
- Circular dependencies are prohibited.
- Blocked milestones must be identifiable.
- Completing a prerequisite does not automatically complete a dependent milestone.
- The owner may explicitly override a dependency block, recording the reason and timestamp.
- Changes to prerequisite milestones must not erase dependent milestone history.

### 4.9 Goal progress methods

A goal selects one of these methods:

1. **Milestone-based:** derived from completed milestones.
2. **Target-based:** based on a defined target and measurement unit.
3. **Manual:** explicitly controlled by the owner.
4. **Untracked:** no progress percentage is maintained.

Linked commitments do not automatically increase goal progress unless an explicit configuration defines that relationship. Any configured contribution from another module must use an explicit, validated integration contract; the source module retains ownership of its execution records. Changing a progress method must preserve historical progress information.

Displayed progress percentage is capped at 100%, even if the underlying measured value exceeds the target. The underlying value must not be discarded merely because the display is capped.

### 4.10 Goal progress history

Whenever measurable goal progress changes, a timestamped snapshot is retained. A snapshot records at least:

- Progress value.
- Timestamp.
- Calculation method used at that time.
- The target and measurement unit applicable at that time, where relevant.
- The progress method and calculation configuration or version applicable at that time.
- Relevant milestone configuration needed to interpret the calculation, without making the snapshot a competing authoritative source.

Target changes preserve prior target values. Adding, removing or cancelling milestones must not erase completed-milestone history. Historical trends must be possible.

Current progress is recalculated from authoritative records and rules; a cached percentage is not the authoritative source. Corrections preserve previous history. Historical reports must reflect the target and calculation rules that applied at the relevant time.

Milestone weighting, treatment of cancelled milestones, and the effect of adding or removing milestones on the denominator remain unresolved calculation-policy decisions. Equal weighting or any other formula must not be assumed before that policy is explicitly designed.

## 5. Commitments and occurrences

### 5.1 Commitment definition

A commitment represents an ongoing intention, responsibility or repeated action. It is separate from its individual occurrences.

A commitment:

- Has a required title.
- May have a description and instructions/context.
- Has an effective start date.
- May have an end date.
- Has a scheduling mode and, where recurring, a recurrence rule.
- Has a priority.
- May have a primary category and multiple tags.
- May define completion criteria and measurement units.
- May define a deadline and grace period.
- May have reminder preferences.
- May reference multiple goals, one project, and relevant milestones.
- May have dependencies on other commitments.
- Has a lifecycle that controls future occurrence generation.

The commitment title is required. Description, instructions and context are optional. Plain text is the initial content format; a complex rich-text editor is not required. Updating commitment notes must not rewrite historical occurrences. An occurrence may have its own notes. Historical notes remain available after archival or discontinuation.

### 5.2 Commitment and occurrence separation

A Commitment represents the ongoing responsibility. A Commitment Occurrence represents one particular instance.

- Each occurrence has its own schedule, state and outcome.
- Completing an occurrence does not complete the parent commitment.
- Parent pause, archive or discontinuation must not erase occurrence history.
- Occurrences preserve the relevant schedule, mode, target, unit and priority values as they applied when generated.
- Where applicable, historical context also preserves the recurrence-rule version, timezone, deadline and grace configuration, completion criteria, and relevant classification values needed to interpret the occurrence as originally generated.
- Changes to parent configuration affect future occurrences unless a specific approved rule states otherwise.
- The exact snapshot attributes and versioning representation remain detailed-design decisions.

### 5.3 Commitment lifecycle

A commitment may be active, paused, archived or discontinued as defined by its lifecycle operations. The exact persisted state vocabulary and transition table must be specified during detailed implementation design without weakening the behaviours below.

**Pause:**

- No new occurrences are generated during the pause.
- Completed and missed occurrences remain unchanged.
- Uncompleted future occurrences within the pause are cancelled with reason `Commitment paused`.
- The original recurrence configuration is retained.
- Resuming establishes a new effective date and future generation continues from that date.
- History is preserved.

**Discontinue:**

- Stops future occurrence generation.
- Completed, missed and postponed occurrences are preserved.
- Uncompleted future occurrences are cancelled with an auditable reason.
- The commitment remains available for historical reporting.
- It cannot be resumed directly; reactivation requires an explicit action or creation of a new commitment. The exact reactivation workflow is a separate design detail.

**Archive and restore:**

- Archiving is the preferred way to remove inactive records from ordinary views.
- Restoring an archived commitment is explicit and audited.
- Restoration preserves occurrences and progress.
- Restoration does not automatically restart recurrence.
- Related records are not automatically reactivated.
- Dependencies and references must be validated; inability to restore must be explained.
- Original identifiers are preserved.

Archiving and discontinuation are distinct operations. Restoring an archived commitment must not be treated as permission to resume a discontinued commitment.

### 5.4 Start and end dates

- An effective start date is required.
- An optional end date stops future occurrence generation.
- End date must not precede start date.
- Already generated occurrences remain preserved.
- No occurrences are generated beyond the end date.
- Without an end date, the commitment continues until paused, discontinued or otherwise changed.
- Date changes affect future scheduling and must not rewrite historical occurrences.

### 5.5 Commitment priority

Priority values are **Critical, High, Normal, Low**, with **Normal** as the default.

- Priority may be changed at any time.
- Historical occurrences retain the priority that applied when they were generated.
- New occurrences inherit the current commitment priority.
- An individual occurrence may override inherited priority.
- Priority does not automatically postpone, cancel or complete an occurrence.
- Dashboard and analytics may sort or report by priority.

### 5.6 Categories and tags

**Categories:**

- Predefined and custom categories are supported.
- A commitment has one primary category.
- Custom categories may be created, renamed and archived.
- Category does not determine ownership or lifecycle.
- Archiving a category does not delete commitments or their history.
- Category changes do not rewrite historical occurrence snapshots.

**Tags:**

- Multiple reusable user-created tags are supported.
- Tags may be shared across commitments.
- Tag changes do not rewrite occurrence history.
- Search and filtering may use tags.
- Archiving or deleting a tag does not delete commitments or occurrences.

### 5.7 Commitment templates

Predefined and user-created templates may be provided for goals and commitments.

Templates are starting configurations, not active records. The owner can customize a template before saving a new goal or commitment. Updating a template does not modify records previously created from it.

Templates may include suggested milestones, schedules, priorities, categories and other configuration. Archiving a template does not affect existing records.

### 5.8 Commitment ownership and references

Every commitment belongs to the single AmasOS owner.

A commitment may:

- Reference multiple goals.
- Reference one project.
- Reference relevant milestones.

The project reference is a reference from the Commitment record to an authoritative Project record. It does not transfer ownership of the Commitment to Projects or create a separate Projects-owned commitment or task relationship. References must not duplicate authoritative records. Archiving or deleting a related goal or project must not automatically delete the commitment. Cross-module references must preserve owner boundaries and referential integrity.

## 6. Scheduling, recurrence and timezones

### 6.1 Scheduling modes

Each commitment occurrence retains its scheduling mode and schedule values. The supported modes are:

- **Date-based:** due on a particular date, without a specific time.
- **Time-based:** due at a particular local time.
- **Flexible window:** due within an explicitly defined time window, such as 06:00–21:00.

Time-based schedules use the configured IANA timezone. Flexible windows have explicit start and end values. Missed evaluation respects the selected mode. Changing a commitment's mode affects future occurrences and does not rewrite existing occurrence history.

### 6.2 Recurrence patterns

Supported recurrence patterns include:

- Daily, including intervals.
- Weekly, including selected weekdays.
- Monthly, including a day-of-month or weekday pattern.
- Yearly.
- Practical custom intervals.

Every recurring commitment has an explicit IANA timezone. Invalid calendar dates must be handled predictably; the system must not silently shift an invalid date to another date.

The exact supported recurrence-rule grammar and invalid-date policy must be specified and tested before implementation.

### 6.3 Rolling-window generation

Recurring commitments generate occurrences ahead within a configurable rolling window.

- Do not generate an unlimited lifetime of future records.
- Generate upcoming occurrences within the configured horizon.
- Extend the horizon as time advances.
- Preserve historical occurrences.
- Respect recurrence rules and timezone semantics.
- Avoid duplicate generation.
- Stop generation during pauses, after discontinuation, and beyond an end date.

The window duration and operational cadence are implementation configuration decisions to be specified separately.

### 6.4 Recurrence changes

A recurrence-rule change applies to future occurrences from an explicit effective date.

- Completed, missed and historical occurrences remain unchanged.
- Postponement history is retained.
- Future occurrences invalidated by the new rule are cancelled with an auditable reason rather than deleted.
- New occurrences are generated under the new rule.
- Duplicate occurrences must not be created.
- The previous rule and effective date are retained in audit history.
- The owner receives a preview of future affected occurrences and confirms the change.
- The operation must be atomic or safely recoverable.

### 6.5 Timezone and daylight-saving behaviour

- Every recurring commitment has an explicit IANA timezone.
- Changing the owner's default timezone does not silently change existing commitments.
- An explicit timezone change is possible and must be auditable.
- Time-based recurrence preserves the intended local wall-clock time through daylight-saving transitions.
- Nonexistent local times require a documented policy before implementation.
- Ambiguous local times require deterministic handling.
- Existing occurrence instants and completion history are never rewritten.
- Date-based schedules remain date-based and must not acquire artificial times.

AmasOS initially defaults to `Africa/Lagos`, but each recurring commitment retains its own explicit timezone.

### 6.6 Skipped dates and exclusions

A commitment may define specific date exclusions, recurring-pattern exclusions and, where supported, optional holiday calendars.

- Excluded dates are skips, not missed occurrences.
- Previously generated occurrences are not deleted when exclusions change.
- Exclusion changes affect future generation only.
- Exceptions retain their reason and timestamp.
- The system does not automatically move a skipped occurrence to another date.

### 6.7 Occurrence uniqueness and concurrency

- Every occurrence has a stable identity for its intended recurrence instance.
- The same intended recurrence instance must not be generated more than once.
- Database constraints must enforce the required uniqueness.
- Concurrent workers must not create duplicates.
- Generation and retries must be idempotent.
- Recurrence changes must not create duplicates.
- Retries must not alter historical records.
- Conflicts must be handled safely and made observable.

The exact recurrence-instance key and database constraint design remain implementation details to be specified during data modelling.

### 6.8 Missed evaluation, deadlines and grace periods

Each commitment may optionally define a completion deadline and an independently configurable grace period.

An occurrence becomes Missed only after its currently applicable deadline and grace period have elapsed without completion or cancellation. Postponement changes the effective schedule used for subsequent evaluation; it does not permanently exempt the occurrence from missed evaluation.

- If no grace period is configured, the applicable deadline determines when the occurrence becomes Missed.
- Evaluation uses the commitment's configured timezone.
- The evaluation must respect date-based, time-based and flexible-window scheduling modes.
- After postponement, the revised applicable deadline and grace period are evaluated. If they subsequently elapse without completion or cancellation, the occurrence becomes Missed.
- The original schedule and every postponement remain in history.
- A late completion does not erase the missed history.

The exact mapping between a scheduling mode, its deadline, and the grace-period boundary must be made explicit in implementation design and tests. No implicit deadline should be invented for a mode where the owner has not configured one.

## 7. Commitment occurrence lifecycle and operations

### 7.1 Occurrence states

The approved occurrence states are:

- Scheduled
- Postponed
- Completed
- Missed
- Cancelled

### 7.2 State transitions

Approved transitions:

- Scheduled → Completed.
- Scheduled → Missed.
- Scheduled → Postponed.
- Scheduled → Cancelled.
- Postponed → Completed.
- Postponed → Missed.
- Postponed → Postponed, for another postponement.
- Postponed → Cancelled.
- Missed → Completed, as a late completion.

Completed occurrences are not ordinarily transitioned to another state. A correction must use an explicit auditable correction operation that preserves the original completion history. Cancelled is terminal.

The backend validates transitions, records relevant timestamps, and enforces transactional and concurrency-safe operations. A late completion preserves the prior missed event. A cancelled occurrence cannot be completed.

### 7.3 Postponement

Postponement changes the future schedule without erasing the original schedule.

- Preserve the original scheduled date and time.
- Record the new scheduled date and time.
- Preserve every postponement in history.
- Do not treat postponement as completion.
- Support multiple postponements without losing earlier schedule values.

The current effective schedule and the sequence of schedule changes must both be recoverable.

### 7.4 Missed occurrences and late completion

After the currently applicable deadline and grace period elapse without completion or cancellation, the occurrence becomes Missed. A postponement changes the effective schedule and therefore the deadline used for subsequent evaluation; it does not exempt the occurrence indefinitely. Multiple postponements remain in history, and the final applicable deadline and grace period are evaluated in the same way.

A missed occurrence:

- Does not disappear.
- Is not automatically completed.
- Is not silently rescheduled.
- May remain Missed.
- May be explicitly completed late, preserving the original missed event and recording the actual completion time.
- May be followed by a separate make-up occurrence if the owner chooses.

Analytics must distinguish on-time completion, late completion and missed outcomes.

### 7.5 Individual cancellation

An individual occurrence may be cancelled without cancelling its parent commitment.

- A cancellation reason is required; it may be selected from predefined reasons or entered as free text.
- Preserve the original scheduled date and time.
- Record the cancellation timestamp.
- Exclude the occurrence from missed calculations.
- Do not automatically create a replacement occurrence.
- Preserve cancellation history for reporting.

### 7.6 Completion criteria

A commitment may use one of these completion criteria:

- Simple confirmation.
- Quantity-based target.
- Duration-based target.

Targets and units are defined by the commitment and snapshotted into generated occurrences. Changing a target affects future occurrences only. Partial progress does not automatically complete an occurrence. Completion confirmation remains separate from evidence.

### 7.7 Progress entries

Commitment progress entries are independent records associated with a commitment occurrence. They record occurrence-level measured progress; they are not the historical record of goal progress.

Goal progress history is represented by Goal progress snapshots and the authoritative measurement records used by the selected goal progress method. This distinction preserves the separate histories and ownership of occurrence progress and goal progress.

Each commitment progress entry records:

- Value.
- Unit.
- Timestamp.
- Associated occurrence.

Progress accumulates toward the occurrence target. Reaching the target may prompt the owner to confirm completion, but must not automatically complete the occurrence.

- Partial progress does not automatically mean completion.
- No progress is automatically carried over to another occurrence.
- Corrections preserve the original entry and record the correction or reversal as a separate auditable operation linked to the original.
- The current valid contribution is calculated from the original entry and its applicable corrections or reversals; the original fact is not silently overwritten.
- Entries must not silently disappear.
- Cumulative progress is calculated from valid entries and their correction history.
- Progress history remains after completion, cancellation or discontinuation.
- Only authorized application operations may modify progress.

### 7.8 Measurement units

Predefined and custom measurement units are supported.

- Store the unit with the commitment and occurrence.
- Keep progress-entry units consistent with the relevant occurrence measurement.
- Do not aggregate incompatible units.
- Preserve the original unit when a measurement definition changes.
- Unit changes affect future configuration without rewriting historical measurements.

### 7.9 Completion confirmation and evidence

The owner may confirm completion without providing evidence.

- Evidence attachments are optional.
- Record who confirmed completion and when.
- Corrections to a completed occurrence preserve the original completion history.
- Attachments do not automatically establish completion.
- Completion verification and evidence are separate concerns.

## 8. Dependencies

### 8.1 Commitment dependencies

A commitment may depend on one or more other commitments.

- Dependencies express prerequisites.
- Circular dependencies are prohibited.
- Blocked commitments must be identifiable.
- Completing a prerequisite does not automatically complete a dependent commitment.
- Changing or discontinuing a prerequisite does not erase dependent commitment history.
- If a prerequisite is paused, archived, discontinued or otherwise becomes inactive or unavailable, the dependency remains historically intact. The dependent record must expose the resulting blocked or unresolved condition for owner review; it must not be silently completed, deleted or treated as unblocked.
- The owner may explicitly override a block, recording a reason and timestamp.

### 8.2 Milestone dependencies

Milestone dependencies follow the rules in section 4.8. Circular dependencies are prohibited, blocked milestones are identifiable, and overrides require an explicit reason and timestamp.

### 8.3 Dependency validation

The domain must validate dependency references, owner boundaries and acyclic relationships. Dependency changes and overrides are auditable. The precise dependency graph representation and transaction strategy remain implementation design work.

## 9. Reminders, notifications and attachments

### 9.1 Commitment reminders

A commitment may have zero or more reminder preferences.

- Reminders may be relative to an occurrence's due time or flexible window.
- Reminder preferences are configurable per commitment.
- Calendar and Reminders owns reminder schedules and timing.
- Shared Notifications owns notification delivery.
- Completing or cancelling an occurrence prevents its pending reminders from being sent.
- Postponement recalculates future reminders while preserving reminder history.
- Notification delivery failures do not change commitment or occurrence lifecycle.
- Reminders may be disabled without disabling the commitment.

### 9.2 Notification reliability boundary

Notification delivery is not authoritative for commitment state. Failed delivery must be observable and retryable without silently changing or corrupting the source occurrence. Delivery attempts belong to shared Notifications infrastructure, not the Goals and Commitments module.

### 9.3 Attachments

Optional multiple attachments may be associated with goals, commitments, milestones and occurrences.

- Shared File Management owns file content and storage.
- Domain records own their attachment references and association meaning.
- Validate file type, size and content.
- Files are private and owner-controlled.
- Archiving or deleting one domain record must not destroy a shared file still referenced elsewhere.
- Removing an attachment preserves the required audit history.
- An attachment does not automatically complete a goal, milestone or occurrence.

## 10. Audit, history and data retention

### 10.1 Audit coverage

Audit history records, at minimum:

- Lifecycle transitions.
- Schedule, deadline, grace-period, priority, target and recurrence changes.
- Progress additions and corrections.
- Dependency changes and overrides.
- Completion, reopening, abandonment, postponement, cancellation, archive and restore operations where applicable.
- Import and bulk-operation outcomes.

Where relevant, record who performed the action, when it occurred, previous and new values, and the reason supplied by the owner.

Where an action is recorded later than the time it actually occurred, preserve the distinction between the event's occurrence time (`occurred_at`) and the time it was recorded by AmasOS (`recorded_at`). Both timestamps must be interpreted consistently and must not be substituted for one another.

Ordinary operations must not silently rewrite audit history. Audit records are private and owner-scoped. Significant changes must be visible in the relevant record's history.

### 10.2 Historical preservation

The domain must preserve meaningful distinctions between current state, historical state changes, progress entries, completion facts, corrections, postponements, cancellations, missed outcomes, archival and permanent deletion.

Historical occurrence snapshots must preserve the relevant schedule, target, unit, priority and other values needed to interpret what was expected at that time.

### 10.3 Archive, deletion and retention

- Archive rather than routinely delete.
- Deleting a commitment must not silently delete occurrences or progress.
- Completed, missed and cancelled occurrences are preserved.
- Permanent deletion is explicit and governed by entity-specific retention policy.
- Do not use indiscriminate cascading deletion.
- Deleting a goal must not automatically delete commitments, projects or milestones without an explicit approved operation.
- Important historical references are protected.
- Archived records remain accessible to reports where appropriate.

The exact retention durations, legal/privacy handling and permanent-deletion workflows require a separate policy decision. This specification does not authorize permanent deletion of any record category by default.

## 11. Search, dashboard and analytics

### 11.1 Search and filtering

Search supports goal and commitment titles and descriptions.

Filtering includes:

- Goal and commitment lifecycle.
- Priority.
- Category.
- Commitment tags.
- Recurrence.
- Scheduling mode.
- Milestone title and state.
- Date ranges.
- Archived records when explicitly requested.

Every search is owner-authorized. Results are paginated and have predictable sorting. Sensitive information must not leak through URLs, logs or unauthorized responses.

### 11.2 Dashboard

The Goals and Commitments dashboard view may present:

- Active goals and progress.
- Upcoming commitment occurrences.
- Overdue and missed occurrences as distinct information.
- Blocked commitments and dependencies.
- Approaching goal and milestone target dates.
- Priority.
- Category and tag filters.

Archived and Abandoned goals are excluded from default active summaries. Quick actions must use the same domain rules and validations as ordinary operations. Dashboard views are read-oriented and do not become authoritative sources of domain data.

### 11.3 Analytics

Analytics may include:

- Completion rate.
- Consistency.
- Missed occurrences, separately from cancelled occurrences.
- Late versus on-time completion.
- Goal progress.
- Milestone performance.
- Historical comparisons.
- Relevant filters and date ranges.

Cancelled occurrences are excluded from completion-rate denominators. Historical calculations use the schedule, target, priority and other expectations that applied at the time. Analytics is read-only and consumes authoritative domain information.

Metric formulas, denominator edge cases, time-window semantics and reporting definitions must be specified before implementation.

## 12. Import, export, cloning and bulk operations

### 12.1 Export

Support CSV for spreadsheet use and JSON for portability and restoration.

Export may include goals, commitments, milestones, occurrences, relationships, progress, completion history and relevant audit information.

- Support selected records or the whole module.
- Support date ranges and filters.
- Preserve timezone, measurement values and units.
- Protect exports as sensitive private data.
- Export must not modify original records.

### 12.2 Import

Support JSON and CSV import.

- Validate input and provide a preview.
- Detect duplicates and conflicts.
- Never silently overwrite existing records.
- Preserve relationships, timestamps, recurrence and units where possible.
- Report successful, rejected and skipped records.
- Allow cancellation before commit.
- Audit the import operation.
- Preserve the provenance of imported historical facts, distinguishing when an event originally occurred from when it was imported.
- Do not represent historical imported activity as a new action performed at import time.

Import must validate owner boundaries and all relevant domain invariants. Exact file formats, versioning and conflict-resolution rules require separate interface design.

### 12.3 Cloning

Goals and commitments may be duplicated using new backend-generated UUIDv7 identifiers.

The owner may choose which related milestones, schedules, categories, tags and descriptions to copy. Dependencies must be explicitly reviewed.

Cloning must never copy historical occurrences, completion events or progress as new activity:

- A duplicated commitment begins with fresh occurrence history.
- A duplicated goal begins with fresh progress history.
- The original record remains unchanged.
- The owner reviews the proposed duplicate before creation.

### 12.4 Bulk operations

The owner may select multiple goals or commitments for supported bulk operations:

- Archive.
- Restore.
- Priority or category update.
- Assign or remove tags.
- Cancel eligible future occurrences.

Bulk operations require a preview of affected records and explicit confirmation. Each record is processed under the same ownership, lifecycle, validation and audit rules as an individual operation. Results report per-record success and failure. Partial failures must be visible and recoverable; the UI must not imply that all records succeeded when they did not.

## 13. Validation and data consistency

### 13.1 Domain validation

At minimum:

- Goal, milestone and commitment titles are mandatory.
- Descriptions and notes are optional.
- Targets must be positive where applicable.
- Measurement units must be valid and consistent.
- End dates must not precede start dates.
- Recurrence rules must be valid for the selected scheduling mode.
- Dependencies must be acyclic.
- References must exist and belong to the same owner.
- Invalid lifecycle transitions must be rejected.
- Schedule and deadline values must be valid for their timezone and scheduling mode.

Errors must be clear, actionable and consistent across API and UI.

### 13.2 Consistency requirements

- The owning module validates domain changes.
- Transaction boundaries protect operations requiring atomicity.
- Cross-module references are validated.
- Archive and deletion operations must not silently invalidate historical references.
- Background jobs are idempotent.
- Failures must not leave unintended partial domain records.
- Concurrent updates must detect and safely handle conflicts.
- History must remain consistent with the approved domain rules.
- Application validation is reinforced by database constraints where appropriate.
- Failures must be observable and recoverable.

## 14. Cross-module integration and domain events

### 14.1 Ownership and interfaces

Goals and Commitments remains the authoritative owner of its goals, milestones, commitments, occurrences and progress records.

Other modules may reference these records through explicit interfaces. They must not directly modify Goals and Commitments authoritative records outside approved domain operations.

Known conceptual relationships include:

- Goals and Projects may reference one another through approved interfaces, without duplicating authoritative records. Goals may consume project progress as an input only through an explicit, configured integration contract.
- The Projects module remains authoritative for project execution records and project progress. Goals and Commitments remains authoritative for goal progress and its calculation; another module must not directly write or redefine that progress.
- A Commitment may reference one Project, as defined in section 5.8. This is a Commitment-owned reference to a Project-owned record; it does not establish a separate Projects-owned commitment relationship or any Task-to-Commitment relationship.
- Goals may reference Learning activities.
- Goals may reference Reading activities.
- Commitments may be associated with Calendar events.
- Analytics reads authoritative domain information.
- Dashboard presents consolidated module information.

The exact cardinality, optionality, progress-contribution mapping and transaction requirements for each relationship must be defined during interface and entity design.

### 14.2 Domain events

Significant domain changes publish events, including:

- Goal completion.
- Commitment occurrence completion.
- Missed occurrences.
- Milestone completion.

Rules:

- The owning module generates its domain events.
- Consumers may react without taking ownership of the source records.
- Events contain stable identifiers, event types and timestamps, including occurrence time where relevant.
- Processing is idempotent.
- Failed delivery is retryable.
- Events contain no unnecessary sensitive information.
- Important events are persisted reliably; a transactional outbox is used where appropriate.
- Event persistence and event-delivery attempts are distinct concerns. A persisted event remains a record of the source-domain change regardless of delivery status; delivery attempts and their outcomes do not redefine the authoritative source record.
- Consumers handle duplicate and out-of-order delivery.
- Cross-module failures must not silently corrupt authoritative source records.

The event catalogue, payload contracts, versioning and delivery guarantees require a separate integration design. Events are not a substitute for authoritative domain queries.

## 15. Security, privacy, accessibility and performance

### 15.1 Security and privacy

- Authentication is required for private application access.
- Backend authorization restricts every operation to the authenticated owner.
- PostgreSQL RLS is required for owner-scoped tables, in addition to backend authorization.
- Owner context is established per transaction and cannot leak through connection pooling.
- Worker processes establish the correct owner context.
- Application database roles must not have `BYPASSRLS`.
- RLS behaviour, including table-owner bypass, must be addressed and tested.
- Sensitive information must not appear in application logs.
- Attachments, imports, exports and cached data remain private and owner-controlled.
- Import content is validated.
- Audit records are protected from ordinary modification.
- Sensitive operations are auditable.

These requirements are consistent with the approved database and system architecture decisions. RLS is defence in depth; it does not independently protect against a compromised application database credential capable of changing its owner context.

### 15.2 Accessibility

The module targets WCAG 2.2 AA.

It must support:

- Keyboard navigation.
- Accessible labels and semantic structures.
- Screen-reader use.
- Status communication that does not rely on colour alone.
- Responsive desktop, tablet and mobile layouts.
- Accessible progress indicators.
- Clear action and validation feedback.
- Confirmation for destructive operations.
- Reduced-motion preferences.

### 15.3 Performance

The implementation must support:

- Pagination for growing record collections.
- Appropriate indexes for owner-scoped queries, dates, states, recurrence and search.
- Efficient occurrence generation.
- Efficient analytics and dashboard queries.
- Background processing for expensive imports and exports.
- Carefully scoped caching with freshness and owner isolation.
- Predictable search performance.

Measurable performance targets and representative data volumes must be established before performance acceptance testing.

### 15.4 Offline behaviour

The initial offline capability is read-oriented.

- Synchronized goals, milestones, occurrences and progress summaries may be available offline.
- Offline data must be marked as potentially stale.
- Offline writes are not enabled until synchronization and conflict-resolution rules are separately designed.
- Reconnection triggers refresh according to the approved synchronization design.
- Private cached data must be protected.
- Connectivity state must be communicated clearly.
- Unsynchronized user data must never be silently discarded.

## 16. Testing and acceptance criteria

### 16.1 Required test coverage

Tests must cover:

- Goal, milestone, commitment and occurrence lifecycle transitions.
- Completion, late completion, reopening, cancellation and correction.
- Recurrence generation and rolling-window extension.
- Recurrence changes and preview confirmation.
- Timezones, daylight-saving edge cases and invalid calendar dates.
- Deadlines, grace periods and missed evaluation.
- Postponement history, multiple postponements, and an occurrence becoming Missed after its revised deadline and grace period expire.
- Progress accumulation, units, targets and corrections, including correction and reversal history.
- Dependency cycles, blocked records and overrides.
- Owner isolation and cross-owner reference rejection.
- Archive, restore and retention safeguards.
- Reminder cancellation and rescheduling behaviour.
- Event publication, duplicate delivery, retries and out-of-order consumption.
- Import/export validation and conflict handling.
- Cloning and bulk-operation partial failures.
- Search, analytics and dashboard correctness.
- Accessibility, security and performance requirements.
- Offline read behaviour and stale-data indicators.

### 16.2 Persistence and worker acceptance

Database constraints must enforce critical ownership, relationship and uniqueness invariants. Worker scheduling and event processing must be idempotent, concurrency-safe, retryable, timezone-aware and recoverable after restart.

Tests must verify that duplicate execution does not create duplicate occurrences or corrupt history, and that failures remain observable.

### 16.3 Definition of done

A Goals and Commitments capability is not complete until:

1. Its behaviour conforms to the approved domain rules.
2. Its ownership and relationships are documented.
3. Authentication, authorization and validation are enforced server-side.
4. Relevant database constraints and transaction boundaries are designed and tested.
5. Historical information and corrections are preserved.
6. Unit, integration and applicable end-to-end tests pass.
7. Background work is safe to retry and recover.
8. Security, privacy and accessibility requirements are validated.
9. Documentation and operational failure behaviour are updated.
10. Changes receive code review and an appropriate migration and recovery plan.

### 16.4 Implementation readiness gate

Before implementation begins:

- All approved decisions GOAL-001 through GOAL-059 must be represented in the reviewed design.
- Entity ownership and relationships must be clear.
- Lifecycle states and permitted transitions must be documented.
- Scheduling, recurrence, deadlines and timezone behaviour must be explicit.
- Historical preservation and audit requirements must be documented.
- Security and owner-isolation requirements must be defined.
- Cross-module integration contracts must be identified.
- Important edge cases and failure scenarios must have expected behaviour.
- The consolidated specification must pass consistency and completeness review.
- The user must explicitly approve the consolidated design document.

Approval of this specification will authorize progression to the next design stage only to the extent explicitly stated in that approval. It does not automatically approve schema, models, migrations, API implementation, infrastructure provisioning or production deployment.

## 17. Open design items — not silently decided here

The following require separate design before the relevant implementation:

- Exact entity attributes, value objects, cardinalities and aggregate boundaries.
- Physical database schema, composite ownership constraints and indexes.
- Exact recurrence-rule representation and invalid-date handling.
- Nonexistent and ambiguous local-time policies.
- Exact deadline and grace-period semantics for each scheduling mode.
- Rolling-window duration and generation cadence.
- Commitment reactivation workflow after discontinuation.
- Exact resulting state when reopening a milestone.
- Goal and milestone progress formulas, milestone weighting, cancelled-milestone denominator treatment, zero-milestone behaviour and historical snapshot details.
- Progress-entry correction and reversal representation.
- Historical occurrence snapshot attributes and recurrence-rule versioning.
- Measurement-unit catalogue and conversion policy.
- Audit event storage and retention periods.
- Permanent-deletion policy and retention durations.
- Reminder timing, delivery channels and provider policies.
- Domain-event catalogue, payload schemas, versioning, persistence, delivery status and delivery guarantees.
- Historical import provenance and the distinction between event occurrence time and recording/import time.
- Import/export file schemas and conflict-resolution rules.
- Search indexing and analytics metric formulas.
- Performance targets and representative data volumes.
- Offline cache and synchronization design.
- API contracts, UI workflows and operational monitoring.
- Project progress integration contracts, including explicit mappings into goal progress.
- Discipline Record disposition: whether it remains a conceptual candidate, is represented by another concept, or requires a separately approved domain design.
- Dependency behaviour when prerequisites are paused, archived, discontinued or otherwise become inactive.
- Audit event-time and recording-time semantics.

These items must be resolved through explicit design work. They must not be filled in by assumptions during implementation.

## Appendix A. Approved decision traceability

This register records the scope of the approved decisions consolidated in this document.

| Decision | Approved subject | Primary sections |
|---|---|---|
| GOAL-001 | Separate Commitment and Commitment Occurrence | 2, 5 |
| GOAL-002 | Rolling-window occurrence generation | 6 |
| GOAL-003 | Recurrence rule changes preserve history | 6 |
| GOAL-004 | Postponement preserves original schedule | 7 |
| GOAL-005 | Missed occurrences preserve historical accuracy | 7 |
| GOAL-006 | Pausing a commitment preserves history | 5 |
| GOAL-007 | Discontinuing a commitment preserves history | 5 |
| GOAL-008 | Completion confirmation and optional evidence | 7 |
| GOAL-009 | Individual occurrence cancellation | 7 |
| GOAL-010 | Commitment deadlines and grace periods | 6 |
| GOAL-011 | Commitment scheduling modes | 6 |
| GOAL-012 | Commitment completion criteria | 7 |
| GOAL-013 | Partial progress and occurrence completion | 7 |
| GOAL-014 | Commitment progress history | 7 |
| GOAL-015 | Commitment measurement units | 7 |
| GOAL-016 | Commitment priority | 5 |
| GOAL-017 | Commitment categories | 5 |
| GOAL-018 | Commitment tags | 5 |
| GOAL-019 | Commitment notes and descriptions | 5 |
| GOAL-020 | Commitment ownership and references | 5 |
| GOAL-021 | Commitment start and end dates | 5 |
| GOAL-022 | Commitment dependencies | 8 |
| GOAL-023 | Goals and milestones | 4 |
| GOAL-024 | Goal progress calculation | 4 |
| GOAL-025 | Goal lifecycle | 4 |
| GOAL-026 | Goal priority | 4 |
| GOAL-027 | Goal target dates | 4 |
| GOAL-028 | Goal and commitment templates | 4, 5 |
| GOAL-029 | Commitment reminders | 9 |
| GOAL-030 | Analytics | 11 |
| GOAL-031 | Recurrence patterns | 6 |
| GOAL-032 | Timezone and daylight-saving behaviour | 6 |
| GOAL-033 | Skipped dates | 6 |
| GOAL-034 | Occurrence uniqueness and concurrency | 6 |
| GOAL-035 | Deletion and retention | 10 |
| GOAL-036 | Attachments | 9 |
| GOAL-037 | Search | 11 |
| GOAL-038 | Export | 12 |
| GOAL-039 | Import | 12 |
| GOAL-040 | Audit history | 10 |
| GOAL-041 | Goal completion | 4 |
| GOAL-042 | Goal abandonment | 4 |
| GOAL-043 | Dashboard | 11 |
| GOAL-044 | Data consistency | 13 |
| GOAL-045 | Accessibility | 15 |
| GOAL-046 | Security | 15 |
| GOAL-047 | Performance | 15 |
| GOAL-048 | Offline behaviour | 15 |
| GOAL-049 | Restore archived records | 5 |
| GOAL-050 | Recurrence preview | 6 |
| GOAL-051 | Occurrence state machine | 7 |
| GOAL-052 | Milestone state machine | 4 |
| GOAL-053 | Milestone dependencies | 4 |
| GOAL-054 | Goal and milestone progress history | 4 |
| GOAL-055 | Cloning | 12 |
| GOAL-056 | Bulk operations | 12 |
| GOAL-057 | Validation | 13 |
| GOAL-058 | Domain events and cross-module integration | 14 |
| GOAL-059 | Domain acceptance criteria and implementation readiness | 16 |

## Appendix B. Governance

This document consolidates the approved Goals and Commitments decisions. Any change that alters product scope, ownership, lifecycle semantics, historical preservation, security boundaries or cross-module responsibilities must be reviewed and explicitly approved before implementation.

No decision beyond GOAL-059 is introduced by this document. Any newly discovered requirement must be handled as a separately governed design change, not added as an unapproved GOAL decision.
