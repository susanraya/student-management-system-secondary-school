# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Give admin and office staff secure, role-controlled sign-in and session management; other user roles and the parent/student portal are deferred.

Admin/office staff sign in with email and password. In this Lightweight MVP the only accounts are admin/office staff; teacher, parent and student logins and the parent/student portal are deferred beyond this version. Account access is controllable by an admin, with checkable sign-in/session security outcomes (session expiry, sign-out/deactivation ending sessions, hashed password storage). The login experience must be mobile-responsive.

**Related:** US-001, US-002, US-003

### EPIC-002 · approved · source: planning:EPIC-002

Enable admin/office staff to create, maintain, enrol and search student records, with correction/erasure for GDPR compliance.

Admin/office staff create and maintain student records and enrol students into year groups and classes. Access is role-restricted, and records can be corrected and erased to meet UK GDPR / Data Protection Act 2018 obligations. Assumption: internal operations tool only -- no fees, tuition or payment/billing features in scope. Assumption: CSV/Excel bulk import/export is deferred beyond this Lightweight MVP; records are maintained individually.

**Related:** US-004, US-005, US-006, US-007

### EPIC-003 · approved · source: planning:EPIC-003

Let admin/office staff manually build and maintain class timetables using subject/teacher/room/period reference data, with clash warnings.

Admin/office staff build class timetables by hand, assigning subjects, teachers, rooms and periods to classes. Assumption: timetables are created manually; the system does not auto-generate or optimise timetables. Teachers and rooms are reference data maintained by admin so they can be assigned on the timetable.

**Related:** US-008, US-009, US-010

### EPIC-004 · approved · source: planning:EPIC-004

Allow admin/office staff to record per-session attendance status and view per-student attendance summaries.

Attendance is recorded per class/lesson session with a status of present, absent or late, and can be summarised per student. Assumption: in this Lightweight MVP attendance is recorded by admin/office staff via the admin dashboard; teacher self-service entry is deferred with the teacher login. Assumption: no biometric or card-swipe hardware. Assumption: email absence alerts are deferred beyond this version.

**Related:** US-011, US-012

### EPIC-005 · approved · source: planning:EPIC-005

Enable admin/office staff to enter and view per-subject, per-term student grades validated against the grading scheme.

Grades are entered against subjects for students per term, using the admin-configured grading scheme. Assumption: in this Lightweight MVP grades are entered by admin/office staff via the admin dashboard; teacher self-service entry is deferred with the teacher login. Assumption: PDF per-term report cards and report-availability email notifications are deferred beyond this version; grades are entered and viewed in the application.

**Related:** US-013, US-014

### EPIC-006 · approved · source: planning:EPIC-006

Let an administrator configure the school-wide grading scheme that grade entry validates against.

An administrator configures the grading scheme (the set of allowed grades/marks) that grade entry validates against. Assumption: the grading scheme is configurable by admin and applies school-wide for the MVP.

**Related:** US-015

### EPIC-007 · approved · source: planning:EPIC-007

Provide a mobile-responsive admin dashboard giving staff a single navigable entry point to timetable, attendance and grade management.

A mobile-responsive admin dashboard gives admin/office staff a single place to reach timetable, attendance and grade management. Assumption: the application is delivered as a mobile-responsive web app; native mobile apps are out of scope.

**Related:** US-016, US-017
<!-- sdlc:auto:end narrative -->
