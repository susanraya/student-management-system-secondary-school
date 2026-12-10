<!-- sdlc:auto:start adr -->
# ADR-0001: Use React 19 for Frontend

Status: Accepted  
Date: 2026-12-10

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React 19
- Vue
- Angular

## Decision Outcome

Chosen option: React 19, because Delivers the admin/office-staff role-based screens and a mobile-responsive layout from one codebase as a Vite SPA, served statically and talking to the API over HTTPS with a Bearer token (NFR-007).

## Consequences

A separate SPA origin means auth is token-in-header rather than cookies; client-side routing needs explicit guards for protected pages.
<!-- sdlc:auto:end adr -->