# Front-End Team

Top-level home for the Front-End team's own documentation. As we build out real docs (component conventions, setup notes, code review checklists, etc.), add them here or as sub-pages linked from this one.

Right now this page is the team's **onboarding and working guide** — everyone on Front-End has worked with HTML/CSS before, but not with a JS framework or a component-based design system. The working frontend now lives in `/frontend/`; this page covers the architecture and coordination context, while the repository README covers exact commands.

Team roster: [Teams](Teams). Frontend architecture is **decided (2026-09-04)** — we're building a decoupled Vite frontend with the **Carbon Design System's Web Components implementation** (`@carbon/web-components`) and plain JavaScript. The current app uses separate HTML entry points rather than a client-routed single-page app. See [ADR: Frontend Framework](ADR-Frontend-Framework) and [Front End UI Framework options](Front-End-UI-Framework-options) for the full reasoning. See [`frontend/README.md`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/README.md) for hands-on setup and commands.

## Current frontend structure and conventions

- `frontend/index.html` and `frontend/create-account.html` are the current Vite page entry points.
  Each composes its page in HTML, loads shared `src/index.js` plus its page module, and links the
  global stylesheets directly in `<head>` to avoid a flash of unstyled content.
- `frontend/src/components/<tag-name>/` holds a custom element and its co-located test and
  Storybook story. Prefer Carbon elements and compose them into `gift-*` elements when app-specific
  behavior or structure is needed.
- Shared CSS responsibilities are separated: `src/styles/app.css` imports Carbon's base styles and
  provides common primitives such as `.fill-height`; `brand-theme.css` defines the brand tokens
  and Carbon overrides; `page-templates.css` owns reusable page layouts such as `.page-auth` and
  `.page-main`. Reuse these page templates instead of adding one-off layout CSS.
- Storybook stories are organized as `Foundations`, `Carbon Components`, `Custom Components`, and
  `Page Layouts`. Custom component stories live beside their component; the other three groups
  live under `frontend/stories/`. Do not add a new top-level group without maintainer approval.

The code references in [`frontend/AGENTS.md`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/AGENTS.md)
and [`frontend/docs/frontend-structure.md`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/docs/frontend-structure.md)
are the source of truth for current implementation details; keep them in sync as the code changes.

## Team tools

