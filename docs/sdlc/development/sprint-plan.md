# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Auth, core student record, timetable reference data and grading scheme in place

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Admin/office staff sign in with email and password | 5 | backend-agent | — |
| US-004 | Story | Create and maintain a student record | 5 | backend-agent | — |
| US-008 | Story | Maintain subjects, rooms, teachers and periods | 5 | backend-agent | — |
| US-015 | Story | Configure the grading scheme | 3 | backend-agent | — |

## Sprint 2: Sprint 2

Staff account lifecycle, session controls, enrolment, search and GDPR correction/erasure

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-002 | Story | Admin provisions and deactivates staff accounts | 5 | backend-agent | US-001 |
| US-003 | Story | Sessions expire and sign-out ends access | 3 | backend-agent | US-001 |
| US-005 | Story | Enrol a student into a year group and class | 3 | backend-agent | US-004 |
| US-006 | Story | Search and view student records | 3 | frontend-agent | US-004 |
| US-007 | Story | Correct and erase personal data for data-protection compliance | 5 | security-agent | US-004, US-001 |

## Sprint 3: Sprint 3

Manual class timetable with clash warnings, and grade entry against the scheme

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-009 | Story | Build a class timetable manually | 8 | backend-agent | US-008, US-005 |
| ↳ US-009-T1 | Task | Add timetable_lessons data model and migration | — | backend-agent | — |
| ↳ US-009-T2 | Task | Implement lesson assignment endpoints | — | backend-agent | — |
| ↳ US-009-T3 | Task | Implement class timetable retrieval endpoint | — | backend-agent | — |
| ↳ US-009-T4 | Task | Build class timetable grid UI | — | frontend-agent | — |
| US-010 | Story | Warn on timetable clashes | 5 | backend-agent | US-009 |
| US-013 | Story | Enter a grade for a student in a subject | 5 | backend-agent | US-015, US-005 |

## Sprint 4: Sprint 4

Attendance recording and summaries, grade viewing, and the mobile-responsive dashboard

Capacity: 20 points · Committed: 16

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-011 | Story | Record attendance for a lesson session | 5 | backend-agent | US-009, US-005 |
| US-012 | Story | View attendance summary for a student | 3 | frontend-agent | US-011 |
| US-014 | Story | View a student's grades | 3 | frontend-agent | US-013 |
| US-016 | Story | Reach timetable, attendance and grades from a dashboard | 3 | frontend-agent | US-009, US-011, US-013 |
| US-017 | Story | Use the dashboard on a mobile-sized screen | 2 | frontend-agent | US-016 |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
