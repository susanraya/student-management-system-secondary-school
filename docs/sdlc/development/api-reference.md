# API Reference

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start endpoints -->
| Method | Path | Handler | Source | Summary |
|---|---|---|---|---|
| POST | /auth/login | login | `backend/app/auth.py:130` | — |
| GET | /auth/me | me | `backend/app/auth.py:138` | — |
| GET | /health | health | `backend/app/main.py:88` | Liveness probe, and the only route here that is not a stub. |
<!-- sdlc:auto:end endpoints -->

<!-- sdlc:auto:start drift -->
**Designed but missing:**

- DELETE /enrollments/{id}
- DELETE /students/{id}
- DELETE /timetable/lessons/{id}
- GET /classes/{id}/roster
- GET /classes/{id}/timetable
- GET /grading-scheme
- GET /students
- GET /students/{id}
- GET /students/{id}/attendance-summary
- GET /students/{id}/grades
- PATCH /staff/{id}
- PATCH /students/{id}
- PATCH /subjects/{id}
- PATCH /timetable/lessons/{id}
- POST /attendance/sessions
- POST /auth/logout
- POST /auth/set-password
- POST /grades
- POST /staff
- POST /students
- POST /students/{id}/enrollments
- POST /subjects
- POST /timetable/lessons
- PUT /grading-scheme
<!-- sdlc:auto:end drift -->

<!-- sdlc:auto:start source -->
Generated from commit `cf0b582`
<!-- sdlc:auto:end source -->
