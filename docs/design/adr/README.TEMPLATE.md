# Architecture Decision Records

An ADR records one significant technical decision and why it was made. ADRs are never edited after acceptance. To change a decision, write a new ADR that supersedes the old one, and have the CCB approve it.

## Index

| ID | Decision | Status |
|---|---|---|
| ADR-001 | PostgreSQL as the database | Accepted |
| ADR-002 | ASP.NET Core for the back end | Accepted |
| ADR-003 | REST with OpenAPI for the API | Proposed |
| ADR-004 | Windows for development, Windows server first, Linux later | Accepted |
| ADR-005 | Scripted environments, with Docker for dev and CI | Accepted |

"Accepted" means accepted by the project owner. CCB ratification applies once the CCB is constituted.

## Template

```markdown
# ADR-NNN: <decision>

Status: Proposed / Accepted / Superseded by ADR-NNN
Date: YYYY-MM-DD
Deciders: <names>

## Context
## Decision
## Alternatives rejected
## Consequences
## Revisit if
```
