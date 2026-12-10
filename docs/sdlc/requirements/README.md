# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-STACK · approved · source: requirements:technology-stack

Product owner approved a fixed technology stack: FastAPI backend, AWS cloud, PostgreSQL database, React frontend. No substitutions permitted.

- Backend: FastAPI 0.115 -- chosen for clear expression of access/grading/report-card rules and strong libraries for CSV/Excel and PDF generation.
- Cloud: AWS -- children's data is UK GDPR-governed; AWS eu-west-2 (London) keeps data in the UK and provides managed DB/storage/backups without school-run infrastructure.
- Database: PostgreSQL 16 -- relational integrity for ~2,000 pupils' records, enrolment, timetables, attendance and grades; enforces links (parent-to-own-child, grade-to-student/subject) supporting GDPR data separation.
- Frontend: React 19 -- supports distinct role-based views (office staff, teachers, parents, students) and a responsive layout from one codebase, avoiding a separate mobile app.

### REQ-SERVICES · approved · source: requirements:services

Product owner approved three runtime services: SMTP email, Amazon S3 file storage, and a Redis-backed queue, plus the API keys/env vars they require.

- Email: SMTP server (SaaS; env SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASSWORD) -- sends absence alerts and report-card notices; keeps delivery and data in UK control.
- File storage: Amazon S3 (SaaS; env AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_REGION, S3_BUCKET) -- durable storage for generated PDFs and CSV/Excel import/export files, in the AWS London region.
- Queue: Redis (container redis:7-alpine) -- background processing for report-card generation, bulk parent emails, and large CSV/Excel imports so the web app stays responsive.
- Required API keys/env vars: AWS_ACCESS_KEY_ID, AWS_REGION, AWS_SECRET_ACCESS_KEY, REDIS_URL, S3_BUCKET, SMTP_HOST, SMTP_PASSWORD, SMTP_PORT, SMTP_USER.

### REQ-SCOPE · approved · source: requirements:scope

Delivery scope is a lightweight MVP covering student records, manual timetabling, attendance, grades, and an admin dashboard with staff login; native mobile apps are explicitly excluded.

In scope: student records & enrolment management; manual class timetable building (classes, subjects, teachers, rooms, periods); per-session attendance recording (present/absent/late); grade entry against subjects; admin-configurable grading scheme; admin dashboard for timetable, attendance and grades; admin/office staff login.
Out of scope: native mobile apps (iOS/Android) for parents/students.

### REQ-SIGNIN-ACCOUNTS · approved · source: requirements:sign-in-accounts

Admin and office staff authenticate with email/password; administrators manage staff accounts; sessions are time-limited and end on sign-out.

- Staff sign-in: sign in with email and password to reach the admin dashboard; a non-matching or inactive-account attempt is refused.
- Manage staff accounts: an administrator creates, edits and deactivates admin/office staff accounts (name, email, role); new users set their own password via first-login flow; deactivation blocks sign-in.
- Sign out and session end: signing out ends the session, requiring re-authentication for protected pages; sessions also expire after a configured idle period.

**Related:** NFR-001, NFR-002, NFR-003

### REQ-STUDENT-RECORDS · approved · source: requirements:student-records

Staff create, edit, search, enrol, correct and erase student personal and enrolment records, restricted to authorised roles.

- Create and edit student records: capture personal/contact details (name, DOB, year group); required fields must be filled to save; changes persist.
- Enrol students into classes: enrol into year group/classes so they appear on correct rosters; removal from a class stops roster appearance.
- Search and open records: search by name or year group and open matching records.
- Correct and erase personal data: an administrator corrects details (new value replaces old system-wide) or erases a record fully on valid request so data no longer appears in lists or searches.

**Related:** NFR-004, NFR-005

### REQ-TIMETABLE · approved · source: requirements:timetable-building

Staff maintain reference data (subjects, rooms, teachers, periods) and manually build class timetables, with clash warnings for double-booked teachers or rooms.

