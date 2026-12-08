# ADR-001: PostgreSQL as the database

Status: Accepted
Date: 2026-12-08
Deciders: Terry (project owner)

## Context
CMS needs a relational database that clients can run in production at no licence cost. The team's main prior experience is SQL Server. SQL Server Developer edition is free only for development and testing. A production client would need a paid edition, or Express, which has a 10 GB size limit.

## Decision
Use PostgreSQL for all environments.

## Alternatives rejected
- **SQL Server (Developer, Express or paid editions):** familiar, but production licensing adds cost for every client, and Express limits could be hit by large projects.
- **SQLite:** not suited to a multi-user networked system.

## Consequences
- No database licence cost in production.
- Official Docker images are readily available for dev and CI.
- The team learns PostgreSQL's SQL dialect and tooling.
- On the initial Windows server, PostgreSQL is installed natively by script (see ADR-004, ADR-005).
- A migration tool still has to be chosen.

## Revisit if
A client mandates SQL Server, or a required capability is missing from PostgreSQL.
