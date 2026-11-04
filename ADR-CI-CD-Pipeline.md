# ADR-002: CI/CD Pipeline

Parent page: [Decisions](Decisions)

**Status:** Decided. GitHub Actions has been in use since 2026-09-14 (first workflow added) and is the repository-wide CI/CD platform.

## Context

The project needs automated build, test, and deploy workflows for feature branches. GitHub Actions is already running backend and frontend checks, as well as Storybook and Happo automation.

This decision affects both QA (how tests get run) and Full Stack (how builds/deploys work). Both teams should revisit it together if project requirements or platform capabilities change.

## Options considered

Full write-up of free and open-source tooling options: [SVT CI CD Flow with GitOps (Student & Free Tier Alternative)](SVT-CI-CD-Flow-with-GitOps-(Student-%26-Free-Tier-Alternative)).

That page is a **list of ideas for what's available at no cost**, based on the SVT/GitOps architecture covered in class, not a recommendation or decision. It covers candidates for source control (already GitHub), CI server (GitHub Actions or Jenkins), artifact registry (GitHub Packages), load testing (JMeter), browser testing (BrowserStack via Student Pack), a database option, GitOps agent (Argo CD), and a deployment target.

Frontend-specific input considered for this decision: [Frontend CI Proposal](Frontend-CI-Proposal) — Storybook build + accessibility check + a visual regression review step.

The frontend proposal includes a Chromatic vs. Happo cost and capability comparison. Both free plans came out effectively tied (5,000 billed snapshots per month, no credit card required), so the frontend team's stated preference is Happo, on ease-of-use grounds for a team with no prior component/visual-regression experience — see the proposal for the full comparison. The team must still confirm whether live versioned Storybook hosting is included for the chosen account. Visual regression testing and per-PR live Storybook hosting are separate requirements.

Happo is wired into the repository's Storybook workflow as the current implementation for visual and accessibility regression testing. The workflow runs in GitHub Actions and uses the `HAPPO_API_KEY` and `HAPPO_API_SECRET` repository secrets.

## Current setup

GitHub Actions runs four workflows in this repository today, all under `.github/workflows/`:

- [`unit-testing.yml`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/workflows/unit-testing.yml) — runs the backend tests (`./mvnw test`, Java 21) on every push and pull request.
- [`frontend-checks.yml`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/workflows/frontend-checks.yml) — on pull requests targeting `main` or `develop`, runs four frontend jobs: Carbon lint (`npm run lint:carbon`), unit tests (`npm run test:unit`), Storybook tests (`npm run test:storybook`), and a production build (`npm run build`).
- [`storybook-pages.yml`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/workflows/storybook-pages.yml) — triggered by pushes to `feature/ui-start` or `main`, or a manual run. Installs the frontend dependencies, runs `npm run build-storybook`, and deploys `frontend/storybook-static` to GitHub Pages with the official Pages actions.
- [`happo.yml`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/workflows/happo.yml) — triggered by pushes to `main` and by pull requests targeting `main` or `develop`. Installs the frontend dependencies and runs Happo visual/accessibility regression against the Storybook build, authenticating with the `HAPPO_API_KEY` and `HAPPO_API_SECRET` repository secrets. It is temporarily set to `continue-on-error` because the Happo screenshot quota is exhausted until November 18, 2026.

When Happo fails, check the job output to determine why; do not assume every failure is quota-related. While the quota is exhausted, a confirmed quota failure may be ignored temporarily, but reviewers should be especially diligent about reviewing the Storybook changes manually. Investigate and address failures with other causes.

See [GitHub Actions Guide](GitHub-Actions-Guide) for a beginner-friendly walkthrough of what GitHub Actions is, how to read a check's status on a PR, and how to re-run a failed job — this ADR stays focused on the decision and rationale, not day-to-day usage.

GitHub Actions is the selected CI/CD platform; this does not require GitHub Pages to be the permanent hosting provider. GitHub Pages provides one shared published site for the repository, so it does not automatically provide an isolated, stable Storybook URL for every pull request. We may move or supplement it with a provider such as Netlify if per-PR previews become a requirement, or if the team's cost, privacy, workflow, or hosting needs change. See the [Storybook Guide](Storybook-Guide) for setup and operating details.

## Decision rationale

The project will use **GitHub Actions** for repository CI/CD. Keeping CI/CD with GitHub reduces the number of platforms contributors need to sign into and removes an external connection for the GitHub administrator to configure and maintain. The existing workflows demonstrate its use for backend tests, frontend checks, Storybook hosting, and Happo visual/accessibility testing.

## Decision

Use **GitHub Actions** as the repository-wide CI/CD platform for build, test, and deployment automation. Continue to assess required status checks, test execution time, secrets and permissions, artifacts and reporting, deployment needs, and platform limitations as the pipeline evolves. If Actions proves insufficient, the project may migrate to another CI/CD platform; document the specific need that triggers a change.

## Consequences

The current setup provides backend and frontend checks, a shared Storybook deployment, and Happo visual/accessibility checks with minimal infrastructure, but it has no automatic per-PR hosting isolation. Actions workflows run on pull requests, but the branch rulesets do not currently name any status checks as required; deciding which checks should block merges remains open (see [Branching and Pull Requests](Branching-and-Pull-Requests)). Re-evaluate the hosting provider if per-PR previews become necessary. Reconsider the CI/CD platform only if GitHub Actions no longer meets the project's requirements, accounting for cost, repository privacy, required secrets, ownership, test coverage, and operational needs.

See also: [Decisions](Decisions), [ADR: Deployment Target](ADR-Deployment-Target), [ADR: Database](ADR-Database)
