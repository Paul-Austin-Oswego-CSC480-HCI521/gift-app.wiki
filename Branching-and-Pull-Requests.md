# Branching and Pull Requests

`main` is protected. Nobody pushes directly to it. All changes land through a pull request.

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

- Create a feature branch off `main` for each unit of work. Naming convention: TBD with the team, for example `feature/short-description` or `issue-###-short-description`.
- Consider using [git-town](https://www.git-town.com/) to manage feature branches. It automates the repetitive parts of this workflow (creating a branch off `main`, keeping it in sync as `main` moves, and "shipping" it back once the PR merges) so you don't have to remember the raw git commands each time.

## Opening a pull request

- Open the PR into `main` and fill out the [PR template](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/OZ-CSC-480-HCI-521-Fall-2026-Public/blob/main/.github/PULL_REQUEST_TEMPLATE.md).
- Reviewers are auto-requested based on [CODEOWNERS](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/OZ-CSC-480-HCI-521-Fall-2026-Public/blob/main/.github/CODEOWNERS). As a starting point: frontend changes need a Frontend teammate's approval, backend/Open Liberty changes need a Backend teammate's approval, and test file changes need a QA teammate's approval. In addition, if Lin or Shauna wasn't already the approver on a Full Stack PR, one of them should approve too before merge (see the note in CODEOWNERS on why this last part isn't fully automatic).
- CI checks, once configured, should be green before merge.
- New to pull requests? See [GitHub Skills](https://skills.github.com/) (particularly [Introduction to GitHub](https://github.com/skills/introduction-to-github)) for a hands-on walkthrough, or ask in `#full-stack`/ping the GitHub admin. Happy to review your first one with you.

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
