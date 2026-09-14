# ADR-003: Database

Parent page: [Decisions](Decisions)

**Status:** Decided (2026-09-14). Neon hosted PostgreSQL is the current cloud database.

## Context

The application needs somewhere to persist gift lists, wishlists, user preferences, and gift history. The backend started by scaffolding this integration with PostgreSQL locally: the Open Liberty configuration enables JDBC, defines the `jdbc/giftapp` data source, and the current database test reads from a `users` table.

The next step was to migrate this PostgreSQL-based setup to a cloud-hosted PostgreSQL-compatible service without requiring a database technology rewrite. The migration preserves the relational schema and SQL behavior while allowing the backend to switch connection details through deployment configuration and secrets.

The selected service must be free for this student project for its expected lifetime, work with Open Liberty/JDBC, support TLS and environment-managed credentials, preserve data across restarts, and support the application's security and audit requirements.

## Options considered

The options below are the best fits for migrating the PostgreSQL work already started. Free-tier terms change, so pricing, quotas, eligibility, and service availability must be checked again when the team makes the decision.

### Neon free PostgreSQL

- **Fit:** Strong. Neon provides hosted PostgreSQL, so the existing JDBC data source, SQL, and relational schema can remain substantially the same.
- **Advantages:** PostgreSQL compatibility, SSL connections, a serverless workflow, and a free tier appropriate for a small student project or development deployment.
- **Risks:** Free projects may scale to zero or suspend when inactive; storage, compute, connection, and usage quotas must be checked. The team must verify that the free plan provides the persistence and availability needed for the project period.
- **Migration work:** Create a database, run the existing schema against it, update the JDBC host/database/user settings, and store the password and connection values as deployment secrets.

### Supabase free PostgreSQL

- **Fit:** Strong. Supabase projects use PostgreSQL and can be accessed from Open Liberty through a PostgreSQL JDBC connection.
- **Advantages:** Hosted PostgreSQL with a dashboard, SQL tools, authentication-related services if ever needed, and a free tier commonly used for small projects.
- **Risks:** Free projects may pause after inactivity and have limits on database size, bandwidth, connections, backups, and retention. Supabase features beyond PostgreSQL could create provider coupling if the backend starts depending on them.
- **Migration work:** Similar to Neon: provision the database, apply the schema, configure SSL/JDBC, migrate any seed data, and keep credentials out of source control.

### Student-credit or free-tier PostgreSQL on a cloud provider

- **Fit:** Potentially strong if the service is genuinely PostgreSQL and the credits last through the project. DigitalOcean and Azure are already mentioned elsewhere in the deployment discussion because of student benefits.
- **Advantages:** A conventional managed PostgreSQL service may offer predictable networking, backups, and connection behavior, and could be closer to a future production setup.
- **Risks:** Student credits are temporary rather than permanently free. A credit expiration, minimum spend, verification requirement, or unexpected usage could interrupt the database. Managed service pricing and free allowances vary by region and account.
- **Migration work:** Usually low because the target remains PostgreSQL, but the team must plan for provider-specific networking, firewall rules, SSL, backups, and eventual migration away from the provider.

### Self-hosted PostgreSQL on a free VM

- **Fit:** Technically strong and fully compatible with the current PostgreSQL work.
- **Advantages:** PostgreSQL is open source, the team controls the version and configuration, and an eligible free VM such as an Oracle Cloud Always Free instance could avoid managed-database fees.
- **Risks:** The team becomes responsible for patching, hardening, TLS, backups, monitoring, disk failures, upgrades, firewall rules, and recovery. Free VM availability and account limits are not guaranteed.
- **Migration work:** Install PostgreSQL, restore a schema/data dump, configure secure network access for Open Liberty, and create an operational backup and recovery process.

### MongoDB Atlas

- **Fit:** Weak for the immediate migration. It may be free or available through a student credit, but it is a document database rather than PostgreSQL.
- **Advantages:** A free student allocation may be useful for experimentation, and its document model could fit some future data shapes.
- **Risks:** Moving now would require changing the relational schema, SQL/JDBC approach, persistence code, tests, and possibly the data model. It should not be selected solely because a credit is available.
- **Recommendation:** Keep as a separately evaluated alternative only if Requirements and Full Stack decide that a document model is preferable; it is not the lowest-risk cloud migration from the current work.

The local PostgreSQL setup is useful for scaffolding and development, but it does not settle the cloud decision. Candidates need to be evaluated against our actual data model and the SVT requirement to validate an end-to-end flow (front end through REST layer to database and back), including authentication, audit logging, persistence across restarts, TLS, backups, and the provider's free-tier constraints.

## Decision

Use **Neon hosted PostgreSQL** as the cloud database for the project.

The Open Liberty `jdbc/giftapp` data source now targets Neon's PostgreSQL pooler over SSL. The database password is supplied through the `POSTGRES_PASSWORD` environment variable rather than committed to source control.

### Rationale

- **Compatible migration from local scaffolding:** Neon is PostgreSQL, so the existing relational schema, SQL, PostgreSQL JDBC driver, and Open Liberty data source configuration continue to work without a database-technology rewrite.
- **Low operational overhead:** Neon provides the hosted PostgreSQL service, avoiding the patching, disk management, backup operations, and availability work required by self-hosting PostgreSQL on a VM.
- **Fits the student-project budget:** Neon's free tier makes a small development/course deployment possible without requiring the team to operate paid infrastructure. Usage and quota limits must be monitored throughout the project.
- **Secure connection model:** Neon supports encrypted PostgreSQL connections. The backend configuration uses `sslmode="require"`, and the database password remains an environment-managed secret.
- **Keeps the architecture decoupled:** The frontend continues to call Open Liberty over REST; only the backend database connection changes. This supports the planned future deployment of the backend without coupling browser code to database credentials or provider details.

The team should confirm the Neon free tier, project activity/suspension behavior, storage and compute quotas, connection limits, backup/recovery expectations, and export path before final delivery. Revisit this ADR if those limits no longer fit the project's needs.

## Consequences

The local PostgreSQL setup remains useful for development and the Neon migration preserves its JDBC/data-source model. The hosted service adds provider-specific responsibilities: protect credentials, enforce TLS, monitor connection and free-tier quotas, document schema migrations, and maintain a backup/export and recovery plan. A future provider change should not force frontend changes because the frontend communicates with the backend through REST.

See also: [Decisions](Decisions), [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline)
