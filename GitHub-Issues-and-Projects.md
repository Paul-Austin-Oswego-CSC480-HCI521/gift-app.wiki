Parent page: [About](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/wiki/About)
 
This page explains what GitHub Issues and GitHub Projects are, how to use them day-to-day, and how they're configured for the **gift-app** repo. If you're brand new to GitHub, read this before you file your first issue or touch the board.
 
## Issues vs. Projects vs. Discussions
 
These three get confused easily, so per [Home](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/wiki/Home):
 
- **Issue** — an actionable problem or task ("build the login form," "fix the broken redirect"). One issue is normally one piece of work.
- **Project** — a board that organizes issues (and PRs) across a workflow. It doesn't hold work itself; it visualizes and tracks issues that live in the repo.
- **Discussion** — an open question that needs team input before it becomes an issue.
If a discussion or Discord thread produces a decision or a real task, turn it into an issue (or an ADR, if it's architectural — see [Decisions](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/wiki/Decisions)) so it doesn't get lost.
 
## GitHub Issues
 
An [Issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-an-issue) is a single trackable unit of work in the repo: a bug, a feature, a spike, a piece of feedback to act on. Each issue has a title, a description, labels, assignee(s), and (in this repo) is normally attached to the project board.
 
### Creating an issue
 
1. Go to the [Issues tab](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/issues) of the gift-app repo.
2. Click **New issue**.
3. Give it a clear, specific title (e.g. "Implement mockable /api/auth/login endpoint & DTOs," not "auth stuff").
4. Write a description of what needs to happen and why. Link related issues, PRs, or wiki/ADR pages if relevant.
5. Apply labels (see below), an assignee if known, and add it to the **Gift App F26 Project** board.
### Labels used in this repo
 
Labels do two jobs here: normal GitHub triage (bug, enhancement, documentation, etc.) and **frontend role tagging**, which maps to the roles described in [ADR: Frontend Role Delegation](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/wiki/ADR-Frontend-Role-Delegation).
 
| Label | Meaning |
|---|---|
| `frontend` / `backend` | Which side of the stack the work is on |
| `quality-assurance` | QA-owned work |
| `component-builder` | Frontend role: builds reusable web components |
| `page-assembler` | Frontend role: assembles pages from components |
| `full-stack-bridge` | Frontend role: API contracts and wiring frontend to backend |
| `backend-connection` | Connecting the frontend to backend data |
| `tooling-code-review` | Frontend role: CI, tooling, and PR reviews |
| `test-writer` | Frontend role: writes and maintains tests |
| `focal-point` | Frontend role: sprint checkpoints and backlog grooming |
| `spike` | Timeboxed research to answer a question, not a feature |
| `deployment` | Hosting, deploys, environments |
| `login-page` | Sprint goal grouping (e.g. all work under the Log In page goal) |
| `sprint 1` / `sprint 2` / `sprint 3` | Which sprint the work belongs to |
| `bug`, `enhancement`, `documentation`, `question`, `duplicate`, `invalid`, `wontfix`, `help wanted`, `good first issue`, `test` | Standard GitHub defaults |
 
See the full, current list on the [repo's Labels page](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/labels).
 
### Linking issues to pull requests
 
Reference an issue in a PR description with a closing keyword (e.g. `Closes #58`) so the issue auto-closes when the PR merges. See [Branching and Pull Requests](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/wiki/Branching-and-Pull-Requests) for the branch/PR/review conventions this repo follows. GitHub's own docs on this: [Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue).
 
## GitHub Projects
 
A [Project](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects) is a customizable board (table, board, or roadmap layout) built on top of issues and PRs. It doesn't replace issues — it's a view over them, with extra fields like status, priority, and size that don't exist on the issue itself.
 
### Our project: Gift App F26 Project
 
Board: **[Gift App F26 Project](https://github.com/orgs/Paul-Austin-Oswego-CSC480-HCI521/projects/3/views/1)**
 
This is an org-level project (not tied to a single repo), currently tracking issues from `gift-app`.
 
**Views** (tabs across the top of the board):
 
- **Backlog** — the default board view, grouped by status. This is the one most people will use.
- **frontend** ([view](https://github.com/orgs/Paul-Austin-Oswego-CSC480-HCI521/projects/3/views/6)), **backend** ([view](https://github.com/orgs/Paul-Austin-Oswego-CSC480-HCI521/projects/3/views/8)), **QA** ([view](https://github.com/orgs/Paul-Austin-Oswego-CSC480-HCI521/projects/3/views/12)) — filtered board views scoped to each team's work. QA completed its migration off Trello onto this board — see [ADR: Testing Ownership](ADR-Testing-Ownership) — so the QA view is now QA's board of record for new work.
- **Roadmap** — timeline-style view.
- **Team items** — grouped by assignee.
Anyone can add a **New view** for a different filter/grouping without disturbing these.
 
**Status columns** (the default workflow, left to right):
 
1. **Backlog** — not yet ready to be picked up (may need more definition first).
2. **Ready** — well-defined and available to pick up.
3. **In progress** — actively being worked on.
4. **In review** — PR open, awaiting review.
5. **Done** — completed.
**Fields tracked on each item:**
 
- **Priority** — High / Medium / Low
- **Size** — XS / S / M / L / XL (rough effort estimate)
- **Estimate** — numeric estimate field (shown per column, currently unused/0 for most items)
- **Assignees** — who's working the item
### Adding an issue to the board
 
- From an open issue, use the **Projects** panel in the sidebar and select **Gift App F26 Project**, or
- From the board itself, click **Add item** at the bottom of a status column and search for the issue, or
- Use **Add item** to create a brand-new draft item directly on the board (it can be converted to a full issue later).
### Moving work through the board
 
Drag a card between status columns as its state changes, or open the item and change its **Status** field. Set **Priority** and **Size** when you add an item so the Backlog/Ready columns stay triage-able. Keeping items current here is what makes the `frontend`/`backend`/`QA` and `Team items` views useful — they're just filters/groupings on the same underlying data.
 
GitHub's docs if you want the full feature set (custom fields, automation, roadmap layout, etc.): [Planning and tracking with Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects).
 
## How this fits with the rest of the workflow
 
Issues and the project board are where the [Team Workflow](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/wiki/Team-Workflow) sprint cycle actually gets tracked day to day — problem clarification and requirements become issues, feature development moves them across the board, and testing/client feedback close them out or spin off new ones. See also [Teams](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/wiki/Teams) for who owns what.