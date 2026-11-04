# Decisions

Parent page for our [Architecture Decision Records](https://adr.github.io/) (ADRs). An ADR is a short document that records a decision we need to make, the options we considered, and the reasoning, so future teammates (and future us) can see why we ended up where we did. See [adr.github.io](https://adr.github.io/) for more background on the format if you're new to it.

ADRs are numbered in creation order. They are grouped below by their current status; a proposed ADR records an open decision, while a decided ADR records the current choice and its reasoning. The repository may contain short implementation references, but this page is the canonical index for shared architectural decisions.

## Decided ADRs

- [ADR-001: Frontend Framework](ADR-Frontend-Framework) — Decided 2026-09-04
- [ADR-002: CI/CD Pipeline](ADR-CI-CD-Pipeline) — Decided; GitHub Actions, in use since 2026-09-14
- [ADR-003: Database](ADR-Database) — Decided 2026-09-14; Neon hosted PostgreSQL
- [ADR-004: Deployment Target](ADR-Deployment-Target) — Decided (deployed 2026-10-20); Netlify frontend, Render backend (Docker), Neon database, Storybook on GitHub Pages
- [ADR-006: Testing Ownership](ADR-Testing-Ownership) — Decided 2026-09-25; Front-End owns visual regression & component tests, Back-End owns API/DB tests, QA owns user workflows/regression/load-stress/SVT, Playwright standardized for E2E
- [ADR-007: Frontend Role Delegation](ADR-Frontend-Role-Delegation) — Accepted, in effect as of Sprint 3

## Proposed ADRs

- [ADR-005: App Name](ADR-App-Name) — Repo renamed to `gift-app` as a working name; final product name still open

## Decision Gaps To Triage

These topics are already shaping implementation or team policy, but do not yet have a dedicated
decision record or a clearly named canonical policy page. Create an ADR when the team needs to
choose among alternatives; use a guide when the choice is already settled and only the procedure
needs documenting.

- **Authentication and JWT lifecycle:** token issuance, storage, refresh/expiry, validation, and logout responsibilities.
- **Frontend/backend API contract:** resource schemas, error responses, versioning, and ownership of contract changes.
- **Database deployment topology:** application/database environments, migrations, backups, and operational ownership beyond the provider choice in ADR-003.
- **CI/CD required checks:** which Actions workflows (backend/frontend tests, Storybook, Happo, and eventually Playwright) should be blocking merge gates. Actions is the selected CI/CD platform, but the branch rulesets currently name no required status checks. (Testing *ownership* by team and layer is now settled — see ADR-006.)
- **Production hosting operations:** the deployment target is decided in ADR-004; still open are a backup owner for the Render account, whether Netlify Deploy Preview origins should be allowed by CORS, and how to handle Render cold starts.
- **Usability analytics governance:** consent, masking, retention, access, and acceptable use for Microsoft Clarity recordings and heatmaps.

Do not mark these as decisions until the team has recorded the options considered, the responsible
owners, and the consequences of the choice.

## How to use this section

When a decision gets made, update the relevant ADR's Status and Decision fields and move it to the decided section rather than deleting the page. Keeping the discarded options and the reasoning visible is the point of an ADR. For a new decision, assign the next sequential ADR number, add it to the appropriate status section, and use the same template (Status, Context, Options Considered, Decision, Consequences).

See also: [About](About)
