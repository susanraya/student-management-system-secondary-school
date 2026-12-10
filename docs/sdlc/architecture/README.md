# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:summary

Approved (v1) lightweight architecture for a single UK secondary school's student management system, built on React 19 + FastAPI 0.115 + PostgreSQL 16, hosted entirely in AWS eu-west-2 (London).

- MVP scope: admin/office sign-in with server-side opaque-token sessions, student records/enrolment, manual timetable building with clash warnings, per-session attendance, grade entry against an admin-configured grading scheme, mobile-responsive dashboard.
- Region choice (AWS London, eu-west-2) is explicitly to keep children's personal data in the UK for UK GDPR / Data Protection Act 2018.
- S3 (file storage), SMTP (email) and Redis (queue) are provisioned and restated for deferred bulk-import, report-card and absence-alert work, but no in-scope story exercises them yet.

**Related:** US-001, US-002, US-003, US-004, US-005, US-006, US-007, US-008, US-009, US-010, US-011, US-012, US-013, US-014, US-015, US-016, US-017

### ARCH-COMP-WEB · approved · source: architecture:component:web

Admin Web SPA built with React 19: the responsive client for admin/office staff covering sign-in, dashboard, student/enrolment, timetable, attendance and grade/grading-scheme screens.

- Stores the session token client-side and sends it as `Authorization: Bearer` on every API call.
- Delivered as a Vite static build, served via S3 static website hosting / dev host; talks to the API over HTTPS.

### ARCH-COMP-API · approved · source: architecture:component:api

FastAPI 0.115 backend that is the single enforcement point for authentication, role-based access to pupil data, and all core business rules.

- Owns: student/enrolment/timetable/attendance/grade CRUD, timetable clash detection, grading-scheme validation, session lifecycle (create/expire/revoke).
- Runs on Uvicorn, Python 3.12 container.

### ARCH-COMP-WORKER · approved · source: architecture:component:worker

Background Worker (FastAPI 0.115 worker process) consumes the Redis queue for slow batch jobs.

- Intended jobs: term report-card generation, bulk CSV/Excel import/export, bulk absence emails.
- Provisioned for deferred features; no in-scope MVP story enqueues work yet.

### ARCH-COMP-DB · approved · source: architecture:component:db

PostgreSQL 16 is the system of record for staff, sessions, students, enrolment, timetable building blocks/lessons, attendance, grading scheme and grades.

- Foreign keys enforce that a grade stays tied to its student and subject, and keep the parent/child record boundary intact.
- Hosted in AWS London (eu-west-2) for UK data residency (UK GDPR).

### ARCH-COMP-REDIS · approved · source: architecture:component:redis

Redis 7 queue backs the background worker's batch jobs so the web app stays responsive.

- Provisioned now; not yet used by any in-scope MVP story (deferred report-card/bulk-import/absence-alert work).

### ARCH-COMP-S3 · approved · source: architecture:component:s3

Amazon S3 (eu-west-2) provides durable storage for generated PDF report cards and uploaded/exported CSV and Excel files, kept out of the database.

- Also hosts the static Admin Web SPA build.
- Provisioned now; not yet used by any in-scope MVP story.

### ARCH-COMP-SMTP · approved · source: architecture:component:smtp

External SMTP (SaaS) service provides outbound email transport for absence alerts and report-card-ready notices, via the school's own or a UK mail provider.

- Provisioned now; not yet used by any in-scope MVP story (deferred absence-alert and report-card notification features).

### ARCH-CP-LOGIN · approved · source: architecture:critical-path:staff-sign-in

Staff sign-in creates a server-side session with an opaque token after verifying credentials.

- Admin/office staff submit email and password; API looks up an active account and verifies the bcrypt hash with a constant-time comparison.
- On success, creates a server-side session and returns an opaque token in the response body.
- Failures return one generic error that never reveals whether the email exists (NFR-003).
- Passwords are only ever stored hashed (NFR-001).

**Related:** AC-001, AC-002, NFR-001, NFR-003

### ARCH-CP-PROTECTED-REQUEST · approved · source: architecture:critical-path:protected-request

