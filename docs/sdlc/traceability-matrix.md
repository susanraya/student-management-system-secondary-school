# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Admin/office staff sign in with email and password | US-001 | 1 | GET /auth/me, POST /auth/login, api, db, sessions, staff_users, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-002 | EPIC-001 | Admin provisions and deactivates staff accounts | US-002 | 2 | PATCH /staff/{id}, POST /auth/set-password, POST /staff, api, db, staff_users, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-003 | EPIC-001 | Sessions expire and sign-out ends access | US-003 | 2 | POST /auth/logout, api, db, sessions | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-004 | EPIC-002 | Create and maintain a student record | US-004 | 1 | GET /students/{id}, PATCH /students/{id}, POST /students, api, db, students, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-005 | EPIC-002 | Enrol a student into a year group and class | US-005 | 2 | DELETE /enrollments/{id}, GET /classes/{id}/roster, POST /students/{id}/enrollments, api, classes, db, enrollments, students, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-006 | EPIC-002 | Search and view student records | US-006 | 2 | GET /students, api, db, students, web | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-007 | EPIC-002 | Correct and erase personal data for data-protection compliance | US-007 | 2 | DELETE /students/{id}, PATCH /students/{id}, api, db, students, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-008 | EPIC-003 | Maintain subjects, rooms, teachers and periods | US-008 | 1 | PATCH /subjects/{id}, POST /subjects, api, db, periods, rooms, subjects, teachers, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-009 | EPIC-003 | Build a class timetable manually | US-009, US-009-T1, US-009-T2, US-009-T3, US-009-T4 | 3 | DELETE /timetable/lessons/{id}, GET /classes/{id}/timetable, PATCH /timetable/lessons/{id}, POST /timetable/lessons, api, classes, db, timetable_lessons, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-010 | EPIC-003 | Warn on timetable clashes | US-010 | 3 | PATCH /timetable/lessons/{id}, POST /timetable/lessons, api, db, timetable_lessons | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-011 | EPIC-004 | Record attendance for a lesson session | US-011 | 4 | POST /attendance/sessions, api, attendance_records, attendance_sessions, db, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-012 | EPIC-004 | View attendance summary for a student | US-012 | 4 | GET /students/{id}/attendance-summary, api, attendance_records, attendance_sessions, db, web | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-013 | EPIC-005 | Enter a grade for a student in a subject | US-013 | 3 | GET /grading-scheme, POST /grades, api, db, grades, grading_schemes, subjects, terms, web | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-014 | EPIC-005 | View a student's grades | US-014 | 4 | GET /students/{id}/grades, api, db, grades, web | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
| US-015 | EPIC-006 | Configure the grading scheme | US-015 | 1 | GET /grading-scheme, PUT /grading-scheme, api, db, grading_schemes, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-016 | EPIC-007 | Reach timetable, attendance and grades from a dashboard | US-016 | 4 | api, web | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-017 | EPIC-007 | Use the dashboard on a mobile-sized screen | US-017 | 4 | web | — | — | not started | not run | 0 | No tests | 0/1 tested · 0/1 passing | — |
<!-- sdlc:auto:end matrix -->
