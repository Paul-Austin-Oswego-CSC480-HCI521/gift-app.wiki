# Documentation Map

This page explains where project knowledge belongs and gives newcomers a reliable path through the
wiki. Keep one canonical version of shared policy or rationale; link to implementation details
instead of copying them into multiple places.

## Start Here

1. Read [Home](Home) for the project overview.
2. Read [About](About) and [Teams](Teams) for context and ownership.
3. Read [Team Workflow](Team-Workflow) and [Branching and Pull Requests](Branching-and-Pull-Requests) before contributing.
4. Check [Decisions](Decisions) before changing architecture, tooling, hosting, or data policy.

## What Belongs Where

### Repository

The repository is the source of truth for facts that must stay close to code and change with it:

- setup and run commands;
- directory and component structure;
- current frontend/backend API expectations;
- accessibility checks required while editing UI;
- current deployment commands and environment variable names.

See the [frontend documentation guide](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/docs/README.md)
for the repository's ownership map.

### Wiki

The wiki is the source of truth for information shared across teams or likely to outlive a single
implementation:

- team roles, onboarding, workflow, and contribution policy;
- architecture rationale and alternatives considered;
- hosting, CI/CD, Storybook, and visual regression policy;
- privacy, consent, and research governance;
- accepted and proposed ADRs.

### Issue, Discussion, or PR

Use a PR for a concrete change, an issue for an actionable problem or task, and a discussion for an
unresolved question that needs team input. Promote a recurring or consequential answer into this
wiki or an ADR so it is not lost in conversation history.

## Navigation Rules

- Add every new shared guide to the sidebar and link it from the relevant team or decision page.
- Give each ADR one status: Proposed, Accepted, Superseded, or Rejected.
- Link repository implementation references from the wiki; do not duplicate their full contents.
- Add an owner and review trigger to policy pages, especially privacy, deployment, and CI/CD pages.
- When a decision changes, update the ADR first, then update repository references and guides in the same work item.

## Current Follow-Up

Review the [decision gaps](Decisions#decision-gaps-to-triage) before the next architecture or release
planning session. The gaps currently include JWT lifecycle, API contract ownership, database
operations, CI/CD gates, production hosting/CORS, and Clarity governance.