# ADR-005: Scripted environments, with Docker for dev and CI

Status: Accepted
Date: 2026-12-08
Deciders: Terry (project owner)

## Context
Isolation and realistic test environments, with different database sizes, are essential for quality. A remote team with varied skills must get identical environments, and "works on my machine" problems must be avoided.

## Decision
- Every environment is created from scripts, and the scripts are persisted in git under `/env/`.
- Scripts are idempotent and reviewed like code.
- Developer machines and CI use Docker containers for PostgreSQL. The Windows server uses a native PostgreSQL install made by script, until the move to Linux.
- The schema is built only from migration scripts. Hand-edits to any environment are forbidden.
- Test data is synthetic and generated from a fixed random seed. Real client data is never used in test.
- Test database sizes by tier: tiny per PR, medium on merge to DEV, large nightly.

## Alternatives rejected
- **Written setup instructions:** drift and are skipped under pressure.
- **Shared development database:** tests pollute each other and break isolation.
- **Prebuilt VM images:** large downloads for weak connections, and hard to review as code.

## Consequences
- Students need Docker Desktop with WSL2. Check its licensing terms for the team, and check each student's first install, because images are large downloads on patchy connections.
- Environment scripts are part of the reviewed code base and subject to the CCB process.
- Upgrade paths are tested with data loaded, as well as clean builds.

## Revisit if
Docker proves unworkable on student hardware or connections, in which case a native-install script path is the fallback.
