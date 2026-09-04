# Branching and Pull Requests

`main` is protected. Nobody pushes directly to it. All changes land through a pull request.

> **New to branches and pull requests?** If you haven't worked in a shared git repo with a team before, start with GitHub's [Hello World guide](https://docs.github.com/en/get-started/using-github/hello-world). It's a short, hands-on walkthrough of creating a branch, making a commit, opening a pull request, and merging it, and you don't need to know how to code or use the command line to follow it. The rest of this page assumes you're comfortable with those basics. If you want more hands on practice, [Learning Git Branching](https://learngitbranching.js.org/) is also a good resource, based in the browser and set up kind of like a game.

## How main is protected

This is enforced with a GitHub repository ruleset named "Protect main" (Settings > Rulesets), rather than classic branch protection. Rulesets were chosen because they're the option that can, if we need it later, require review from multiple distinct CODEOWNERS groups on the same PR (see the gatekeeper note in [CODEOWNERS](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/OZ-CSC-480-HCI-521-Fall-2026-Public/blob/main/.github/CODEOWNERS) for why that gap currently isn't fully automatic).

Current rule set on `main`:

- Pull request required before merging, with at least 1 approving review.
- Review from Code Owners required, so the reviewers CODEOWNERS assigns actually have to approve, not just get auto-requested.
- Force pushes to `main` are blocked.
- Deletion of `main` is blocked.
- Status checks, and the "require branches to be up to date before merging" option, are intentionally not enabled yet. GitHub only applies the up-to-date requirement once at least one status check exists, and we don't have CI wired up yet (see the [CI/CD Pipeline ADR](ADR-CI-CD-Pipeline)). Once QA and Full Stack land on a CI/CD approach and there are real status checks, come back and turn both of these on.

The GitHub admin can adjust this under Settings > Rulesets > Protect main.

## Branching

- A branch is a separate line of work that starts as a copy of `main`, so you can make changes without affecting anyone else until you're ready. If that's a new concept, GitHub's [About branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches) page explains it well, and the [Git and GitHub learning resources](https://docs.github.com/en/get-started/start-your-journey/git-and-github-learning-resources) page rounds up other beginner-friendly material if you want more.
- Create a feature branch off `main` for each unit of work. Naming convention: `<type>/<short-description>`, using the same type prefixes as our Conventional Commits below (`feat/`, `fix/`, `docs/`, `test/`, `refactor/`, `chore/`), e.g. `feat/backend-setup` or `fix/jwt-expiry-check`. Keep the description lowercase, hyphenated, and specific to what the branch actually contains — avoid generic names like `feature` or `update`, which don't tell teammates (or your future self) what's inside. If a branch maps to a tracked issue, `issue-###-short-description` also works. Don't prefix with your name or initials — git already tracks authorship through commits and the PR, so it's redundant, and the prefix stops being accurate the moment someone else picks the branch up. Background: [Git Branch Naming Conventions: Best Practices](https://phoenixnap.com/kb/git-branch-name-convention), [Best practices for naming Git branches](https://graphite.com/guides/git-branch-naming-conventions).
- Consider using [git-town](https://www.git-town.com/) to manage feature branches. It automates the repetitive parts of this workflow (creating a branch off `main`, keeping it in sync as `main` moves, and "shipping" it back once the PR merges) so you don't have to remember the raw git commands each time.

## Opening a pull request

- A pull request (PR) is how you propose merging your branch into `main`. It shows a diff of your changes, lets teammates comment and request changes, and is where CODEOWNERS review happens before anything lands. GitHub's [About pull requests](https://docs.github.com/en/pull-requests/get-started/about-pull-requests) page is a good short primer if this is new to you.
- If you are using git town you can just enter `git town new-pull-request` in your terminal, and it will automatically sync your branch and open the pull request page in a new tab already set up.
- Open the PR into `main` and fill out the [PR template](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/OZ-CSC-480-HCI-521-Fall-2026-Public/blob/main/.github/PULL_REQUEST_TEMPLATE.md).
- Reviewers are auto-requested based on [CODEOWNERS](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/OZ-CSC-480-HCI-521-Fall-2026-Public/blob/main/.github/CODEOWNERS). As a starting point: frontend changes need a Frontend teammate's approval, backend/Open Liberty changes need a Backend teammate's approval, and test file changes need a QA teammate's approval. In addition, if Lin or Shauna wasn't already the approver on a Full Stack PR, one of them should approve too before merge (see the note in CODEOWNERS on why this last part isn't fully automatic).
- CI checks, once configured, should be green before merge.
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

See also: [Teams](Teams), [CODEOWNERS](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/OZ-CSC-480-HCI-521-Fall-2026-Public/blob/main/.github/CODEOWNERS)
