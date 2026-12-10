<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI 0.115 for Backend

Status: Accepted  
Date: 2026-12-10

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI 0.115
- Django REST Framework
- Flask

## Decision Outcome

Chosen option: FastAPI 0.115, because Expresses the core rules clearly -- role-based access to each child's record, grading-scheme validation, timetable clash detection and session lifecycle -- with Pydantic validation and async I/O at single-school scale.

## Consequences

Batch jobs for the deferred imports/report cards/emails need the separate Redis-backed worker rather than running inline.
<!-- sdlc:auto:end adr -->