- [Notion: Full Stack Project Hub](https://app.notion.com/p/Full-Stack-Project-Hub-CSC480-HCI521-90ee3060b87b4de295b6804813933d3f?source=copy_link) — project hub for planning and docs.
- [Trello: Full Stack Team board](https://trello.com/b/yQszdwPd/full-stack-team) — task/board tracking.

## Required reading — before you start coding

Budget: **3 days or less**, roughly 2-3 hours/day. Do these in order — each one assumes the last.

**All of the paid courses below are free to you right now** through the [GitHub Student Developer Pack](GitHub-Education-and-Copilot) — get that approved first if you haven't already, then follow the "redeem" links on each provider's site.

1. **JavaScript essentials (Day 1, ~2 hrs).** You know HTML/CSS, so skip straight to the JS modules of [Complete Intro to Web Development, v3](https://frontendmasters.com/courses/web-development-v3/javascript-intro/) (Frontend Masters — free via the Student Pack, see below). Focus on: variables/scope, functions and arrow functions, arrays/objects, the DOM, and `fetch`/`async`/`await`. If you'd rather have something shorter and free without an account, [MDN's JavaScript First Steps](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting) covers the same ground.

2. **Component-based thinking (Day 1–2, ~2 hrs).** This is the actual mental-model shift from plain HTML/CSS. Watch/work through [Frontend Masters: Web Components](https://frontendmasters.com/courses/web-components/introduction/) — it teaches Custom Elements, Shadow DOM, and templates, which is exactly what we're building on (Carbon's Web Components are built with [Lit](https://lit.dev/), a thin layer on top of these same APIs).

3. **Design systems basics (Day 2, ~1 hr).** Skim the [Carbon Design System "Get started" guide](https://carbondesignsystem.com/) and browse a few components in its library, specifically the **Web Components** implementation — that's what we're building with. You don't need to build anything yet — just get a feel for what "using a design system" means day-to-day: importing pre-built components, theming via tokens, and following documented usage patterns instead of hand-rolling every button and form field. See [Carbon Design System in Figma](Carbon-Design-System-in-Figma) for the design-side view of the same system — designs built from Carbon's Figma components map directly to the Carbon Web Components you'll use in code.

4. **Read the decision doc (30 min).** Read [ADR: Frontend Framework](ADR-Frontend-Framework) and [Front End UI Framework options](Front-End-UI-Framework-options) so you understand why we landed here, then follow [`frontend/README.md`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/README.md) for hands-on setup.

**Optional / background (not required):** the team briefly considered React or Angular before settling on Carbon's Web Components. If you're curious how the backend would hand data to a framework-based front end instead, [Scrimba's free React path](https://scrimba.com/github-education) (via the Student Pack) plus Open Liberty's official [Consuming a RESTful web service with ReactJS](https://openliberty.io/guides/rest-client-reactjs.html) guide are still good reads — just not required for this project.

## References — while you work

Keep these open once you're actually building. Not meant to be read front-to-back — dip in as needed.

**Web Components / Carbon (what we're building with)**
- [MDN: Web Components](https://developer.mozilla.org/en-US/docs/Web/API/Web_Components) — the canonical reference for Custom Elements, Shadow DOM, and HTML templates.
- [Carbon Design System components](https://carbondesignsystem.com/components/overview/) — component-by-component docs, including the Web Components implementation (`@carbon/web-components`).
- [Lit docs](https://lit.dev/) — the small library Carbon's Web Components are built on; useful once you're customizing beyond what Carbon ships out of the box.
- [`frontend/docs/carbon-conventions.md`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/docs/carbon-conventions.md) — our team-specific usage conventions.
- **Brand theme:** every page's `<body>` must include `data-carbon-theme="brand"` (e.g. `<body class="cds--white" data-carbon-theme="brand">`) or the brand colors from `brand-theme.css` won't apply. Dark variant: `class="cds--g100" data-carbon-theme="brand-dark"`. Details in the repo's [`carbon-conventions.md`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/docs/carbon-conventions.md).
- [Storybook Guide](Storybook-Guide) — how to run and use Storybook to view/test components in isolation, without wiring up the backend.

**Optional background: if we ever revisit a framework**
- [React docs](https://react.dev/) / [Angular docs](https://angular.dev/) — official references.
- Open Liberty guides: [rest-client-reactjs](https://openliberty.io/guides/rest-client-reactjs.html), [rest-client-angular](https://openliberty.io/guides/rest-client-angular.html) — tied directly to our backend stack.
- [Carbon Design System](https://carbondesignsystem.com/) React/Angular/Vue implementations.

**Ongoing learning (Student Developer Pack)**
- [Frontend Masters](https://frontendmasters.com/welcome/github-student-developers/) — free 6 months, full course library (JS, React, Angular, Vue, Webpack, CSS, and more). Best single resource for going deeper on anything above.
- [Educative](https://education.github.com/pack) — free 6 months, 70+ text-based interactive courses; good if you prefer reading/typing over video.
- [Scrimba](https://scrimba.com/github-education) — free 1 month Pro, interactive JS/CSS/React challenges; good for quick hands-on practice.
- [JetBrains](https://education.github.com/pack) (WebStorm, etc.) — free student IDE license if you want a JS-specific editor instead of VS Code.
- See [GitHub Education and Copilot](GitHub-Education-and-Copilot) for how to get the Student Pack approved (and Copilot access, if you want AI assistance while working through these).

**Git/GitHub practice**
- [GitHub Skills: Introduction to GitHub](https://github.com/skills/introduction-to-github) — interactive, hands-on, ties into how we actually work in this repo. See [Branching and Pull Requests](Branching-and-Pull-Requests) for our specific conventions once you're comfortable with the basics.
- [git-town](https://www.git-town.com/) — once you're comfortable with the basics, this is worth installing. It automates the repetitive parts of working in feature branches (branching off `main`, keeping your branch in sync as `main` moves, shipping it once the PR merges), which is a real time-saver once you're context-switching between several branches. See [Branching and Pull Requests](Branching-and-Pull-Requests) for the full workflow it fits into.

## Role delegation

Frontend work is split into specialized lanes (component builder, test writer, page assembler, tooling/code-review, focal point) — **[ADR: Frontend Role Delegation](ADR-Frontend-Role-Delegation)** covers the role breakdown and how a feature flows through a 2-week sprint under that split. A separate full-stack bridge lane was not approved; API integration is coordinated directly between Frontend and Backend teammates. Frontend's work is tracked on its own board view: [Front-End board view](https://github.com/orgs/Paul-Austin-Oswego-CSC480-HCI521/projects/3/views/6).

## Testing ownership

Per [ADR: Testing Ownership](ADR-Testing-Ownership), Front-End owns **visual regression and component unit tests** — Storybook + Happo for visual/accessibility regression (see [Storybook Guide](Storybook-Guide), [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline)) and Vitest for component-level unit tests. QA owns end-to-end/SVT testing on top of this, using Playwright (see [E2E Testing with Playwright](E2E-Testing-with-Playwright) and [Playwright for QA](Playwright-for-QA)). Frontend contributors should follow the [Test Hooks (data-testid) Convention](Test-Hooks-data-testid-Convention) when adding selectors for those tests.

## Coordinating with Backend

[`frontend/docs/api-expectations.md`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/docs/api-expectations.md) documents what the frontend expects from the Open Liberty backend: local CORS, the `VITE_API_BASE_URL` environment variable, JSON REST responses, and the `Authorization: Bearer <token>` convention. It remains an expectations document rather than a finalized API contract. The frontend and backend are separate applications, and the database/API connection is still being wired up; update this document as real endpoints and authentication flows land.

## Current project state

- The app runs locally with `npm run dev` from `frontend/` on Vite's default port `5173`.
- Storybook runs with `npm run storybook` on port `6006`; use `npm run build-storybook` for the static build.
- Storybook is deployed to GitHub Pages by GitHub Actions, while the Vite frontend is deployed to Netlify and calls the Render-hosted backend. Netlify Deploy Previews cannot log in or call the API (backend CORS allows only the production origin). See [ADR: Deployment Target](ADR-Deployment-Target).
- The frontend does not require Maven, Java, Open Liberty, or the database to run its component development tools.

## Team notes

Add anything team-specific here as we go: setup instructions, coding conventions, useful snippets, decisions made in `#full-stack` that are worth keeping. Keep exact setup commands and environment-variable details in the repository's frontend README and docs so they can be tested with the code.

See also: [Teams](Teams), [Team Workflow](Team-Workflow), [ADR: Frontend Framework](ADR-Frontend-Framework), [ADR: Frontend Role Delegation](ADR-Frontend-Role-Delegation), [ADR: Testing Ownership](ADR-Testing-Ownership), [GitHub Education and Copilot](GitHub-Education-and-Copilot), [Storybook Guide](Storybook-Guide)