Every protected call is authorised by resolving the Bearer token to an active, non-expired session and enforcing role-based access.

- Token must resolve to an active, non-expired session; account must still be active (deactivation revokes sessions).
- Only admin/office-staff roles reach student records (NFR-004).
- Idle-expired sessions are rejected and require re-sign-in (NFR-002).

**Related:** AC-007, NFR-002, NFR-004

### ARCH-CP-TIMETABLE-CLASH · approved · source: architecture:critical-path:timetable-clash

Building a timetable lesson checks for teacher/room double-booking in the same period and warns before confirming.

- Staff place a lesson (class, subject, teacher, room, period); API checks whether that teacher or room is already assigned in the same period.
- Returns a clash warning before confirming, so manual timetabling avoids double-booking (confirm=true overrides).

**Related:** AC-019, AC-021

### ARCH-CP-GRADE-ENTRY · approved · source: architecture:critical-path:grade-entry

Grade entry is validated against the admin-configured grading scheme's allowed values before being saved.

- Staff submit a grade for a student, subject and term; API validates the value against the active grading scheme's allowed values.
- Rejects anything not allowed, returning the valid set.
- A repeated entry updates the existing grade rather than creating a duplicate.

**Related:** AC-025, AC-026, AC-027, AC-029, AC-030

### ARCH-DATA-001 · approved · source: architecture:entities

Core data model covers staff/session auth, student/enrolment records, timetable building blocks, attendance, and grading.

- Auth: staff_users (name, email, role, password_hash, is_active, password_setup_token), sessions (token_hash, expires_at, revoked_at).
- Pupils: students (demographics, year_group, contact details), classes, enrollments.
- Timetable: subjects, teachers, rooms, periods, timetable_lessons (class_id, period_id, subject_id, teacher_id, room_id).
- Attendance: attendance_sessions (per lesson/date), attendance_records (per student, status).
- Grading: terms, grading_schemes (allowed_values, is_active), grades (student_id, subject_id, term_id, value).

### ARCH-API-AUTH · approved · source: architecture:endpoints:auth

Auth and staff-account endpoints: login, logout, current-user check, first-login password setup, and staff account admin.

- POST /auth/login - sign in, returns opaque session token; generic failure error (AC-001, AC-002, NFR-003).
- POST /auth/logout - revoke current session (AC-006, NFR-002).
- GET /auth/me - current staff user; 401 if expired/revoked (AC-007).
- POST /auth/set-password - first-login, one-time setup token (AC-004).
- POST /staff - admin creates staff account, issues set-password flow (AC-004).
- PATCH /staff/{id} - admin edits/deactivates staff account; deactivation revokes active sessions (AC-005, NFR-002).

**Related:** AC-001, AC-002, AC-004, AC-005, AC-006, AC-007, NFR-002, NFR-003

### ARCH-API-STUDENTS · approved · source: architecture:endpoints:students

Student record and enrolment endpoints, including UK GDPR erasure and role-restricted listing/search.

- GET /students - list/search by name or year group; admin/office only (AC-013, AC-016, NFR-004).
- POST /students - create record, required fields validated (AC-008, AC-010).
- GET /students/{id} - open a student record (AC-009).
- PATCH /students/{id} - correct/update details (AC-009, AC-014).
- DELETE /students/{id} - erase record and cascade personal data for UK GDPR erasure, admin only (AC-015, NFR-005).
- POST /students/{id}/enrollments - enrol into a class roster (AC-011).
- DELETE /enrollments/{id} - remove from a class roster (AC-012).
- GET /classes/{id}/roster - list students enrolled in a class (AC-011, AC-012).

**Related:** AC-008, AC-009, AC-010, AC-011, AC-012, AC-013, AC-014, AC-015, AC-016, NFR-004, NFR-005

### ARCH-API-TIMETABLE · approved · source: architecture:endpoints:timetable

Timetable building-block and lesson-assignment endpoints, including clash-warning logic.