- Maintain timetable building blocks: add/edit/remove subjects, rooms, teachers and periods; changes available immediately when building or viewing timetables.
- Build a class timetable: assign subject, teacher and room to each period slot for a class; lessons can be changed or removed with the timetable updating accordingly.
- Warn on timetable clashes: assigning an already-booked teacher or room for the same period triggers a warning before the assignment is confirmed.

### REQ-ATTENDANCE · approved · source: requirements:attendance

Staff record per-session attendance status for enrolled students and can view a student's attendance summary.

- Record session attendance: mark each enrolled student present, absent or late for a lesson session and save; a previously recorded status can be changed and replaces the earlier one.
- View attendance summary: open a student's summary to see counts of present, absent and late sessions.

### REQ-GRADES · approved · source: requirements:grades

Staff enter and view subject grades per term validated against an admin-configurable grading scheme.

- Enter subject grades: record a grade for a student/subject/term using a value allowed by the grading scheme; invalid values are rejected and valid values shown; existing grades can be changed.
- View student grades: open a student's grades for a term to see each subject with its recorded grade.
- Configure grading scheme: an administrator defines and saves the set of valid grades/marks used school-wide; edits to allowed values change what later grade entry accepts.

### REQ-DASHBOARD · approved · source: requirements:admin-dashboard

Admin and office staff land on a dashboard after sign-in with navigation to timetable, attendance and grade management areas.

Dashboard navigation: after signing in, staff see navigation to timetable, attendance and grade management; selecting one takes them to that management area.

**Related:** NFR-007

### NFR-001 · approved · source: requirements:NFR-001

Passwords must be stored only as a hash, never as readable text.

Category: security. Staff credentials are stored only as a hash; an administrator inspecting how passwords are held sees no plain-text password.

**Related:** REQ-SIGNIN-ACCOUNTS

### NFR-002 · approved · source: requirements:NFR-002

Sessions must expire on idle timeout and end on sign-out or account deactivation.

Category: security. Staff sessions are time-limited and expire after a configured idle lifetime, end when the user signs out, and end for any active session when an administrator deactivates that account -- protecting pupil data on unattended, shared or revoked devices.

**Related:** REQ-SIGNIN-ACCOUNTS

### NFR-003 · approved · source: requirements:NFR-003

Sign-in failure messages must not reveal whether an email belongs to an existing account.

Category: security. A failed sign-in attempt shows a generic error that does not disclose whether the entered email matches an existing account.

**Related:** REQ-SIGNIN-ACCOUNTS

### NFR-004 · approved · source: requirements:NFR-004

Only admin and office staff may reach student records; other roles are denied access.

Category: privacy. Student records are restricted to admin and office staff; any user without that role attempting to reach them is denied access.

**Related:** REQ-STUDENT-RECORDS

### NFR-005 · approved · source: requirements:NFR-005

The system must let an administrator correct and erase a child's personal data to meet UK GDPR / Data Protection Act 2018 obligations.

UK GDPR / Data Protection Act 2018: right to rectification and erasure. Category: compliance. An administrator can correct a student's details across the system and erase a student's record so the personal data no longer appears anywhere, supporting children's-data obligations under UK GDPR and the DPA 2018.

**Related:** REQ-STUDENT-RECORDS

### NFR-006 · approved · source: requirements:NFR-006

All children's personal data must be held in the UK to meet UK GDPR / Data Protection Act 2018 obligations.

UK GDPR / Data Protection Act 2018: data residency / international transfer restriction. Category: compliance. All children's personal data is held in the UK (reflected in the choice of AWS eu-west-2 London region in the tech stack).

**Related:** REQ-STACK

### NFR-007 · approved · source: requirements:NFR-007

The dashboard and its pages must remain usable on small screens without horizontal scrolling.

Category: usability. The dashboard and its pages adapt to small screens so navigation and content stay usable on a phone or tablet without horizontal scrolling.

**Related:** REQ-DASHBOARD

### NFR-008 · approved · source: requirements:NFR-008

The system is sized for a single secondary school of up to ~2,000 pupils plus staff and parents, not a multi-school platform.

Category: scalability. Target: up to roughly 2,000 students plus staff and parents for one school; the system is not designed as a multi-school platform.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-10

