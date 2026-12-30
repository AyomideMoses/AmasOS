# AmasOS Product Requirements

## 1. Product identity

AmasOS is a Personal Operating System: a private, unified environment
for managing personal information, responsibilities, activities, finances,
learning, work, and long-term development.

It is intended to act as a personal command centre rather than a collection
of disconnected productivity tools.

## 2. Product vision

Provide one coherent environment in which the owner can:

- Understand their current personal and professional position.
- Define goals and translate them into executable commitments.
- Manage routines, discipline, and personal development.
- Track reading, learning, and courses.
- Understand and manage personal finances.
- Organise business, career, and projects.
- Manage time, calendars, and reminders.
- Record personal reflections and journal entries.
- Review progress through meaningful analytics and reports.

## 3. Product ownership and scope

- The initial application is private and single-owner.
- Personal data belongs to the application owner.
- No teams, organisations, invitations, or collaboration workflows
  are included in the initial product.
- The application must not expose personal information publicly.
- The internal architecture should remain modular without introducing
  unnecessary multi-user or enterprise complexity.
- The source repository being public does not make application data public.

## 4. Product principles

1. User ownership and control of personal data.
2. Privacy and security by default.
3. Accurate, trustworthy information.
4. Consistent and accessible user experience.
5. Reliable reminders and workflows.
6. Clear module boundaries and maintainable implementation.
7. Useful functionality without unnecessary complexity.
8. Historical records must not be silently overwritten or discarded.

## 5. Functional scope

### 5.1 Executive Dashboard

Provide a central overview of the owner's personal operating environment.

Expected capabilities:
- Summarise important activities and responsibilities.
- Show relevant goals, commitments, and upcoming events.
- Surface reminders and overdue items.
- Present useful financial and performance summaries.
- Provide navigation into the relevant modules.

### 5.2 Goals, Commitments and Discipline Centre

Support the definition of goals and the execution of recurring or
one-time commitments.

Expected capabilities:
- Create and manage goals.
- Associate goals with actionable commitments and other relevant activities where appropriate.
- Track completion and progress.
- Support recurring commitments and routines.
- Preserve execution history.
- Review consistency and discipline over time.

Integrity requirements:
- Each recurring occurrence must have its own execution record.
- Missed commitments must not be automatically marked complete.
- Postponing a commitment must preserve its execution history.
- Historical completion records must remain auditable.

### 5.3 Reading Centre

Support personal reading management and progress tracking.

Expected capabilities:
- Maintain a personal reading catalogue.
- Track reading progress.
- Support chapter-level progress tracking.
- Record reading status and relevant notes.
- Review reading history and progress.

### 5.4 Learning and Courses Centre

Support structured learning and continuous development.

Expected capabilities:
- Organise courses and learning resources.
- Track learning progress.
- Record lessons, topics, and learning activities.
- Track course completion.
- Review learning history and development.

### 5.5 Financial Command Centre

Provide an accurate view of personal financial activity and position.

Expected capabilities:
- Record income and expenses.
- Organise financial transactions.
- Manage accounts and balances.
- Track assets and liabilities.
- Calculate net worth.
- Review cash flow and financial trends.
- Support financial summaries and reports.

Financial integrity requirements:
- Net Worth = Total Assets - Total Liabilities.
- Cash flow and net worth must remain distinct concepts.
- Projected income must not be treated as received income.
- Unverified asset valuations must not be presented as confirmed wealth.
- Monetary calculations must use decimal-safe database and application types,
  never binary floating-point arithmetic.
- Transaction dates, currencies, categories, and audit history must
  be preserved.
- Currency conversions must retain the original transaction amount
  and currency.

### 5.6 Business and Career Management

Support the organisation and review of personal business and career activities.

Expected capabilities:
- Organise business-related information and activities.
- Track career development and professional objectives.
- Record relevant opportunities and progress.
- Connect activities to personal goals where appropriate.

### 5.7 Project Management and Execution

Support the planning and execution of personal projects.

