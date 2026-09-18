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

## Current interim setup

Storybook is currently hosted on GitHub Pages by [`.github/workflows/storybook-pages.yml`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/workflows/storybook-pages.yml). GitHub Actions installs the frontend dependencies, runs `npm run build-storybook`, and deploys `frontend/storybook-static` with the official Pages actions. The workflow runs for pushes to `feature/ui-start` and `main`, and can also be started manually.

This is an interim implementation, not a final hosting decision. GitHub Pages provides one shared published site for the repository, so it does not automatically provide an isolated, stable Storybook URL for every pull request. We may move or supplement it with a provider such as Netlify if per-PR previews become a requirement, or if the team's cost, privacy, workflow, or hosting needs change. See the [Storybook Guide](Storybook-Guide) for setup and operating details.

## Decision

Not yet made for the repository-wide CI/CD architecture. The GitHub Pages Storybook workflow is the current working setup; QA and Full Stack should record the long-term decision here once it is settled, along with the reasoning and any change to the hosting provider.

## Consequences

The current setup gives the team a shared Storybook deployment with minimal infrastructure, but it has no automatic per-PR hosting isolation. Future changes should re-evaluate GitHub Pages against alternatives such as Netlify Deploy Previews and Chromatic hosting, including free-tier limits, repository privacy, required secrets, and ownership.

See also: [Decisions](Decisions), [ADR: Deployment Target](ADR-Deployment-Target), [ADR: Database](ADR-Database)