**Capabilities in scope:** Student records & enrolment management, Manual class timetable building (classes, subjects, teachers, rooms, periods), Per-session attendance recording (present / absent / late), Grade entry against subjects, Admin-configurable grading scheme, Admin dashboard for timetable, attendance and grades, Admin/office staff login

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The heart of this system is rules: who may see which child's record, how a grading scheme converts marks to grades, how a term's report cards are generated. FastAPI (Python) expresses that logic clearly and has strong, well-tested libraries for the two heavy jobs here -- reading/writing CSV and Excel files and producing PDF report cards -- which keeps your bulk import/export and reports reliable. |
| cloud | AWS | You hold children's personal data under UK GDPR, so where it physically lives matters. AWS has a London (eu-west-2) region, letting you keep all data in the UK, and offers the managed database, file storage and backups a single school can run without its own server room or IT team. |
| database | PostgreSQL | Student records, enrolment, timetables, attendance sessions and grades are all tightly related, auditable data for up to ~2,000 pupils plus staff and parents -- exactly what a relational database is built to keep consistent. PostgreSQL enforces the links (a parent to their own children, a grade to a student and subject) so the portal can never show one family another child's data, which is central to your GDPR obligation. |
| frontend | React | Four different user groups (office staff, teachers, parents, students) each see a different view of the same data, and parents/students will mostly reach it from phones. React handles these distinct role-based screens and a responsive layout from one codebase, so you ship one web app that works on a laptop in the office and a phone at home without a separate mobile app. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Secure access for admin and office staff

Admin/office staff sign in with email and password to use the system. In this Lightweight MVP the only accounts are admin/office staff; teacher, parent and student logins, together with the parent/student portal, are part of the wider understanding but are deferred beyond this version. Account access must be controllable by an admin, and sign-in/session security must be stated as checkable outcomes (sessions expire, signing out or deactivating an account ends them, passwords stored hashed). The login experience must work on a mobile-responsive web page.

### US-001: Admin/office staff sign in with email and password

**Priority:** critical

> As a member of admin/office staff, I want to sign in with my email address and password, so that I can access the student management system to do my work.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I have an active account with email and a password set to <set-at-first-login> | I enter my correct email and password on the sign-in page | I am signed in and taken to the admin dashboard |
| AC-002 | I am on the sign-in page | I enter an email or password that does not match an active account | I am refused access and shown an error that does not reveal whether the email exists |
| AC-003 | the system stores my credentials | an administrator inspects how passwords are held | passwords are stored only as a hash, never as readable text |

### US-002: Admin provisions and deactivates staff accounts

**Priority:** high

> As a system administrator, I want to create, edit and deactivate admin/office staff accounts, so that only current authorised staff can access the system.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | I am signed in as an administrator | I create a new staff account with a name, email and role | the account is created and the new user can set their password via a <set-at-first-login> flow |
| AC-005 | an active staff account exists | I deactivate that account | the user can no longer sign in and any of their active sessions end |

### US-003: Sessions expire and sign-out ends access

**Priority:** high

> As a member of admin/office staff, I want my session to be time-limited and to end when I sign out, so that an unattended or shared device cannot be used to reach pupil data.

| ID | Given | When | Then |
|---|---|---|---|
| AC-006 | I am signed in | I choose to sign out | my session ends and I must sign in again to reach any protected page |
| AC-007 | I am signed in and leave the session idle beyond the configured session lifetime | I next try to use a protected page | my session has expired and I am required to sign in again |

## EPIC-002: Student records and enrolment management

Admin/office staff create and maintain student records and enrol students into year groups and classes. Because the system holds children's personal data for a UK school, access is role-restricted and records can be corrected and erased to meet UK GDPR / Data Protection Act 2018 obligations. Assumption: this is an internal operations tool only — no fees, tuition or payment/billing features are in scope. Assumption: CSV/Excel bulk import/export of students, noted in the wider understanding, is deferred beyond this Lightweight MVP; records are maintained individually.

### US-004: Create and maintain a student record

**Priority:** critical

