# Project Wiki

Welcome! This wiki is the shared reference for the semester-long group project built for **CSC480/HCI521 (Software Design)**, Fall 2026, at SUNY Oswego. It's where we keep the information that doesn't belong in code comments or a single Discord message: course context, team rosters, workflow, and the architecture decisions we're working through.

If you're new to the repo (including future us, several sprints from now), start here:

1. Read [About](About) and [Teams](Teams) for context and ownership.
2. Read [Team Workflow](Team-Workflow) and [Branching and Pull Requests](Branching-and-Pull-Requests) before contributing.
3. Check [Decisions](Decisions) before changing architecture, tooling, hosting, or data policy.

## What's in this wiki

**[About](About)** — background on the course and the team.

**[Branching and Pull Requests](Branching-and-Pull-Requests)** — how `main` is protected and how we move code through branches, PRs, review (CODEOWNERS), commit messages (Conventional Commits), and review comments (Conventional Comments).

**[Decisions](Decisions)** — our [Architecture Decision Records](https://adr.github.io/) (ADRs): open questions with options on the table, tracked until a call is made.

**[GitHub Codespaces and Dev Containers](GitHub-Codespaces-and-Dev-Containers)** — how to launch a one-click cloud dev environment for this repo, and what's pre-installed in it.

**[E2E Testing with Playwright](E2E-Testing-with-Playwright)** — how to run and write mock-based browser tests for frontend user flows.

**[Test Hooks (data-testid) Convention](Test-Hooks-data-testid-Convention)** — how to add stable selectors for those tests.

Use the sidebar to navigate directly to any page. The sidebar groups pages by purpose: orientation, team pages, GitHub/contributing workflow, tooling guides, and ADRs.

## Where knowledge belongs

Keep one canonical version of shared policy or rationale; link to implementation details instead of copying them into multiple places.

- **The repository** is the source of truth for facts that must stay close to code and change with it: setup/run commands, directory and component structure, current frontend/backend API expectations, accessibility checks required while editing UI, and current deployment commands/environment variable names. See the [frontend documentation guide](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/docs/README.md) for the repository's ownership map.
- **This wiki** is the source of truth for information shared across teams or likely to outlive a single implementation: team roles, onboarding, workflow, and contribution policy; architecture rationale and alternatives considered; hosting, CI/CD, testing, Storybook, and visual regression policy; privacy, consent, and research governance; accepted and proposed ADRs.
- **An issue, discussion, or PR** — use a PR for a concrete change, an issue for an actionable problem or task, and a discussion for an unresolved question that needs team input (see [GitHub Issues and Projects](GitHub-Issues-and-Projects) if any of those three terms are new to you). Promote a recurring or consequential answer into this wiki or an ADR so it isn't lost in conversation history.

**A few rules for keeping this wiki itself useful:**

- Add every new shared guide to the sidebar and link it from the relevant team or decision page.
- Give each ADR one status: Proposed, Accepted, Superseded, or Rejected.
- Link repository implementation references from the wiki; don't duplicate their full contents.
- Add an owner and review trigger to policy pages, especially privacy, deployment, and CI/CD pages.
- When a decision changes, update the ADR first, then update repository references and guides in the same work item.

Review the [decision gaps](Decisions#decision-gaps-to-triage) before the next architecture or release planning session — currently JWT lifecycle, API contract ownership, database operations, CI/CD required checks, production hosting operations, and Clarity governance.

## Where else to look

- The [repo itself](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app) for code, issues, and the [frontend documentation guide](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/docs/README.md).
- The class Discord for day-to-day team communication.
- The [PR template](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/PULL_REQUEST_TEMPLATE.md) when opening a pull request.

Something out of date or missing? Anyone on the team can edit this wiki — open the page and click Edit, or ask the GitHub admin ([Teams](Teams)) if you're not sure you have access.

[edits in this wiki by Shauna are done in conjunction with Claude - active updates are occurring via automations that crawl discord and team documentation sources for a unifed source of truth, but other team members updating via any method does not interfere or break this. it is welcomed]
