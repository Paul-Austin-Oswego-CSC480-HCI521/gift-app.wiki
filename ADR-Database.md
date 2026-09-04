# ADR: Database

Parent page: [Decisions](Decisions)

**Status:** Proposed. No decision yet.

## Context

The application needs somewhere to persist gift lists, wishlists, user preferences, and gift history. No database has been chosen yet.

## Options considered

Mentioned so far, informally, not evaluated in depth:

- **PostgreSQL**, free and open-source, well-documented, widely supported.
- **MongoDB Atlas**, available with a $50 credit via the GitHub Student Developer Pack.

Neither has been evaluated against our actual data model or the SVT requirement to validate an end-to-end flow (front end through REST layer to database and back), so this needs real discussion once Requirements/Full Stack have a clearer picture of the data involved.

## Decision

Not yet made. Full Stack should record the decision here once it's settled, along with the reasoning.

## Consequences

TBD once a decision is made.

See also: [Decisions](Decisions), [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline)
