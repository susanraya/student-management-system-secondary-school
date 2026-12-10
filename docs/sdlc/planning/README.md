# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Gives admin/office staff secure email+password sign-in, with admin control over accounts and enforced session security. Only admin/office-staff accounts exist in this MVP; teacher, parent and student logins and the parent portal are explicitly deferred.

Goal: secure access for admin and office staff. Scope for this Lightweight MVP is admin/office-staff accounts only. Access must be admin-controllable (create/edit/deactivate), sessions must expire and sign-out must end access, and passwords must be stored hashed. Login must work on a mobile-responsive web page.

**Related:** US-001, US-002, US-003

### EPIC-002 · approved · source: planning:EPIC-002

Admin/office staff create and maintain student records and enrol students into year groups and classes, with role-restricted access and correction/erasure to meet UK GDPR / Data Protection Act 2018 obligations for children's data.

Goal: student records and enrolment management. Explicit assumptions: this is an internal operations tool only (no fees, tuition or payment/billing features); CSV/Excel bulk import/export is deferred beyond this Lightweight MVP, so records are maintained individually.

**Related:** US-004, US-005, US-006, US-007

### EPIC-003 · approved · source: planning:EPIC-003

Admin/office staff build class timetables by hand, assigning subjects, teachers, rooms and periods to classes, with clash warnings to avoid double-booking.

Goal: manual class timetable building. Explicit assumption: timetables are created manually; the system does not auto-generate or optimise timetables. Teachers and rooms are reference data maintained by admin for assignment on the timetable.

**Related:** US-008, US-009, US-010

### EPIC-004 · approved · source: planning:EPIC-004

Attendance is recorded per class/lesson session with present/absent/late status, and can be summarised per student.

Goal: per-session attendance recording. Explicit assumptions: attendance is entered by admin/office staff via the admin dashboard in this MVP (teacher self-service entry deferred with teacher login); no biometric/card-swipe hardware; email absence alerts are deferred beyond this version.

**Related:** US-011, US-012

### EPIC-005 · approved · source: planning:EPIC-005

Grades are entered against subjects for students per term using the admin-configured grading scheme, and can be viewed per student.

Goal: grade entry against subjects. Explicit assumptions: grades are entered by admin/office staff via the admin dashboard in this MVP (teacher self-service entry deferred with teacher login); PDF per-term report cards and report-availability email notifications are deferred beyond this version, so grades are entered and viewed in-application.

**Related:** US-013, US-014

### EPIC-006 · approved · source: planning:EPIC-006

An administrator configures the school-wide grading scheme that grade entry validates against.

Goal: admin-configurable grading scheme. Explicit assumption: the grading scheme is configurable by admin and applies school-wide for the MVP.

**Related:** US-015

### EPIC-007 · approved · source: planning:EPIC-007

A mobile-responsive admin dashboard gives admin/office staff a single place to reach timetable, attendance and grade management.

Goal: admin dashboard for timetable, attendance and grades. Explicit assumption: the application is delivered as a mobile-responsive web app; native mobile apps are out of scope.

**Related:** US-016, US-017

### SPRINT-1 · approved · source: planning:Sprint 1

First of four 20-point sprints in the approved v1 plan. Goal: get auth, the core student record, timetable reference data and the grading scheme in place.

Plan v1, Sprint 1, capacity 20. Goal text: 'Auth, core student record, timetable reference data and grading scheme in place.' Related story ids are inferred by matching this goal wording to story titles (US-001 sign-in, US-004 student record, US-008 reference data, US-015 grading scheme); the input's item list does not explicitly tag items with a sprint number, so this mapping should be confirmed.

**Related:** EPIC-001, US-001, EPIC-002, US-004, EPIC-003, US-008, EPIC-006, US-015

### SPRINT-2 · approved · source: planning:Sprint 2

Second sprint in the approved v1 plan. Goal: staff account lifecycle, session controls, enrolment, search and GDPR correction/erasure.

Plan v1, Sprint 2, capacity 20. Goal text: 'Staff account lifecycle, session controls, enrolment, search and GDPR correction/erasure.' Related story ids (US-002 account lifecycle, US-003 session controls, US-005 enrolment, US-006 search, US-007 GDPR correction/erasure) are inferred from goal wording matching story titles; not an explicit sprint-assignment field in the input.

**Related:** US-002, US-003, US-005, US-006, US-007

### SPRINT-3 · approved · source: planning:Sprint 3

Third sprint in the approved v1 plan. Goal: manual class timetable with clash warnings, and grade entry against the scheme.

Plan v1, Sprint 3, capacity 20. Goal text: 'Manual class timetable with clash warnings, and grade entry against the scheme.' Includes US-009's four sub-tasks (US-009-T1 data model/migration, US-009-T2 lesson assignment endpoints, US-009-T3 timetable retrieval endpoint, US-009-T4 timetable grid UI) per the plan item list. Related story ids inferred from goal wording matching story titles; not an explicit sprint-assignment field in the input.

**Related:** US-009, US-010, US-013

### SPRINT-4 · approved · source: planning:Sprint 4

Fourth sprint in the approved v1 plan. Goal: attendance recording and summaries, grade viewing, and the mobile-responsive dashboard.

Plan v1, Sprint 4, capacity 20. Goal text: 'Attendance recording and summaries, grade viewing, and the mobile-responsive dashboard.' Related story ids inferred from goal wording matching story titles; not an explicit sprint-assignment field in the input.

**Related:** US-011, US-012, US-014, US-016, US-017
<!-- sdlc:auto:end narrative -->
