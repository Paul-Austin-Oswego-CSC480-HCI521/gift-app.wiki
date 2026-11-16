# Frontend CI Proposal

Parent page: [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline)

**Status:** Proposal / input to the joint QA + Full Stack CI/CD discussion. Not a decision, and does not authorize adding anything to `.github/workflows/` on its own — see [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline) and [.github/workflows/README.md](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/workflows/README.md) for why that needs sign-off from both teams first.

## What this is

Frontend (`/frontend/`) has local tooling — Storybook, an accessibility test runner, and Happo visual/accessibility regression testing — wired into GitHub Actions. This page describes the frontend portion of the pipeline as input to the larger QA + Full Stack decision, alongside QA's own SVT/backend testing needs — see [SVT CI CD Flow with GitOps](SVT-CI-CD-Flow-with-GitOps-(Student-%26-Free-Tier-Alternative)).

## Proposed checks

The `frontend-checks.yml` workflow runs on pull requests targeting `main` or `develop`.

1. `npm ci` — clean install from the lockfile.
2. `npm run build-storybook` — sanity build; fails if a story is broken.
3. `npm run test:a11y` — runs every story headlessly and checks it renders and passes accessibility checks (axe-core via the Storybook a11y addon).
4. Happo visual and accessibility regression testing — runs against the Storybook integration and needs `HAPPO_API_KEY` and `HAPPO_API_SECRET` stored as repository secrets.
5. **E2E with Playwright** — installs Chromium and runs `npm run test:e2e` against the mocked frontend API. Playwright captures a trace on the first retry. The job uploads `frontend/playwright-report/` as the `playwright-report` artifact for 7 days; download it and open `index.html` to inspect results and available traces. See [E2E Testing with Playwright](E2E-Testing-with-Playwright) for writing tests and viewing reports.

The first three work locally today, and Happo is now wired into `.github/workflows/happo.yml`. The workflow runs on pushes to `main` and pull requests targeting `main`. The repository's current implementation uses GitHub Actions, but the repository-wide CI/CD decision remains open pending QA and Full Stack review.

## Visual regression: Chromatic vs. Happo

Both tools take Storybook's existing build and turn it into a snapshot-based visual (and, for Happo, accessibility) diff review, with no new testing concepts required beyond "view the story diff, accept or deny." Free-tier terms turned out to be effectively tied:

| | Chromatic (free) | Happo (free) |
| --- | --- | --- |
| Snapshots/month | 5,000 | 5,000 |
| Credit card required | No | No |
| Time limit | No | No |
| Accessibility testing | Separate (Storybook a11y addon, not part of Chromatic itself) | Bundled into the same plan |
| Browser coverage (free tier) | Chrome only (multi-browser is a paid feature) | Chrome only |

### Pros shared by both

- Purpose-built for Storybook visual regression review, with a review UI for comparing changes between builds.
- Git and CI integrations, so a PR workflow can publish a build for review without requiring the backend or database to be running.
- Review workflow is entirely visual (accept/deny a diff) — doesn't require git, TDD, or component internals knowledge to participate, which matters given most of the team is new to all three.

### Cons and questions shared by both

- Both free plans have a monthly billed-snapshot limit; exceeding it could stop or restrict visual testing, so usage should be monitored as story count and PR volume grow.
- Both are external hosted services — account ownership, repository privacy, data retention, and free-tier terms changing over time are all things to keep an eye on.
- Neither replaces a shared production Storybook deployment. GitHub Pages can keep hosting the main branch's Storybook, while a separate preview host such as Netlify may be needed for reliable per-PR URLs.
- A project token must be stored as a GitHub repository secret and managed by an authorized repository administrator, regardless of which tool is picked.

### Team preference: Happo

The frontend team's stated preference is **Happo**, on ease-of-use grounds rather than cost (the free tiers are a wash): Happo's reviewer UI was found more approachable for people with zero prior experience with components or visual regression testing, whereas Chromatic's interface was seen as more confusing to newcomers. Given most of the team is starting from zero on components and TDD, lowering the learning curve for the *review* step outweighs Chromatic's head start of already being scaffolded in `package.json` (a one-time swap, not a recurring cost). Happo is now the implemented frontend option, subject to QA's review of the complete pipeline.

### Suggested evaluation

Continue evaluating Happo for visual (and accessibility) regression review against the team's free-tier, repository-access, and reporting needs. Keep GitHub Pages for the shared Storybook built from `main`. If every pull request must receive a stable live Storybook URL, evaluate Netlify Deploy Previews or another preview host separately rather than assuming Happo provides that feature.

## Open questions for the joint QA/Full Stack discussion

- **Blocking or advisory?** Should these be required status checks before merge, or informational for now? [Branching and Pull Requests](Branching-and-Pull-Requests) notes that "require branches up to date" isn't enabled yet specifically because there are no status checks at all yet — adding any changes that.
- **Secret ownership:** who manages the visual regression tool's project-token repo secret (the GitHub admin, presumably, but confirm)?
- **Composition with QA's pipeline:** how does this fit alongside whatever QA lands on for backend/SVT testing, so we end up with one coherent pipeline instead of two uncoordinated ones?
- **Trigger scope:** run on every PR touching `frontend/**` only, or something broader/narrower? Ties into the [CODEOWNERS](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/CODEOWNERS) note about eventually triggering frontend review off changed visual snapshots.

## Non-goal

This page does not decide the repository-wide CI/CD policy. Adding or changing required checks under `.github/workflows/` still needs QA and Full Stack agreement, per the CI/CD ADR.

See also: [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline), [Team-Front-End](Team-Front-End), [Team-QA](Team-QA), `/frontend/docs/visual-regression-review.md` in the repo.
