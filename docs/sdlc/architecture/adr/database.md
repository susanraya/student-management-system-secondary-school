<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-10

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- MySQL
- SQL Server

## Decision Outcome

Chosen option: PostgreSQL 16, because Enforces the tight relationships (a grade to its student and subject, a student to their class roster) so the system stays consistent and auditable for ~2,000 pupils; JSONB holds the grading scheme's allowed values without a second store.

## Consequences

Relational modelling requires migrations as the schema evolves; hard erasure via cascades must be deliberate.
<!-- sdlc:auto:end adr -->