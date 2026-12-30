# AmasOS Domain Model

## 1. Status and purpose

Status: Initial conceptual domain model proposed for architectural review.

This document identifies the conceptual entities, ownership boundaries,
responsibilities and relationships within AmasOS.

It is the foundation for subsequent domain design and database modelling.

The entities described here are candidates, not approved database tables.
Their attributes, cardinality, constraints and persistence strategies
require further specification.

No production database schema, SQLAlchemy models or migrations are
approved by this document.

## 2. Domain modelling principles

AmasOS follows these principles:

- The application is private and designed for one owner.
- Every user-owned entity has an explicit owner association.
- Every entity has one authoritative owning module.
- Modules own their domain rules and authoritative records.
- Cross-module relationships must not create duplicate authoritative data.
- Shared capabilities must not become uncontrolled sources of domain data.
- Historical records must preserve meaningful history.
- Financial records must preserve monetary accuracy and original currency.
- Dashboard and Analytics consume authoritative module data.
- Backend authorization and database ownership protections apply to
  persisted user-owned information.

## 3. Domain boundaries

AmasOS contains ten domain modules and a set of shared capabilities.

### 3.1 Shared application capabilities

These capabilities support the domain modules without replacing
their ownership of business records.

#### Owner and identity

Candidate concepts:

- Owner Account: represents the single application owner.
- Authentication Identity: represents the credentials and identity
  used to authenticate the owner.
- User Preferences: stores application-wide preferences.
- Security Session: represents an authenticated session where required.

Responsibilities:

- Establish the authenticated owner.
- Provide the ownership context used by domain operations.
- Store application-wide preferences.
- Support secure authentication and session management.

The single-owner product scope does not justify introducing
organizations, teams, invitations or collaboration entities.

#### Notifications and background processing

Candidate concepts:

- Notification: a record of a notification intended for the owner.
- Notification Delivery Attempt: records an individual delivery attempt.
- Background Job: represents durable asynchronous work.

Responsibilities:

- Coordinate notification delivery.
- Preserve delivery outcomes and failures.
- Support safe retries and duplicate prevention.
- Recover pending work after worker restarts.

Reminder domain ownership remains with Calendar and Reminders.
Shared notification infrastructure handles delivery.

#### Attachments and files

Candidate concepts:

- Attachment: metadata describing a stored file.
- File Reference: a relationship between an attachment and its
  owning domain record.

Responsibilities:

- Manage file metadata and storage references.
- Enforce ownership and access controls.
- Apply retention and deletion policies.
- Avoid storing private file contents in source control.

File Management owns stored file content, file records and their storage lifecycle.
The owning domain module remains responsible for the meaning
and lifecycle of its attachment associations.

#### Audit and history

Candidate concepts:

- Audit Event: records a significant security or domain operation.
- History Record: preserves historical changes where the domain
  requires explicit history.

Responsibilities:

- Record relevant security and administrative events.
- Support investigation and accountability.
- Preserve domain history according to entity-specific policies.

Audit records and domain history are distinct concepts.
An audit event must not automatically replace a domain history model.

## 4. Domain module catalogue

### 4.1 Executive Dashboard

Purpose:

Provide a consolidated view of important personal information,
activities and progress.

Candidate concepts:

- Dashboard Configuration
- Dashboard Widget Configuration
- Dashboard Layout Preference

Responsibilities:

- Present information from authoritative domain modules.
- Allow personal dashboard customisation.
- Display trustworthy summaries and indicators.

Ownership boundary:

The Dashboard owns presentation configuration only.
It does not own duplicate goals, tasks, financial records,
calendar events or other module data.

### 4.2 Goals, Commitments and Discipline Centre

Purpose:

Manage personal goals, commitments, milestones and progress.

Candidate concepts:

- Goal
- Commitment
- Milestone
- Progress Record
- Commitment Occurrence
- Discipline Record

Responsibilities:

- Define goals and measurable outcomes.
- Record commitments and expected occurrences.
- Track progress and completion history.
- Preserve missed, postponed and completed occurrences.
- Support meaningful historical progress analysis.

Ownership boundary:

Goals and Commitments own goal and commitment records.
Projects may reference goals but do not own or duplicate them.

### 4.3 Reading Centre

Purpose:

Manage books, reading activity, progress and notes.

Candidate concepts:

- Reading Item
- Reading Session
- Reading Progress
- Reading Note
- Reading Collection

Responsibilities:

- Maintain a personal reading catalogue.
- Track reading progress and sessions.
- Record notes and reflections associated with reading.
- Organise reading items into collections.

Ownership boundary:

Reading owns reading records and reading-specific notes.
Journal entries remain owned by Journal even when they reference
a reading item.

