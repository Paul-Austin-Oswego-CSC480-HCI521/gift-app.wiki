# Reviewing Pull Requests (QA & Usability)

Parent page: [Team QA](Team-QA), [Team Usability](Team-Usability)

[Branching and Pull Requests](Branching-and-Pull-Requests) covers *making* branches and PRs — that page is written for whoever is authoring changes (mostly Full Stack). This page covers the other half: *reviewing* a PR someone else opened — opening the deploy preview, trying it out, and leaving feedback. You don't need to know how to code or use git to do this.

> **New to pull requests?** A pull request is how someone proposes merging their changes into `main`. It shows what changed and is where teammates comment, approve, or request changes before anything is merged. GitHub's [About pull requests](https://docs.github.com/en/pull-requests/get-started/about-pull-requests) page is a short primer if this is your first time seeing one.

## 1. Find a pull request to review

- Go to the [repo](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/OZ-CSC-480-HCI-521-Fall-2026-Public) and click the **Pull requests** tab near the top.
- This lists every open PR. If you were specifically asked to review one, click into it by title. Otherwise, the **Review requested** filter (top of the list) shows PRs where someone asked for your review by name.
- Each PR page has three tabs you'll use: **Conversation** (the description and all comments), **Files changed** (the actual code diff, where you can leave targeted comments), and **Checks** (automated build/deploy status).

## 2. Open the Netlify deploy preview

- On the **Conversation** tab, scroll to the checks near the bottom. Netlify automatically builds every PR and posts a check/comment with a **Deploy Preview** link once it finishes — look for something like `netlify/gift-app/deploy-preview`.
- Click that link to open a live, working version of the app with this PR's changes, running at its own preview URL. This is a real deployment, not a mockup — you can click around exactly like a user would.
- If the check shows red/failing instead of a preview link, the build broke — leave a comment saying so instead of trying to review a preview that doesn't exist yet.

## 3. Try it out

- Walk through whatever the PR says it changes (the PR description should say what to test). Use the app the way an end user would: click buttons, fill out forms, resize the window, try it with a screen reader if that's part of what you're checking.
- Compare against the acceptance criteria or usability requirements you're testing against, not just "does it look okay."

## 4. Leave feedback

You have two ways to comment, and both end up visible on the GitHub PR:

### Option A: The Netlify feedback drawer (on the preview itself)

Netlify deploy previews include a small drawer/toolbar (usually docked at the bottom or side of the page). Open it and you can click directly on the part of the page you have feedback about and leave a comment right there. Netlify posts that comment back onto the GitHub pull request automatically, tagged with a screenshot of what you clicked on. This is the fastest option when your feedback is about something visual or specific to one spot on the page.

### Option B: Commenting on GitHub directly

- **General feedback** (not tied to one line of code): go to the **Conversation** tab and add a comment at the bottom.
- **Feedback tied to specific code**: go to **Files changed**, hover over the line you want to comment on, and click the **+** that appears to leave an inline comment.
- Either way, GitHub also lets you submit a full **review** (see step 5) which bundles multiple inline comments together.

### Writing feedback people can act on: Conventional Comments

Please use [Conventional Comments](https://conventionalcomments.org/) — the same convention Full Stack uses when reviewing code (see [Branching and Pull Requests](Branching-and-Pull-Requests)). Prefix your comment with a label so the author instantly knows how to treat it:

```
issue: this button doesn't respond to keyboard Enter, only mouse click.
question: what's supposed to happen if I submit the form with an empty field?
suggestion: consider a loading spinner here, the delay feels like it froze.
nitpick: minor wording inconsistency, not blocking.
praise: this flow is really smooth, nice work.
```

This matters more for non-blocking feedback than for bugs — an `issue:` and a `nitpick:` might read the same in plain prose, but labeling them tells the author (and future reviewers) whether it needs to be fixed before merge or is just a nice-to-have.

## 5. Submit your review: Approve, Request changes, or Comment

From the **Files changed** tab, click **Review changes** (top right) to submit your overall verdict alongside any inline comments you left:

- **Comment**: you have feedback, but it's not a blocker either way — use this for observations, questions, or praise that doesn't need to hold up the merge.
- **Approve**: it works and meets what you were checking for. This is required for some PRs before they can merge (see [CODEOWNERS](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/OZ-CSC-480-HCI-521-Fall-2026-Public/blob/main/.github/CODEOWNERS)).
- **Request changes**: something needs to be fixed before this should merge — a bug, a broken flow, a usability problem that fails the acceptance criteria. Be specific about what needs to change; an `issue:`-labeled comment explaining what you saw and what you expected is usually enough.

You can always come back and update your review once changes are pushed — Netlify rebuilds the deploy preview automatically on every new commit to the PR.

See also: [Team QA](Team-QA), [Team Usability](Team-Usability), [Branching and Pull Requests](Branching-and-Pull-Requests)
