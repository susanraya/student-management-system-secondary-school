# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| Admin Web SPA | React 19 static site (S3 static website / dev host) | Static assets served to the browser; reads VITE_API_BASE_URL | CDN/static, single school | dev |
| API Service | FastAPI 0.115 on Uvicorn | Python 3.12 container | 1-2 instances, single school (~2,000 pupils) | dev |
| Background Worker | FastAPI 0.115 worker process | Python 3.12 container | 1 instance; idle until deferred batch jobs ship | dev |
| PostgreSQL | Amazon RDS for PostgreSQL 16 | Managed PostgreSQL in eu-west-2 (London) | Single instance with automated backups | dev |
| Redis Queue | redis:7-alpine | Container | Single node | dev |
| S3 Bucket | Amazon S3 (eu-west-2) | Managed object storage | Durable, UK region | dev |
| SMTP Service | External SMTP (school/UK mail provider) | SaaS | Provider-managed | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_Admin_Web_SPA["Admin Web SPA<br/>React 19 static site (S3 static website / dev host)"]
  n_API_Service["API Service<br/>FastAPI 0.115 on Uvicorn"]
  n_Background_Worker["Background Worker<br/>FastAPI 0.115 worker process"]
  n_PostgreSQL["PostgreSQL<br/>Amazon RDS for PostgreSQL 16"]
  n_Redis_Queue["Redis Queue<br/>redis:7-alpine"]
  n_S3_Bucket["S3 Bucket<br/>Amazon S3 (eu-west-2)"]
  n_SMTP_Service["SMTP Service<br/>External SMTP (school/UK mail provider)"]
  n_Admin_Web_SPA -->|"HTTPS"| n_API_Service
  n_API_Service -->|"TLS/5432"| n_PostgreSQL
  n_API_Service -->|"TCP/6379"| n_Redis_Queue
  n_API_Service -->|"HTTPS"| n_S3_Bucket
  n_Background_Worker -->|"TLS/5432"| n_PostgreSQL
  n_Background_Worker -->|"TCP/6379"| n_Redis_Queue
  n_Background_Worker -->|"HTTPS"| n_S3_Bucket
  n_Background_Worker -->|"SMTP/TLS"| n_SMTP_Service
```
<!-- sdlc:auto:end topology -->