Expected capabilities:
- Create and organise projects.
- Define milestones and tasks.
- Track project status and progress.
- Associate tasks with goals and commitments where appropriate.
- Review completed and active work.

### 5.8 Calendar and Smart Reminders

Provide a reliable system for managing time-sensitive activities.

Expected capabilities:
- Manage scheduled events and activities.
- Display upcoming commitments and deadlines.
- Create reminders.
- Support in-app and browser push notifications.
- Respect notification preferences and the owner's timezone.

Reminder reliability requirements:
- Reminder scheduling must be handled by the backend.
- Delivery must not depend on a browser being open.
- Jobs must be safe to retry and must avoid duplicate notifications.
- Delivery attempts and failures must be recorded.
- Scheduling must respect timezone and daylight-saving rules where relevant.
- Pending reminders must recover after application restarts.

### 5.9 Journal and Reflection Centre

Provide a private space for personal reflection and journaling.

Expected capabilities:
- Create and manage journal entries.
- Record personal reflections.
- Review historical entries.
- Protect private content from unauthorised access.

### 5.10 Analytics and Performance Reports

Provide meaningful insight into personal progress and activity.

Expected capabilities:
- Review goal and commitment progress.
- Understand discipline and consistency trends.
- Review reading and learning progress.
- Analyse financial activity and position.
- Review project and personal performance.
- Present useful summaries without misleading visualisations.

## 6. Cross-module requirements

- Modules must have clear responsibilities.
- Shared information must have an authoritative source.
- Cross-module relationships must be explicit.
- Users must not have to enter the same authoritative information
  in multiple places unnecessarily.
- Important historical events must remain traceable.
- Dashboard and analytics values must be derived from trustworthy data.
- Deleting or archiving records must follow documented lifecycle rules.

## 7. Non-functional requirements

### Security and privacy
- Authentication and server-side authorization are mandatory.
- Private records must not be exposed through unauthorised requests.
- Sensitive information must not appear in logs or public source control.
- Secrets must be supplied through secure configuration.
- Backups and exports must be treated as sensitive data.

### Usability and accessibility
- Responsive desktop and mobile experience.
- Consistent navigation and interaction patterns.
- Accessible controls, labels, contrast, and keyboard navigation.
- Clear loading, empty, success, and error states.

### Reliability and data integrity
- Validate data at application boundaries.
- Enforce important invariants in the domain and database.
- Support backup and recovery.
- Handle background work and notification failures safely.
- Preserve historical records where required.

### Maintainability
- Modular application structure.
- Explicit API contracts.
- Versioned database migrations.
- Automated tests at appropriate layers.
- Documented development and deployment workflows.

### Offline and progressive web application
- Support installation as a Progressive Web App.
- Provide appropriate offline reading capabilities.
- Handle pending offline writes explicitly.
- Define conflict-resolution behaviour before enabling offline writes.
- Do not silently discard unsynchronised user data.

## 8. Regional defaults

- Default timezone: Africa/Lagos.
- Primary currency: NGN.
- Dates, times, and monetary values must be handled explicitly.
- The design must not assume that every future record uses the default
  timezone or currency.

## 9. Delivery approach

Features will be delivered incrementally according to the approved
AmasOS development roadmap.

Each feature must have:
- A clear requirement.
- Defined expected behaviour.
- Validation and authorization rules.
- Relevant failure and edge cases.
- Appropriate automated tests.
- Updated documentation.

A requirement appearing in this document does not mean the feature
has been implemented.

## 10. Requirements still requiring detailed specification

The following must be completed before the corresponding implementation:

- Detailed module-level feature catalogues.
- User workflows and acceptance criteria.
- Priorities and release sequencing.
- Detailed entity relationships and lifecycle rules.
- API endpoint specifications.
- Notification delivery and retry policies.
- Offline synchronization and conflict resolution.
- Retention, export, and deletion policies.
- Analytics definitions and calculation rules.

## 11. Scope control

Major changes to product scope must be reviewed and documented before
implementation.

No feature should be considered implemented merely because it appears
in this document.
