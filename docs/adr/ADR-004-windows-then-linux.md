# ADR-004: Windows for development, Windows server first, Linux later

Status: Accepted
Date: 2026-12-08
Deciders: Terry (project owner)

## Context
Remote students may find Linux difficult, and the team should have a short learning curve. Linux servers avoid Windows Server licences and suit containers, so they are the likely long-term target.

## Decision
- Develop on Windows.
- Deploy to a Windows server initially.
- Move the server to Linux later.

## Alternatives rejected
- **Linux from the start:** adds a learning burden for students and the lead's immediate team, with no early benefit.
- **Windows permanently:** keeps licence cost for every client and leaves containers awkward.

## Consequences
- Code must stay portable (ARCHITECTURE.md section 11). A Linux build and test job in CI should be added early, so portability is proven continuously instead of discovered at migration time.
- Docker on Windows Server is awkward and PostgreSQL has no maintained Windows container images, so on the Windows server PostgreSQL is installed natively by script. Docker is used on developer machines and CI.
- The later move to Linux must be planned and tested, not assumed.

## Revisit if
A client requires Linux earlier, or Windows Server licensing becomes a blocker for a client.
