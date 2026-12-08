# CMS Architecture (the "what")

Status: DRAFT v0.1, 2026-12-08. Owner: CCB. The reasons behind each choice are in the ADRs: see `adr/README.md`. Changing anything here that an ADR covers requires a new, superseding ADR approved by the CCB (see `/docs/PROCESS.md`).

## 1. Purpose and scope

CMS (Commissioning Management System) manages the commissioning of a build, from a private house to a hospital, data centre or refinery: systems, tests, evidence and sign-off. It is aimed first at the Philippines and other emerging markets, where quality on government-funded projects is a growing concern.

This document says what the system is made of. It does not say why; the ADRs do.

## 2. Quality goals (in priority order)

1. **Correctness and auditability.** Evidence of who did what, when, must be trustworthy.
2. **Maintainability.** No redundancy, no feature creep, one way of doing each thing.
3. **Security.** Contributors have least access. Access rights are the enforcement mechanism.
4. **Low cost for the client.** No licence fees on the production path where avoidable.
5. **Learnability.** A weaker student must be productive without knowing the whole system.

## 3. System overview

```mermaid
flowchart LR
    FE["Front end (React web, proposed)"] -->|"REST / JSON over HTTPS"| API["ASP.NET Core API"]
    API --> DB[("PostgreSQL")]
    OAS["OpenAPI contract"] -.defines.- API
    OAS -.generates typed client.- FE
```

- **One back end, one database, one API style.** A second of any of these needs a superseding ADR.
- **The API is the only way to reach the data.** Front ends never touch the database.
- **OpenAPI is the contract** between back end and front end. Both sides are built and tested against it.

## 4. Components

| Component | Technology | Notes |
|---|---|---|
| API | ASP.NET Core (modern cross-platform .NET) | The only component with business logic and data access |
| Database | PostgreSQL | Schema built from migration scripts only |
| API contract | OpenAPI (Swagger) | Source of truth for the front end; Postman collections derived from it |
| Front end | React web (proposed; not yet an ADR) | Keep business logic out of UI components so mobile (Expo) can reuse it later |
| Mobile | Deferred | Field inspection is plausible later; not in the first release |

## 5. API principles

- REST over HTTPS, JSON bodies, resource-oriented URLs.
- Every endpoint is a named, owned operation, traceable to an approved BR or FR.
- Every endpoint is authorised and audit-logged.
- Versioned from the start (for example `/api/v1/`). Breaking changes mean a new version and a CCB-approved FR.
- No endpoint is added without checking for an existing one that does the job.

## 6. Data

- PostgreSQL is the single source of truth.
- The schema is created and changed only by migration scripts held in the repo, in `/db/`. Hand-edits to any environment are forbidden, and CI fails if the database differs from what the migrations produce.
- Migrations are tested both ways: empty database to current, and previous baseline (with data loaded) to current.
- Test data is synthetic and generated from a fixed random seed. Real client data is never used in test.
- Audit and version history for commissioning records is a core requirement. Its detailed design is an open item (section 12).

## 7. Environments

| Environment | Where | How built |
|---|---|---|
| Developer machine | Windows | Scripts in `/env/dev/`; PostgreSQL in Docker (Docker Desktop with WSL2) |
| CI | Hosted or self-hosted runner | Scripts in `/env/ci/`; throwaway PostgreSQL container per run |
| Staging | Windows server | Scripts in `/env/staging/`; PostgreSQL installed natively |
| Production | Windows server initially, Linux later | Scripts in `/env/prod/` |

All environment scripts are idempotent (running twice is harmless), live in git, and are reviewed like code.

## 8. Testing and CI

Three tiers (the CI workflow itself is not yet written):

1. **Every PR (target under 10 minutes):** policy checks (branch name, approved CR, submission package), build, unit tests, lint, secret scan, tiny database.
2. **Merge to CMS-DEV `main`:** integration and API tests against a medium synthetic database; produce the build artifact.
3. **Nightly:** full regression on a large synthetic database, dependency vulnerability audit, duplicate-code scan (the automated redundancy defence).

Rules:
- New tests must be shown failing against the old code, then passing against the new. CI produces the red-run and green-run logs, not the developer.
- PR builds run with no secrets. CI configuration is owned by the CCB.
- A Linux build and test job should run from early on, so code stays portable to the later Linux server (ADR-004).

## 9. Repositories

| Repo | Purpose | Access |
|---|---|---|
| CMS-PUB | Public marketing: README, licence, CV, letters | Public |
| CMS-STA | Staging area where students work | Contributors under NDA |
| CMS-DEV | Reviewed, merged code; baselines | Restricted managers only |

Low-skill front-end students need only a running server plus Swagger and Postman, plus their own front-end code. They do not need back-end source.

## 10. Security

- Least-privilege access by repo and branch, enforced by branch protection and CODEOWNERS.
- All contributors sign an NDA.
- Secret scanning on; no secrets in PR builds; CI config under CCB ownership.
- Code-owner review is required on authentication and data-access code.
- Authentication and authorisation design: open item (section 12).

## 11. Portability rules (because Linux comes later)

- Target modern .NET, never the old .NET Framework.
- No Windows-only APIs in application code. If one is unavoidable, isolate it behind an interface and record it.
- Treat file paths as case-sensitive and use portable path handling.
- Do not rely on Windows line endings or the Windows registry.
- Keep infrastructure specifics in `/env/`, not in application code.

## 12. Open items

- Authentication and authorisation approach (identity provider, roles, per-project access).
- Audit and versioning model for commissioning records.
- Front-end decision: React web confirmed? (needs an ADR)
- Migration tooling choice.
- Hosting and CI platform, subject to confirming plan limits.
- Baseline and release process.
- Backup, recovery and data retention.
- Multi-tenancy: one database per client, or shared. This affects security and cost.