### 4.4 Learning and Courses Centre

Purpose:

Manage structured learning activities and educational progress.

Candidate concepts:

- Course
- Learning Resource
- Course Section
- Lesson
- Learning Session
- Learning Progress
- Learning Note

Responsibilities:

- Organise courses and learning resources.
- Track lessons and learning sessions.
- Record progress and completion.
- Maintain learning-specific notes.

Ownership boundary:

Learning owns course structures and learning progress.
Goals may reference learning activities without duplicating them.

### 4.5 Financial Command Centre

Purpose:

Manage personal financial information and support accurate
financial analysis.

Candidate concepts:

- Financial Account
- Financial Transaction
- Transaction Category
- Budget
- Budget Period
- Asset
- Liability
- Financial Valuation
- Exchange Rate
- Financial Recurring Rule

Responsibilities:

- Record income and expenditure.
- Track accounts and balances.
- Manage budgets and categories.
- Track assets and liabilities.
- Support net-worth calculations.
- Preserve original monetary amounts and currencies.
- Distinguish actual transactions from projections.

Ownership boundary:

Finance owns all authoritative financial records.
A business-related financial transaction remains a Finance record
and may reference a Business entity.

Financial rules:

- Use PostgreSQL NUMERIC and Python Decimal for monetary values.
- Never use floating-point values for monetary calculations.
- Currency must be explicit.
- Historical transactions must not be silently overwritten.
- Corrections and reversals must preserve appropriate history.
- Projected income must not be treated as received income.
- Unverified valuations must not be presented as confirmed wealth.

A Financial Recurring Rule defines recurring financial activity and
may produce projected financial records. It does not own calendar
events or reminder schedules. Calendar owns event recurrence and
reminder timing. Cross-module references must preserve these boundaries.

### 4.6 Business and Career Management

Purpose:

Manage personal business activities and career development.

Candidate concepts:

- Business
- Business Activity
- Business Contact
- Career Record
- Career Opportunity
- Professional Milestone

Responsibilities:

- Maintain personal business information.
- Track business activities and opportunities.
- Manage career development records.
- Track professional milestones.

Ownership boundary:

Business and Career own business and career domain records.
Goals remain owned by Goals and Commitments and may be referenced.
Financial transactions remain owned by Finance.
Project execution records remain owned by Projects.

### 4.7 Project Management and Execution

Purpose:

Manage projects, execution activities and deliverables.

Candidate concepts:

- Project
- Task
- Subtask
- Project Milestone
- Project Note
- Project Status History
- Project Dependency

Responsibilities:

- Organise projects and deliverables.
- Break work into tasks and subtasks.
- Track progress and status changes.
- Represent task dependencies.
- Preserve relevant execution history.

Ownership boundary:

Projects own project and task records.
Goals may reference projects and their progress.
Calendar events may reference project activities.
Neither module creates duplicate project or task records.

### 4.8 Calendar and Smart Reminders

Purpose:

Manage time-based activities, events and reminders.

Candidate concepts:

- Calendar Event
- Event Occurrence
- Reminder
- Reminder Schedule
- Recurrence Rule
- Calendar Preference

Responsibilities:

- Manage scheduled events.
- Support recurring events.
- Schedule reminders.
- Preserve intended local scheduling time and timezone.
- Coordinate with background notification delivery.
- Recover pending reminder work after interruptions.

Ownership boundary:

Calendar and Reminders own event, recurrence and reminder records.
Shared notification infrastructure manages delivery attempts
and notification transport.

Time-related rules:

- Store actual timestamps as PostgreSQL TIMESTAMPTZ.
- Process actual instants in UTC.
- Use IANA timezone identifiers for local scheduling semantics.
- Africa/Lagos is the initial default timezone.
- Recurring schedules must preserve their intended local time
  and timezone.

### 4.9 Journal and Reflection Centre

Purpose:

Provide private personal journaling and structured reflection.

Candidate concepts:

- Journal Entry
- Reflection
- Journal Collection
- Journal Tag
- Reflection Prompt

Responsibilities:

- Store private journal entries.
- Support personal reflection.
- Organise entries.
- Associate reflections with relevant personal activities
  where appropriate.

Ownership boundary:

Journal owns journal entries and reflections.
Journal content remains private and must not be duplicated
into other modules.

Privacy requirements:

- Journal content must not appear in ordinary application logs.
- Access must be restricted to the authenticated owner.
- Retention and permanent deletion require explicit policies.
- Exports must be treated as sensitive personal data.

### 4.10 Analytics and Performance Reports

Purpose:

Provide trustworthy insights into personal progress,
performance and historical trends.

Candidate concepts:

