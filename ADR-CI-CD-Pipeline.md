# ADR: CI/CD Pipeline

Parent page: [Decisions](Decisions)

**Status:** Proposed. No decision yet.

## Context

We need automated build, test, and deploy for feature branches. Nothing is wired up yet, and `.github/workflows/` is intentionally empty in the meantime.

This decision affects both QA (how tests get run) and Full Stack (how builds/deploys work), so it needs sign-off from both teams together. It shouldn't be picked unilaterally by whichever team gets to it first.

## Options considered

Full write-up of free and open-source tooling options: [SVT CI CD Flow with GitOps (Student & Free Tier Alternative)](SVT-CI-CD-Flow-with-GitOps-(Student-%26-Free-Tier-Alternative)).

That page is a **list of ideas for what's available at no cost**, based on the SVT/GitOps architecture covered in class, not a recommendation or decision. It covers candidates for source control (already GitHub), CI server (GitHub Actions or Jenkins), artifact registry (GitHub Packages), load testing (JMeter), browser testing (BrowserStack via Student Pack), a database option, GitOps agent (Argo CD), and a deployment target.

Frontend-specific input for this discussion: [Frontend CI Proposal](Frontend-CI-Proposal) — Storybook build + accessibility check + Chromatic visual regression, ready to wire in once this ADR is decided.

The frontend proposal includes a Chromatic cost and capability analysis. In particular, Chromatic's current free plan is listed as having 5,000 billed snapshots per month with no credit card required, but the team must confirm whether live versioned Storybook hosting is included for the account. Visual regression testing and per-PR live Storybook hosting are separate requirements: GitHub Pages can provide the shared Storybook for `main`, while a preview host such as Netlify may be needed for stable branch-specific URLs.

## Decision

Not yet made. QA and Full Stack should record the decision here once it's settled, along with the reasoning.

## Consequences

TBD once a decision is made.

See also: [Decisions](Decisions), [ADR: Deployment Target](ADR-Deployment-Target), [ADR: Database](ADR-Database)
