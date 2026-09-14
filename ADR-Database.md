# ADR: Database

Parent page: [Decisions](Decisions)

**Status:** Proposed. Local PostgreSQL scaffolding exists; the long-term cloud database is not decided.

## Context

The application needs somewhere to persist gift lists, wishlists, user preferences, and gift history. The backend currently scaffolds a local PostgreSQL connection for development, but no long-term cloud database has been selected.

The eventual choice must be free to the team for the project period, work with Open Liberty/JDBC or the selected persistence approach, support the application's security and audit requirements, and remain usable by the deployed backend. A local development database is not evidence that a production provider has been chosen.

## Options considered

Mentioned so far, informally, not evaluated in depth:

- **PostgreSQL**, free and open-source, well-documented, widely supported. This is the current local development choice and is also a candidate for cloud hosting, but the provider still needs to be selected.
- **MongoDB Atlas**, available with a $50 credit via the GitHub Student Developer Pack, if the data model and backend persistence approach support a document database.
- **Free cloud PostgreSQL providers**, including student-credit or free-tier services. These must be compared for sleeping/pausing behavior, storage and connection limits, backups, region, SSL requirements, and whether the free allowance lasts for the project period.
- **A free-tier cloud database paired with the selected backend host**, provided it supports secure remote connections from Open Liberty and does not require a paid plan for production-like use.

The local PostgreSQL setup is useful for scaffolding and development, but it does not settle the cloud decision. Candidates still need to be evaluated against our actual data model and the SVT requirement to validate an end-to-end flow (front end through REST layer to database and back), including authentication, audit logging, persistence across restarts, and the provider's free-tier constraints.

## Decision

Not yet made. Full Stack should select and record a free cloud database provider here once it is tested with the deployed Open Liberty backend, along with the reasoning, limits, credentials strategy, and migration/backup plan. Until then, local PostgreSQL remains development scaffolding only.

## Consequences

The local PostgreSQL setup gives the backend a concrete JDBC/data-source target during development. The eventual cloud choice will add provider-specific concerns such as TLS, network access, secrets, connection pooling, backups, free-tier expiration or quotas, and data durability. A provider change should not force frontend changes because the frontend communicates with the backend through REST.

See also: [Decisions](Decisions), [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline)
