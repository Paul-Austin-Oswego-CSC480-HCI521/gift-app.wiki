# ADR-002: CI/CD Pipeline

Parent page: [Decisions](Decisions)

**Status:** Proposed. No decision yet.

## Context

We need automated build, test, and deploy for feature branches. Some frontend deployment automation is now wired up, while the broader CI/CD approach remains under discussion.

This decision affects both QA (how tests get run) and Full Stack (how builds/deploys work), so it needs sign-off from both teams together. It shouldn't be picked unilaterally by whichever team gets to it first.

## Options considered

Full write-up of free and open-source tooling options: [SVT CI CD Flow with GitOps (Student & Free Tier Alternative)](SVT-CI-CD-Flow-with-GitOps-(Student-%26-Free-Tier-Alternative)).

That page is a **list of ideas for what's available at no cost**, based on the SVT/GitOps architecture covered in class, not a recommendation or decision. It covers candidates for source control (already GitHub), CI server (GitHub Actions or Jenkins), artifact registry (GitHub Packages), load testing (JMeter), browser testing (BrowserStack via Student Pack), a database option, GitOps agent (Argo CD), and a deployment target.

Frontend-specific input for this discussion: [Frontend CI Proposal](Frontend-CI-Proposal) — Storybook build + accessibility check + a visual regression review step, ready to wire in once this ADR is decided.

The frontend proposal includes a Chromatic vs. Happo cost and capability comparison. Both free plans came out effectively tied (5,000 billed snapshots per month, no credit card required), so the frontend team's stated preference is Happo, on ease-of-use grounds for a team with no prior component/visual-regression experience — see the proposal for the full comparison. The team must still confirm whether live versioned Storybook hosting is included for the chosen account. Visual regression testing and per-PR live Storybook hosting are separate requirements.

Happo is now wired into the repository's Storybook workflow as the current implementation for visual and accessibility regression testing. The workflow runs in GitHub Actions and uses the `HAPPO_API_KEY` and `HAPPO_API_SECRET` repository secrets. This implementation should be treated as an evaluation of the frontend portion of the pipeline, not as a unilateral choice for the repository-wide CI/CD architecture.

## Current interim setup

GitHub Actions runs four workflows in this repository today, all under `.github/workflows/`:

- [`unit-testing.yml`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/workflows/unit-testing.yml) — runs the backend tests (`./mvnw test`, Java 21) on every push and pull request.
- [`frontend-checks.yml`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/workflows/frontend-checks.yml) — on pull requests targeting `main` or `develop`, runs four frontend jobs: Carbon lint (`npm run lint:carbon`), unit tests (`npm run test:unit`), Storybook tests (`npm run test:storybook`), and a production build (`npm run build`).
- [`storybook-pages.yml`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/workflows/storybook-pages.yml) — triggered by pushes to `feature/ui-start` or `main`, or a manual run. Installs the frontend dependencies, runs `npm run build-storybook`, and deploys `frontend/storybook-static` to GitHub Pages with the official Pages actions.
- [`happo.yml`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/workflows/happo.yml) — triggered by pushes to `main` and by pull requests targeting `main` or `develop`. Installs the frontend dependencies and runs Happo visual/accessibility regression against the Storybook build, authenticating with the `HAPPO_API_KEY` and `HAPPO_API_SECRET` repository secrets. It is currently set to `continue-on-error` because the Happo screenshot quota is exhausted until 11/18, so it does not block merges until that is removed.

See [GitHub Actions Guide](GitHub-Actions-Guide) for a beginner-friendly walkthrough of what GitHub Actions is, how to read a check's status on a PR, and how to re-run a failed job — this ADR stays focused on the decision and rationale, not day-to-day usage.

This is an interim implementation, not a final hosting decision. GitHub Pages provides one shared published site for the repository, so it does not automatically provide an isolated, stable Storybook URL for every pull request. We may move or supplement it with a provider such as Netlify if per-PR previews become a requirement, or if the team's cost, privacy, workflow, or hosting needs change. See the [Storybook Guide](Storybook-Guide) for setup and operating details.

## Working preference for CI/CD

Our current working preference is to use **GitHub Actions** for CI/CD when it meets the project's QA, Full Stack, security, reporting, hosting, and operational needs. Keeping CI/CD with GitHub would reduce the number of platforms contributors need to sign into and remove one external connection for the GitHub administrator to configure and maintain. The current Happo and GitHub Pages workflows demonstrate that approach for the frontend.

This is a preference, not the final decision. QA should make the final recommendation after considering the full system-verification and backend pipeline, required status checks, test execution time, secrets and permissions, artifacts and reporting, deployment needs, and any platform limitations. If GitHub Actions proves insufficient, the project can migrate to another CI/CD platform without changing the application itself; the decision should document the specific need that triggered the migration.

## Decision

Not yet made for the repository-wide CI/CD architecture. GitHub Actions is the current working preference and hosts the existing Storybook, Happo, and related automation, but QA and Full Stack should record the long-term decision here once the complete pipeline is evaluated and settled.

## Consequences

The current setup gives the team a shared Storybook deployment and Happo visual/accessibility checks with minimal infrastructure, but it has no automatic per-PR hosting isolation. Future changes should re-evaluate GitHub Actions and GitHub Pages against alternatives such as Netlify Deploy Previews and other CI/CD providers, including free-tier limits, repository privacy, required secrets, ownership, test coverage, and operational needs.

See also: [Decisions](Decisions), [ADR: Deployment Target](ADR-Deployment-Target), [ADR: Database](ADR-Database)