- POST /subjects (and /rooms, /teachers, /periods, same shape) - create timetable building blocks (AC-017).
- PATCH /subjects/{id} (and equivalents) - edit/remove a block, reflected on next timetable build (AC-018).
- POST /timetable/lessons - assign subject/teacher/room to a class period; clash warning unless confirm=true (AC-019, AC-021).
- PATCH /timetable/lessons/{id} - change a lesson assignment (AC-020).
- DELETE /timetable/lessons/{id} - remove a lesson (AC-020).
- GET /classes/{id}/timetable - view a class's weekly timetable (AC-019).

**Related:** AC-017, AC-018, AC-019, AC-020, AC-021

### ARCH-API-ATTENDANCE-GRADES · approved · source: architecture:endpoints:attendance-grades

Attendance recording/summary and grade entry/retrieval endpoints, with grading-scheme validation.

- POST /attendance/sessions - open/create an attendance session for a lesson+date, record each student's status (AC-022, AC-023).
- GET /students/{id}/attendance-summary - present/absent/late counts (AC-024).
- GET /grading-scheme - return active grading scheme's allowed values (AC-029).
- PUT /grading-scheme - admin defines/edits valid grade values (AC-029, AC-030).
- POST /grades - record/update a grade, validated against scheme; 422 with valid values if not allowed (AC-025, AC-026, AC-027).
- GET /students/{id}/grades - view a student's grades per subject for a term (AC-028).

**Related:** AC-022, AC-023, AC-024, AC-025, AC-026, AC-027, AC-028, AC-029, AC-030

### ARCH-DEPLOY-TOPOLOGY · approved · source: architecture:deployment-nodes

Deployment topology: static SPA plus containerised API/worker on Python 3.12, managed RDS Postgres, containerised Redis, managed S3, and external SMTP -- all in or integrated with AWS eu-west-2 (London).

- Admin Web SPA: React 19 static build on S3 static website hosting / dev host; reads VITE_API_BASE_URL.
- API Service: FastAPI 0.115 on Uvicorn, Python 3.12 container.
- Background Worker: FastAPI 0.115 worker process, Python 3.12 container.
- PostgreSQL: Amazon RDS for PostgreSQL 16, managed, eu-west-2 (London).
- Redis Queue: redis:7-alpine container.
- S3 Bucket: Amazon S3 (eu-west-2), managed object storage.
- SMTP Service: external SaaS (school/UK mail provider).

### ARCH-TECH-FRONTEND · approved · source: architecture:tech-decision:frontend

React 19 chosen for the frontend over Vue/Angular to deliver role-based, mobile-responsive admin/office screens from one codebase.

- Served statically as a Vite SPA, talks to the API over HTTPS with a Bearer token (NFR-007).

**Related:** NFR-007

### ARCH-TECH-BACKEND · approved · source: architecture:tech-decision:backend

FastAPI 0.115 chosen over Django REST Framework/Flask to clearly express core rules with Pydantic validation and async I/O at single-school scale.

- Core rules: role-based access to each child's record, grading-scheme validation, timetable clash detection, session lifecycle.

### ARCH-TECH-DATABASE · approved · source: architecture:tech-decision:database

PostgreSQL 16 chosen over MySQL/SQL Server to enforce tight relational integrity at ~2,000-pupil scale and keep it auditable.

- Enforces grade-to-student/subject and student-to-roster relationships.
- JSONB holds the grading scheme's allowed values without a second data store.

### ARCH-TECH-CLOUD · approved · source: architecture:tech-decision:cloud

AWS (eu-west-2 London) chosen over Azure/GCP to keep all children's personal data in the UK for UK GDPR / Data Protection Act 2018, using managed RDS, S3 and backups a single school can run without its own servers.

