# Branching and Pull Requests

`main` and `develop` are protected. Nobody pushes directly to either branch; changes land through pull requests. During a sprint, `develop` is the integration branch for finalized work and the staging point for release and demo. A release PR promotes `develop` to `main`.

> **New to branches and pull requests?** If you haven't worked in a shared git repo with a team before, start with GitHub's [Hello World guide](https://docs.github.com/en/get-started/using-github/hello-world). It's a short, hands-on walkthrough of creating a branch, making a commit, opening a pull request, and merging it, and you don't need to know how to code or use the command line to follow it. The rest of this page assumes you're comfortable with those basics. If you want more hands on practice, [Learning Git Branching](https://learngitbranching.js.org/) is also a good resource, based in the browser and set up kind of like a game.

## How the branches are protected

Protection is enforced with GitHub repository rulesets (Settings > Rulesets), rather than classic branch protection. Rulesets were chosen because they're the option that can, if we need it later, require review from multiple distinct CODEOWNERS groups on the same PR (see the gatekeeper note in [CODEOWNERS](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/CODEOWNERS) for why that gap currently isn't fully automatic).

Current rulesets:

- **`develop`** — PR required with at least 1 approving review; force pushes and deletion are blocked; squash merging is the only allowed merge method. Code Owner approval and required status checks are not configured.
- **`main`** — PR required with at least 1 approving review and Code Owner approval; force pushes and deletion are blocked; merge commits are the only allowed merge method. The ruleset currently names no required status checks.

GitHub Actions workflows do run on pull requests, but their results are not currently configured as required merge checks. In particular, a Happo failure should be investigated rather than automatically ignored; see the [CI/CD Pipeline ADR](ADR-CI-CD-Pipeline) for the temporary quota exception and review guidance. Revisit which checks should block merges as the pipeline evolves.

The GitHub admin can adjust these under Settings > Rulesets.

## Branching

- A branch is a separate line of work that starts from its parent branch, so you can make changes without affecting anyone else until you're ready. If that's a new concept, GitHub's [About branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches) page explains it well, and the [Git and GitHub learning resources](https://docs.github.com/en/get-started/start-your-journey/git-and-github-learning-resources) page rounds up other beginner-friendly material if you want more.
- Create a feature branch off `develop` for each unit of sprint work. Name it `<type>/<short-description>`, using the same type prefixes as our Conventional Commits below (`feat/`, `fix/`, `docs/`, `test/`, `refactor/`, `chore/`), e.g. `feat/backend-setup` or `fix/jwt-expiry-check`. Keep the description lowercase, hyphenated, and specific to what the branch contains. If a branch maps to a tracked issue, `issue-###-short-description` also works. Don't prefix with your name or initials — git tracks authorship through commits and the PR. Background: [Git Branch Naming Conventions: Best Practices](https://phoenixnap.com/kb/git-branch-name-convention), [Best practices for naming Git branches](https://graphite.com/guides/git-branch-naming-conventions).
- Open sprint-work PRs into `develop`. Once the sprint's finalized changes are ready for release/demo, open a release PR from `develop` into `main`.
- Consider using [git-town](https://www.git-town.com/) to manage feature branches. It automates repetitive branch tasks, including creating a branch and keeping it in sync with its parent branch.

## Opening a pull request

- A pull request (PR) proposes merging changes into a protected branch. Sprint-work PRs target `develop`; release PRs target `main`. It shows a diff, lets teammates comment and request changes, and provides the review record. GitHub's [About pull requests](https://docs.github.com/en/pull-requests/get-started/about-pull-requests) page is a good short primer if this is new to you.
- If you are using git town you can just enter `git town new-pull-request` in your terminal, and it will automatically sync your branch and open the pull request page in a new tab already set up.
- Open the PR into the appropriate target branch (`develop` for sprint work, `main` for release promotion) and fill out the [PR template](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/PULL_REQUEST_TEMPLATE.md).
- Reviewers are auto-requested based on [CODEOWNERS](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/CODEOWNERS). On `main`, a Code Owner approval is required by the ruleset. As a starting point: frontend changes need a Frontend teammate's review, backend/Open Liberty changes need a Backend teammate's review, and test file changes need a QA teammate's review. In addition, if Lin or Shauna wasn't already the approver on a Full Stack PR, one of them should approve too before merge (see the note in CODEOWNERS on why this last part isn't fully automatic).
- Run and review the applicable CI checks before merging, including the Playwright end-to-end check on pull requests targeting `main` or `develop` (see [Frontend CI Proposal](Frontend-CI-Proposal)). Checks are not currently named as required in the branch rulesets; the team should decide which ones to require (see the [CI/CD Pipeline ADR](ADR-CI-CD-Pipeline)).
- Want more hands-on practice? See [GitHub Skills](https://skills.github.com/) (particularly [Introduction to GitHub](https://github.com/skills/introduction-to-github)) for an interactive walkthrough, or ask in `#full-stack`/ping the GitHub admin. Happy to review your first one with you.

## Commit messages: Conventional Commits

Please write commit messages following [Conventional Commits](https://www.conventionalcommits.org/). The short version: prefix your commit with a type, like `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, or `chore:`, followed by a short description. For example:

```
feat: add wishlist endpoint for gift receivers
fix: correct JWT expiry check on login
docs: update README setup instructions
```

This keeps history readable and makes it easy to scan what changed and why, especially once there are several services and contributors.

## Code review comments: Conventional Comments

Please use [Conventional Comments](https://conventionalcomments.org/) when reviewing PRs. The format is a label, optional decorations, then your comment, for example:

```
suggestion: consider extracting this into a helper method.
question: does this handle the case where the token is expired?
nitpick: minor naming inconsistency, not blocking.
issue: this will throw a NullPointerException if the list is empty.
```

This makes it clear to the author whether a comment is blocking, a suggestion, or just a nitpick, and cuts down on back-and-forth about what a comment actually meant.

See also: [Teams](Teams), [CODEOWNERS](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/CODEOWNERS)