> As a member of admin/office staff, I want to create and edit a student's personal and contact details, so that the school holds accurate records for each pupil.

| ID | Given | When | Then |
|---|---|---|---|
| AC-008 | I am signed in as admin/office staff | I create a student record with the required fields (such as name, date of birth and year group) | the record is saved and appears in the student list |
| AC-009 | an existing student record | I update a field and save | the change is stored and shown the next time the record is opened |
| AC-010 | I am creating a student record | I leave a required field empty | the record is not saved and I am shown which fields are required |

### US-005: Enrol a student into a year group and class

**Priority:** high

> As a member of admin/office staff, I want to enrol a student into a year group and assign them to classes, so that the student appears on the correct class lists for timetable, attendance and grades.

| ID | Given | When | Then |
|---|---|---|---|
| AC-011 | a student record and at least one class exist | I enrol the student into a class | the student appears on that class's roster |
| AC-012 | a student is enrolled in a class | I remove them from that class | they no longer appear on that class's roster |

### US-006: Search and view student records

**Priority:** medium

> As a member of admin/office staff, I want to search for and open a student's record, so that I can quickly find a pupil's details when needed.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | several student records exist | I search by name or year group | the matching students are listed and I can open any of them |

### US-007: Correct and erase personal data for data-protection compliance

**Priority:** high

> As a system administrator, I want to correct or erase a student's personal data on request, so that the school can meet UK GDPR / Data Protection Act 2018 obligations for children's data.

| ID | Given | When | Then |
|---|---|---|---|
| AC-014 | a student record contains personal data | I am asked to correct a detail and I update it | the corrected value replaces the previous one across the system |
| AC-015 | a valid erasure request for a student | I delete that student's record | the student's personal data is removed from the system and no longer appears in lists or searches |
| AC-016 | a user without an admin/office-staff role | they attempt to reach student records | access is denied |

## EPIC-003: Manual class timetable building

Admin/office staff build class timetables by hand, assigning subjects, teachers, rooms and periods to classes. Assumption: timetables are created manually; the system does not auto-generate or optimise timetables. Teachers and rooms are reference data maintained by admin so they can be assigned on the timetable.

### US-008: Maintain subjects, rooms, teachers and periods

**Priority:** high

> As a member of admin/office staff, I want to maintain the lists of subjects, rooms, teachers and timetable periods, so that I have the building blocks to assemble timetables.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | I am signed in as admin/office staff | I add a subject, room, teacher or period | it is saved and available to select when building a timetable |
| AC-018 | an existing subject, room, teacher or period | I edit or remove it | the change is reflected the next time I build or view a timetable |

### US-009: Build a class timetable manually

**Priority:** high

> As a member of admin/office staff, I want to assign a subject, teacher, room and period to each timetabled lesson for a class, so that each class has a complete weekly timetable.

| ID | Given | When | Then |
|---|---|---|---|
| AC-019 | subjects, teachers, rooms and periods exist and a class is selected | I assign a subject, teacher and room to a period slot | that lesson appears in the class's timetable |
| AC-020 | a lesson has been placed on a class timetable | I change or remove the assignment | the class timetable updates accordingly |

### US-010: Warn on timetable clashes

**Priority:** medium

> As a member of admin/office staff, I want to be warned when a teacher or room is already booked for a period, so that I can avoid double-booking when building timetables manually.

| ID | Given | When | Then |
|---|---|---|---|
| AC-021 | a teacher or room is already assigned to a period | I try to assign that same teacher or room to another class in the same period | I am warned of the clash before the assignment is confirmed |

## EPIC-004: Per-session attendance recording

Attendance is recorded per class/lesson session with a status of present, absent or late, and attendance can be summarised per student. Assumption: in this Lightweight MVP attendance is recorded by admin/office staff through the admin dashboard; teacher self-service entry is deferred with the teacher login. Assumption: no biometric or card-swipe hardware; attendance is entered in the application. Assumption: email absence alerts, noted in the wider understanding, are deferred beyond this version.

### US-011: Record attendance for a lesson session

**Priority:** high