- Regulatory driver: UK GDPR / Data Protection Act 2018 data-residency requirement for children's personal data, satisfied by hosting in AWS London (eu-west-2).
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web | Admin Web SPA | React 19 | Responsive React single-page app for admin/office staff: sign-in, dashboard navigation, student/enrolment, timetable, attendance, grade and grading-scheme screens. Stores the session token and sends it as Authorization: Bearer on every API call. | api |
| api | FastAPI Backend | FastAPI 0.115 | REST API enforcing authentication, role-based access to pupil data, student/enrolment/timetable/attendance/grade CRUD, timetable clash detection, grading-scheme validation, and session lifecycle (create/expire/revoke). | db, redis, s3 |
| worker | Background Worker | FastAPI 0.115 | Consumes the Redis queue for slow batch jobs (term report-card generation, bulk CSV/Excel import/export, bulk absence emails). Provisioned for deferred features; no in-scope MVP story enqueues work yet. | db, redis, s3, smtp |
| db | PostgreSQL Database | PostgreSQL 16 | System of record for staff, sessions, students, enrolment, subjects/rooms/teachers/periods, timetable lessons, attendance, grading scheme and grades. Foreign keys keep a grade tied to its student and subject and a parent/child boundary intact. Hosted in AWS London for UK data residency (UK GDPR). | — |
| redis | Redis Queue | Redis 7 | Message/queue broker backing background batch jobs so the web app stays responsive. | — |
| s3 | S3 Object Storage | Amazon S3 | Durable storage for generated PDF report cards and uploaded/exported CSV and Excel files, kept out of the database. AWS London region. | — |
| smtp | SMTP Email Service | SMTP (SaaS) | Outbound email transport for absence alerts and report-card-ready notices via the school's own or a UK mail provider. | — |

```mermaid
graph TD
  c_web["Admin Web SPA"]
  c_api["FastAPI Backend"]
  c_worker["Background Worker"]
  c_db["PostgreSQL Database"]
  c_redis["Redis Queue"]
  c_s3["S3 Object Storage"]
  c_smtp["SMTP Email Service"]
  c_web --> c_api
  c_api --> c_db
  c_api --> c_redis
  c_api --> c_s3
  c_worker --> c_db
  c_worker --> c_redis
  c_worker --> c_s3
  c_worker --> c_smtp
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Staff sign-in with opaque session token

Admin/office staff submit email and password. The API looks up an active account, verifies the bcrypt hash with a constant-time comparison, and on success creates a server-side session with an opaque token returned in the response body. Failures return one generic error that never reveals whether the email exists (NFR-003). Passwords are only ever stored hashed (NFR-001).

- **Components:** web, api, db
- **Modules:** auth.router, auth.service, security.passwords, sessions.repository
- **Key functions:** login(email, password), verify_password(raw, hash), create_session(user_id, lifetime), generic_auth_error()

```mermaid
sequenceDiagram
  participant U as Staff
  participant W as Web SPA
  participant A as FastAPI
  participant D as PostgreSQL
  U->>W: Enter email and password
  W->>A: POST /auth/login
  A->>D: Find active user by email
  D-->>A: User row or none
  A->>A: Verify bcrypt hash - constant time
  A->>D: Insert session with opaque token
  A-->>W: 200 token and role
  W->>W: Store token for Bearer header
  Note over A,W: On failure return one generic 401 that hides whether email exists
```

### Protected request with role check and session expiry

Every protected call carries Authorization: Bearer <token>. The API resolves the token to an active, non-expired session, confirms the account is still active (deactivation revokes sessions), and enforces that only admin/office-staff roles reach student records (NFR-004). Idle-expired sessions are rejected and require re-sign-in (NFR-002).

- **Components:** web, api, db
- **Modules:** auth.dependencies, sessions.service, students.router
- **Key functions:** get_current_session(token), require_role(roles), is_expired(session), revoke_sessions(user_id)

```mermaid
sequenceDiagram
  participant W as Web SPA
  participant A as FastAPI
  participant D as PostgreSQL
  W->>A: GET /students with Bearer token
  A->>D: Load session by token
  D-->>A: Session and user
  A->>A: Check not expired and user active
  A->>A: require_role admin or office
  A->>D: Query students
  D-->>A: Student list
  A-->>W: 200 students
  Note over A,W: Expired, revoked or wrong role returns 401 or 403