- Report Definition
- Saved Report
- Report Preference
- Analytics Snapshot

Responsibilities:

- Present derived information from authoritative modules.
- Support historical comparisons and trends.
- Provide meaningful performance reports.
- Preserve the definitions used for important metrics where required.

Ownership boundary:

Analytics owns report configuration and derived analytical
artifacts where persistence is justified.

It does not become the authoritative owner of financial,
goal, project, reading or calendar records.

Metric definitions and calculation rules require separate approval.

## 5. Cross-module relationships

The following relationships are proposed for detailed design.

| Source module | Target module | Relationship |
|---|---|---|
| Goals | Projects | Goals and Projects may maintain explicit references to one another where appropriate. Projects remains authoritative for project progress. Goals may consume explicitly configured project progress as an input to goal progress calculations, but Projects must not directly modify goal progress. |
| Goals | Learning | Goals may reference learning activities. |
| Goals | Reading | Goals may reference reading activities. |
| Goals | Calendar | Commitments may be associated with scheduled events. |
| Projects | Calendar | Projects and tasks may reference calendar events. |
| Finance | Business | Financial transactions may reference a business. |
| Journal | Reading | Journal entries may optionally reference reading items. |
| Journal | Learning | Journal entries may optionally reference learning activities. |
| Analytics | All applicable modules | Analytics reads authoritative domain information. |
| Dashboard | All applicable modules | Dashboard presents consolidated module information. |

These are conceptual relationships.
Their exact cardinality, optionality and deletion behaviour
must be defined during detailed entity design.

## 6. Ownership and relationship rules

- Every user-owned record must have an explicit owner association.
- Every domain entity must have one authoritative owning module.
- Cross-module references must preserve owner boundaries.
- Relationships between user-owned entities must not permit
  references across different owners.
- A module must not directly modify another module's authoritative
  records outside an approved domain interface.
- Cross-module operations requiring atomicity must have explicit
  transaction boundaries.
- Deletion of a referenced record must follow an approved lifecycle
  policy rather than an assumed cascading deletion.
- Shared infrastructure must not bypass domain ownership rules.

## 7. Historical integrity

AmasOS must preserve meaningful historical information.

The detailed domain design must distinguish:

- Current state.
- Historical state changes.
- Progress and activity records.
- Corrections and reversals.
- Soft deletion.
- Archival.
- Permanent deletion.

Examples:

- A missed commitment must not disappear.
- Postponing a commitment must not erase its previous occurrence.
- A financial correction must preserve the original transaction
  and its correction history where required.
- A task status change may require a historical record.
- A reminder delivery failure must remain observable.
- Journal deletion must follow an explicit privacy and retention policy.

Not every entity requires a separate history table.
History requirements must be determined according to domain meaning.

## 8. Data that must not be duplicated

The following boundaries are mandatory:

- Goals owns goals, not projects.
- Projects owns projects and tasks, not goals.
- Finance owns transactions, accounts, assets and liabilities.
- Business and Career owns business information, not financial transactions.
- Calendar owns events and reminder schedules, not notification delivery attempts.
- Reading owns reading progress, not journal entries.
- Learning owns learning progress, not journal entries.
- Journal owns private reflections and entries.
- Dashboard owns presentation preferences, not domain records.
- Analytics owns report definitions, not authoritative source records.

Modules may expose approved references and derived views
without transferring ownership.

## 9. Domain design work still required

Before database schema implementation, define:

- Exact entity catalogue and approved entity names.
- Attributes and value objects for each entity.
- Entity identity and ownership rules.
- Relationship cardinality and optionality.
- Aggregate boundaries and transaction requirements.
- Unique constraints and invariants.
- Historical and audit requirements.
- Deletion, archival and retention policies.
- Financial precision, scale and rounding rules.
- Recurrence and timezone behaviour.
- Background-job and notification persistence.
- Attachment relationships and storage lifecycle.
- Analytics metric definitions.
- Database indexing and query requirements.

## 10. Implementation constraints

This document does not authorize:

- Production database table creation.
- SQLAlchemy model implementation.
- Alembic migration creation.
- Premature implementation of every candidate entity.
- Introduction of multi-user, team or organization functionality.
- Duplication of authoritative domain data.
- Unreviewed changes to approved product scope.

Implementation must follow the approved product requirements,
system architecture, database architecture and subsequent
domain design decisions.

## 11. Architectural governance

Changes to domain ownership, module boundaries or authoritative
entity responsibilities must be reviewed before implementation.

Approved changes must be reflected in the relevant architecture
documentation and, where appropriate, an architecture decision record.

The domain model must remain consistent with the private,
single-owner product scope of AmasOS.
