# ADR-003: REST with OpenAPI for the API

Status: Proposed (awaiting project owner confirmation)
Date: 2026-12-08
Deciders: Terry (project owner)

## Context
The front end talks to the back end through one API. The project values control (no feature creep, no redundancy), auditability and security. Low-skill front-end students will work from a running server with Swagger and Postman.

## Decision
Use a REST API over HTTPS with JSON bodies. The OpenAPI specification is the contract between back end and front end, and a typed client is generated from it.

## Alternatives rejected
- **GraphQL:** one flexible endpoint makes per-operation authorisation, audit logging and CCB control harder, adds query-cost and N+1 security and performance risks, and asks weaker students to learn more. Its main strength, varied clients needing different slices of related data, is not a current need.

## Consequences
- Each endpoint is a named, owned operation traceable to an approved BR or FR.
- Swagger and Postman work out of the box.
- Where a client needs a combined view, add a purpose-built endpoint through the normal CR process rather than a general query language.
- Endpoints are versioned from the start.

## Revisit if
Multiple client types (for example web, mobile and partners) need very different data shapes, and purpose-built endpoints become unmanageable.
