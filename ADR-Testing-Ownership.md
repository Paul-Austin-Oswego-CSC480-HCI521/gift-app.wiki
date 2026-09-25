# ADR-006: Testing Ownership

Parent page: [Decisions](Decisions)

**Status:** Decided (2026-09-25).

## Context

As the codebase grows past scaffolding, "QA owns testing" stopped being a useful enough answer — component-level tests, API/database tests, and full end-to-end user-workflow tests need different tools and different day-to-day owners, or they either overlap wastefully or fall through the cracks. The team needed to split testing responsibility by layer, pick a shared tool for the layer that crosses team boundaries (end-to-end), and settle where QA tracks its own work now that [GitHub Issues and Projects](GitHub-Issues-and-Projects) is in active use.

## Decision

### Ownership by layer

- **Front-End** owns visual regression and component unit tests. This is already implemented: Storybook stories plus Happo for visual/accessibility regression (see [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline) and [Frontend CI Proposal](Frontend-CI-Proposal)), and component-level unit tests with Vitest.
- **Back-End** owns API and database testing — exercising the JAX-RS/Open Liberty REST layer and the Neon-hosted PostgreSQL database (see [ADR: Database](ADR-Database)) directly, independent of the frontend.
- **QA** owns user workflows, regression runs, load/stress testing, and system verification (SVT) — the cross-cutting, end-to-end layer. This matches the SVT scope already described in [Team QA](Team-QA): validating a full flow (e.g. a token propagating from the front end through the JAX-RS backend to the database and back), plus JMeter-driven load/stress testing.

Each team keeps writing and running its own layer's tests day-to-day; QA's SVT role sits on top of, not instead of, Front-End and Back-End's own test suites.

### Tooling: Playwright for end-to-end tests

The team is standardizing on **[Playwright](https://playwright.dev/)** for end-to-end (E2E) tests, used alongside (not replacing) **Vitest** for frontend unit/component tests. Playwright drives a real browser through a full user workflow (login, through the REST API, to the database, and back), which is exactly the SVT end-to-end scenario QA is responsible for. See [Playwright for QA](Playwright-for-QA) for a beginner-friendly introduction, setup, and links to the official docs/tutorials, framed specifically around SVT usage. Wiring Playwright into CI (as a GitHub Actions job) is still open and tracked under [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline) — see [GitHub Actions Guide](GitHub-Actions-Guide) for where that would plug in.

### Workflow: QA on GitHub Projects

QA has completed its migration off Trello. All new QA tasks are now tracked on the QA-filtered view of the **Gift App F26 Project** board: [QA view](https://github.com/orgs/Paul-Austin-Oswego-CSC480-HCI521/projects/3/views/12). See [GitHub Issues and Projects](GitHub-Issues-and-Projects) for how the board and its views work generally.

## Consequences

- Front-End, Back-End, and QA can each build out their own layer's test suite without waiting on a shared decision, since ownership is now explicit.
- Playwright becomes a second frontend-adjacent test runner in the repo (alongside Vitest and the existing Storybook/Happo tooling); keep E2E specs and unit/component specs clearly separated so it's obvious which suite a given test belongs to.
- QA's historical Trello board is no longer the source of truth for new work — anyone still checking Trello for current QA tasks should switch to the GitHub Projects QA view linked above. Old/closed Trello cards can stay as an archive.
- Wiring Playwright (and any load/stress automation) into CI is a follow-up decision, not settled by this ADR — see [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline).

See also: [Decisions](Decisions), [Team QA](Team-QA), [Team Front-End](Team-Front-End), [Team Backend](Team-Backend), [Playwright for QA](Playwright-for-QA), [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline)
