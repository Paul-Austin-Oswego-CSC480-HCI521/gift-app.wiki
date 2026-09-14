# Decisions

Parent page for our [Architecture Decision Records](https://adr.github.io/) (ADRs). An ADR is a short document that records a decision we need to make, the options we considered, and the reasoning, so future teammates (and future us) can see why we ended up where we did. See [adr.github.io](https://adr.github.io/) for more background on the format if you're new to it.

ADRs are numbered in creation order. They are grouped below by their current status; a proposed ADR records an open decision, while a decided ADR records the current choice and its reasoning.

## Decided ADRs

- [ADR-001: Frontend Framework](ADR-Frontend-Framework) — Decided 2026-09-04
- [ADR-003: Database](ADR-Database) — Decided 2026-09-14; Neon hosted PostgreSQL

## Proposed ADRs

- [ADR-002: CI/CD Pipeline](ADR-CI-CD-Pipeline) — Repository-wide policy remains open; interim Storybook automation exists
- [ADR-004: Deployment Target](ADR-Deployment-Target) — Interim static hosting exists; long-term full-stack target remains open
- [ADR-005: App Name](ADR-App-Name) — Open

## How to use this section

When a decision gets made, update the relevant ADR's Status and Decision fields and move it to the decided section rather than deleting the page. Keeping the discarded options and the reasoning visible is the point of an ADR. For a new decision, assign the next sequential ADR number, add it to the appropriate status section, and use the same template (Status, Context, Options Considered, Decision, Consequences).

See also: [About](About)
