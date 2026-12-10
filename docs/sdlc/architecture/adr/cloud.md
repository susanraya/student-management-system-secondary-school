<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-10

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Azure
- GCP

## Decision Outcome

Chosen option: AWS, because London region (eu-west-2) keeps all children's personal data in the UK for UK GDPR / Data Protection Act 2018, with managed RDS, S3 and backups a single school can run without its own servers.

## Consequences

Region pinning and encryption/backup configuration are the school's responsibility to keep compliant.
<!-- sdlc:auto:end adr -->