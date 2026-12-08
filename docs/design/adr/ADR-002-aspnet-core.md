# ADR-002: ASP.NET Core for the back end

Status: Accepted
Date: 2026-12-08
Deciders: Terry (project owner)

## Context
The back end must be strongly structured and easy to quality-control, developed on Windows by a remote student team, and deployable on Windows first and Linux later. The technical lead has 30+ years of C# and .NET experience.

## Decision
Use ASP.NET Core (modern, cross-platform .NET, not the old .NET Framework) for the API.

## Alternatives rejected
- **Node.js / TypeScript:** one language across back and front end, but weaker typing discipline for this system, and it forgoes the lead's depth in .NET.
- **Java (Spring):** capable, but no team strength in it.
- **Python:** quick to start, but weaker static guarantees for a long-lived, quality-controlled code base.

## Consequences
- Developed on Windows in Visual Studio or VS Code; deployed unchanged to Linux later.
- First-class OpenAPI tooling supports ADR-003.
- The team uses two languages: C# (back end) and TypeScript (front end). Accepted for the sake of quality control.
- Portability rules apply to all code (see ARCHITECTURE.md section 11).

## Revisit if
Too few students can be trained in C# to staff the back end.
