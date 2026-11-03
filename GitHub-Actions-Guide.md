# GitHub Actions Guide

Parent page: [About](About)

A beginner-friendly introduction to GitHub Actions: what it is, how it's used in this repo today, and how to read its results on a pull request. No coding experience assumed.

## What GitHub Actions is

[GitHub Actions](https://docs.github.com/en/actions) is GitHub's built-in automation runner: it can build, test, and deploy code automatically whenever something happens in the repo (a push, a pull request, a manual trigger). The team's [working preference](ADR-CI-CD-Pipeline) is to use GitHub Actions for CI/CD where it meets the project's needs, so contributors don't have to sign into a separate platform. This is a working preference, not yet the final repository-wide CI/CD decision — see [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline) for the open questions.

A **workflow** is one automated job, defined in a YAML file under `.github/workflows/` in the repo. Each workflow says what triggers it (a push to a branch, a pull request, etc.) and what steps to run.

## The workflows currently running in this repo

As of today there are four workflows wired up:

### `unit-testing.yml` — Backend unit tests

- **Triggers:** every push and every pull request.
- **What it does:** sets up Java 21 and runs `./mvnw test`.

### `frontend-checks.yml` — Frontend checks

- **Triggers:** any pull request targeting `main` or `develop`.
- **What it does:** runs four jobs in `frontend/`: Carbon-first lint (`npm run lint:carbon`), unit tests (`npm run test:unit`), Storybook tests (`npm run test:storybook`), and a production build (`npm run build`).

### `storybook-pages.yml` — Deploy Storybook to GitHub Pages

- **Triggers:** a push to `feature/ui-start` or `main`, or a manual run.
- **What it does:** installs the frontend's dependencies, runs `npm run build-storybook`, and publishes the result to GitHub Pages. See [Storybook Guide](Storybook-Guide) for what Storybook itself is and does.

### `happo.yml` — Happo visual/accessibility regression

- **Triggers:** a push to `main`, or any pull request targeting `main` or `develop`.
- **What it does:** installs the frontend's dependencies and runs Happo against the Storybook build to catch visual and accessibility regressions. See [Frontend CI Proposal](Frontend-CI-Proposal) and [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline) for why Happo was chosen. This workflow needs two repository secrets, `HAPPO_API_KEY` and `HAPPO_API_SECRET`, to authenticate with Happo's service. It is currently non-blocking (`continue-on-error`) because the Happo screenshot quota is exhausted until 11/18.

## Watching a run and reading results

- **Actions tab:** on the [repo](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app), click **Actions** to see every workflow run, past and in progress, with pass/fail status. Click into any run to see its steps and logs.
- **On a pull request:** scroll to the **Checks** section near the bottom of the **Conversation** tab (or open the **Checks** tab). Each workflow shows as a check with a green checkmark, red X, or yellow "in progress" dot. Click **Details** next to any check to jump straight to its logs.
- **Re-running a failed job:** from a run's page (via the Actions tab, or the Details link on a PR check), use the **Re-run jobs** button in the top right. This is useful if a failure looks like a flake (network hiccup, timeout) rather than a real problem with the code.

## Secrets and environment variables

Some workflows need a secret value to run (like Happo's API key/secret above). If you're adding or changing a workflow and it needs a new environment variable or secret, **don't put it directly in the workflow file** — tell Shauna Keating (the GitHub admin, see [Teams](Teams)), and she'll add it under the repo's **Settings → Secrets and variables → Actions**. The workflow then reads it via `${{ secrets.YOUR_SECRET_NAME }}`, and it never appears in logs or in the repo itself.

## For QA

- **Check results are part of reviewing a PR.** Before or alongside the manual review steps in [Reviewing Pull Requests](Reviewing-Pull-Requests), look at the PR's **Checks** section — a red Happo or Storybook check is worth understanding before you approve, even though these checks are currently informational rather than required to merge (see the open "blocking or advisory?" question in [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline)).
- **Where Playwright fits in eventually.** Per [ADR: Testing Ownership](ADR-Testing-Ownership), QA is standardizing on Playwright for end-to-end tests (see [Playwright for QA](Playwright-for-QA)). Playwright isn't wired into a GitHub Actions workflow yet — that's an open item under [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline) — but when it is, it will show up here the same way Happo does: as a check on every PR, with logs and a re-run button in the same places described above.
- **Required vs. advisory checks** is still an open decision (see [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline)) — right now, nothing in `.github/workflows/` blocks a merge on its own.

## Where to learn more

- [GitHub Actions documentation](https://docs.github.com/en/actions) — the official docs, if you want to go deeper than this page.
- [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline) — the decision record this guide supports; read that for the *why*, this page for the *how*.

See also: [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline), [Storybook Guide](Storybook-Guide), [Reviewing Pull Requests](Reviewing-Pull-Requests), [Team QA](Team-QA), [Playwright for QA](Playwright-for-QA)