> As a member of admin/office staff, I want to mark each enrolled student present, absent or late for a given lesson session, so that the school has an accurate per-session attendance record.

| ID | Given | When | Then |
|---|---|---|---|
| AC-022 | a class has a scheduled lesson session and enrolled students | I set each student's status to present, absent or late and save | the attendance for that session is stored against each student |
| AC-023 | attendance has already been recorded for a session | I change a student's status and save | the updated status replaces the previous one for that session |

### US-012: View attendance summary for a student

**Priority:** medium

> As a member of admin/office staff, I want to view a student's attendance summary across their sessions, so that I can see patterns of absence or lateness.

| ID | Given | When | Then |
|---|---|---|---|
| AC-024 | a student has attendance recorded across several sessions | I open their attendance summary | I see counts of present, absent and late sessions for that student |

## EPIC-005: Grade entry against subjects

Grades are entered against subjects for students per term, using the admin-configured grading scheme. Assumption: in this Lightweight MVP grades are entered by admin/office staff via the admin dashboard; teacher self-service entry is deferred with the teacher login. Assumption: PDF per-term report cards and report-availability email notifications, noted in the wider understanding, are deferred beyond this version; grades are entered and viewed in the application.

### US-013: Enter a grade for a student in a subject

**Priority:** high

> As a member of admin/office staff, I want to record a grade for a student in a subject for a term, so that the school holds each pupil's results per subject.

| ID | Given | When | Then |
|---|---|---|---|
| AC-025 | a grading scheme is configured and a student is enrolled in a subject | I enter a grade value allowed by the scheme for that student, subject and term | the grade is saved against the student for that subject and term |
| AC-026 | I am entering a grade | I enter a value that is not allowed by the configured grading scheme | the grade is rejected and I am told which values are valid |
| AC-027 | a grade has already been recorded | I change it and save | the updated grade replaces the previous value |

### US-014: View a student's grades

**Priority:** medium

> As a member of admin/office staff, I want to view a student's grades across their subjects for a term, so that I can review the pupil's results.

| ID | Given | When | Then |
|---|---|---|---|
| AC-028 | a student has grades recorded in several subjects | I open their grades for a term | I see each subject with its recorded grade |

## EPIC-006: Admin-configurable grading scheme

An administrator configures the grading scheme (the set of allowed grades/marks) that grade entry validates against. Assumption: the grading scheme is configurable by admin and applies school-wide for the MVP.

### US-015: Configure the grading scheme

**Priority:** medium

> As a system administrator, I want to define the set of valid grades or marks used across the school, so that grade entry is consistent and only valid values can be recorded.

| ID | Given | When | Then |
|---|---|---|---|
| AC-029 | I am signed in as an administrator | I define the allowed grade values for the scheme and save | the scheme is stored and used to validate grade entry |
| AC-030 | a grading scheme is in place | I edit the allowed values and save | subsequent grade entry validates against the updated scheme |

## EPIC-007: Admin dashboard for timetable, attendance and grades

A mobile-responsive admin dashboard gives admin/office staff a single place to reach timetable, attendance and grade management. Assumption: the application is delivered as a mobile-responsive web app; native mobile apps are out of scope.

### US-016: Reach timetable, attendance and grades from a dashboard

**Priority:** medium

> As a member of admin/office staff, I want a dashboard linking to timetable, attendance and grade management, so that I can navigate to each core task from one place after signing in.

| ID | Given | When | Then |
|---|---|---|---|
| AC-031 | I am signed in as admin/office staff | I land on the dashboard | I see navigation to timetable, attendance and grade management |
| AC-032 | I am on the dashboard | I select timetable, attendance or grades | I am taken to the corresponding management area |

### US-017: Use the dashboard on a mobile-sized screen

**Priority:** low

> As a member of admin/office staff, I want the dashboard and its pages to adapt to small screens, so that I can work from a phone or tablet as well as a desktop.

| ID | Given | When | Then |
|---|---|---|---|
| AC-033 | I open the dashboard on a mobile-sized viewport | the page renders | the layout adapts so navigation and content remain usable without horizontal scrolling |
<!-- sdlc:auto:end epics -->
