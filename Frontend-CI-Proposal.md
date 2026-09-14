# Frontend CI Proposal

Parent page: [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline)

**Status:** Proposal / input to the joint QA + Full Stack CI/CD discussion. Not a decision, and does not authorize adding anything to `.github/workflows/` on its own — see [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline) and [.github/workflows/README.md](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/OZ-CSC-480-HCI-521-Fall-2026-Public/blob/main/.github/workflows/README.md) for why that needs sign-off from both teams first.

## What this is

Frontend (`/frontend/`) now has local tooling — Storybook, an accessibility test runner, and Chromatic for visual regression — that's ready to be wired into CI whenever QA and Full Stack agree on a CI/CD approach. This page proposes what that could look like for the frontend specifically, as one input into that larger decision (alongside QA's own SVT/backend testing needs — see [SVT CI CD Flow with GitOps](SVT-CI-CD-Flow-with-GitOps-(Student-%26-Free-Tier-Alternative))).

## Proposed checks, on a PR touching `frontend/**`

1. `npm ci` — clean install from the lockfile.
2. `npm run build-storybook` — sanity build; fails if a story is broken.
3. `npm run test:a11y` — runs every story headlessly and checks it renders and passes accessibility checks (axe-core via the Storybook a11y addon).
4. `npm run chromatic` — publishes the build to Chromatic for visual regression review; needs a `CHROMATIC_PROJECT_TOKEN` repo secret.

All four already work locally today (verified as part of the `/frontend/` scaffold) — this is "wrap the existing scripts in a workflow," not new tooling to build.

## Chromatic: pros and cons

Chromatic is a strong candidate for visual regression and accessibility review, but its testing service and live Storybook hosting should be evaluated separately.

### Pros

- Purpose-built for Storybook visual regression review, with a review UI for comparing changes between builds.
- Supports accessibility testing alongside visual testing.
- Provides Git and CI integrations, so a PR workflow can publish a build for review without requiring the backend or database to be running.
- Unlimited projects, collaborators, and parallel test runs are listed on the current free plan.
- The current public pricing page lists 5,000 billed snapshots per month on the free plan and says no credit card is required. That may be enough for this small student project, but usage should be monitored as the number of stories and PR builds grows.

### Cons and questions

- The free plan has a monthly billed-snapshot limit. Exceeding it could stop or restrict visual testing, so the team should confirm the behavior and whether paid overages are enabled before relying on it in required checks.
- Chromatic's live, versioned Storybook hosting is not clearly included in the free plan's public feature table. Confirm the account's exact plan before treating Chromatic as the provider for branch-specific live Storybook URLs.
- A Chromatic token must be stored as a GitHub repository secret and managed by an authorized repository administrator.
- Chromatic is an external hosted service, so the team should consider account ownership, repository privacy, data retention, and what happens if the free-tier terms change.
- Chromatic does not replace a shared production Storybook deployment. GitHub Pages can host the main branch's Storybook, while a separate preview host such as Netlify may be needed for reliable per-PR URLs.

### Suggested evaluation

Use Chromatic for visual and accessibility regression results if the free-tier limits and repository access meet the team's needs. Keep GitHub Pages for the shared Storybook built from `main`. If every pull request must receive a stable live Storybook URL, evaluate Netlify Deploy Previews or another preview host separately rather than assuming that Chromatic's free plan provides that feature.

## Open questions for the joint QA/Full Stack discussion

- **Blocking or advisory?** Should these be required status checks before merge, or informational for now? [Branching and Pull Requests](Branching-and-Pull-Requests) notes that "require branches up to date" isn't enabled yet specifically because there are no status checks at all yet — adding any changes that.
- **Secret ownership:** who manages the `CHROMATIC_PROJECT_TOKEN` repo secret (the GitHub admin, presumably, but confirm)?
- **Composition with QA's pipeline:** how does this fit alongside whatever QA lands on for backend/SVT testing, so we end up with one coherent pipeline instead of two uncoordinated ones?
- **Trigger scope:** run on every PR touching `frontend/**` only, or something broader/narrower? Ties into the [CODEOWNERS](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/OZ-CSC-480-HCI-521-Fall-2026-Public/blob/main/.github/CODEOWNERS) note about eventually triggering frontend review off changed visual snapshots.

## Non-goal

This page does not decide the repository-wide CI/CD policy. Adding or changing required checks under `.github/workflows/` still needs QA and Full Stack agreement, per the CI/CD ADR.

See also: [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline), [Team-Front-End](Team-Front-End), [Team-QA](Team-QA), `/frontend/docs/visual-regression-review.md` in the repo.