```

### Build timetable lesson with clash warning

When staff place a lesson (class, subject, teacher, room, period) the API checks whether that teacher or room is already assigned in the same period and returns a clash warning before confirming, so manual timetabling avoids double-booking.

- **Components:** web, api, db
- **Modules:** timetable.router, timetable.service, timetable.repository
- **Key functions:** detect_clash(period_id, teacher_id, room_id), assign_lesson(class_id, period_id, subject_id, teacher_id, room_id)

```mermaid
sequenceDiagram
  participant W as Web SPA
  participant A as FastAPI
  participant D as PostgreSQL
  W->>A: POST /timetable/lessons
  A->>D: Find lessons for teacher or room in period
  D-->>A: Existing bookings
  A->>A: detect_clash
  A-->>W: 409 clash warning if booked
  W->>A: POST with confirm flag
  A->>D: Insert lesson
  A-->>W: 201 lesson placed
```

### Enter grade validated against grading scheme

Staff submit a grade for a student, subject and term. The API validates the value against the admin-configured grading scheme's allowed values and rejects anything not allowed, returning the valid set. A repeated entry updates the existing grade.

- **Components:** web, api, db
- **Modules:** grades.router, grades.service, grading_scheme.service
- **Key functions:** get_allowed_values(), validate_grade(value), upsert_grade(student_id, subject_id, term_id, value)

```mermaid
sequenceDiagram
  participant W as Web SPA
  participant A as FastAPI
  participant D as PostgreSQL
  W->>A: POST /grades
  A->>D: Load active grading scheme values
  D-->>A: Allowed values
  A->>A: validate_grade
  A-->>W: 422 with valid values if rejected
  A->>D: Upsert grade for student subject term
  A-->>W: 200 grade saved
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Admin Web SPA | React 19 static site (S3 static website / dev host) | Static assets served to the browser; reads VITE_API_BASE_URL | CDN/static, single school | dev |
| API Service | FastAPI 0.115 on Uvicorn | Python 3.12 container | 1-2 instances, single school (~2,000 pupils) | dev |
| Background Worker | FastAPI 0.115 worker process | Python 3.12 container | 1 instance; idle until deferred batch jobs ship | dev |
| PostgreSQL | Amazon RDS for PostgreSQL 16 | Managed PostgreSQL in eu-west-2 (London) | Single instance with automated backups | dev |
| Redis Queue | redis:7-alpine | Container | Single node | dev |
| S3 Bucket | Amazon S3 (eu-west-2) | Managed object storage | Durable, UK region | dev |
| SMTP Service | External SMTP (school/UK mail provider) | SaaS | Provider-managed | dev |

| Source | Target | Protocol |
|---|---|---|
| Admin Web SPA | API Service | HTTPS |
| API Service | PostgreSQL | TLS/5432 |
| API Service | Redis Queue | TCP/6379 |
| API Service | S3 Bucket | HTTPS |
| Background Worker | PostgreSQL | TLS/5432 |
| Background Worker | Redis Queue | TCP/6379 |
| Background Worker | S3 Bucket | HTTPS |
| Background Worker | SMTP Service | SMTP/TLS |

```mermaid
graph LR
  n_Admin_Web_SPA["Admin Web SPA<br/>React 19 static site (S3 static website / dev host)"]
  n_API_Service["API Service<br/>FastAPI 0.115 on Uvicorn"]
  n_Background_Worker["Background Worker<br/>FastAPI 0.115 worker process"]
  n_PostgreSQL["PostgreSQL<br/>Amazon RDS for PostgreSQL 16"]
  n_Redis_Queue["Redis Queue<br/>redis:7-alpine"]
  n_S3_Bucket["S3 Bucket<br/>Amazon S3 (eu-west-2)"]
  n_SMTP_Service["SMTP Service<br/>External SMTP (school/UK mail provider)"]
  n_Admin_Web_SPA -->|"HTTPS"| n_API_Service
  n_API_Service -->|"TLS/5432"| n_PostgreSQL
  n_API_Service -->|"TCP/6379"| n_Redis_Queue
  n_API_Service -->|"HTTPS"| n_S3_Bucket
  n_Background_Worker -->|"TLS/5432"| n_PostgreSQL
  n_Background_Worker -->|"TCP/6379"| n_Redis_Queue
  n_Background_Worker -->|"HTTPS"| n_S3_Bucket
  n_Background_Worker -->|"SMTP/TLS"| n_SMTP_Service
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React 19 | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI 0.115 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
