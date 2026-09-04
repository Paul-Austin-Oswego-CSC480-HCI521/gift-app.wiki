# Front-End Team

Top-level home for the Front-End team's own documentation. As we build out real docs (component conventions, setup notes, code review checklists, etc.), add them here or as sub-pages linked from this one.

Right now this page is the team's **onboarding learning plan** — everyone on Front-End has worked with HTML/CSS before, but not with a JS framework or a component-based design system. This plan gets you from "comfortable with HTML/CSS" to "ready to write our actual front end" as fast as reasonably possible.

Team roster: [Teams](Teams). Where we're headed architecture-wise: [ADR: Frontend Framework](ADR-Frontend-Framework) and [Front End UI Framework options](Front-End-UI-Framework-options) — as of early September 2026 the team is leaning toward **Web Components**, possibly paired with the **Carbon Design System**, but nothing's locked in yet. This plan is written to be useful either way.

## Team tools

- [Notion: Full Stack Project Hub](https://app.notion.com/p/Full-Stack-Project-Hub-CSC480-HCI521-90ee3060b87b4de295b6804813933d3f?source=copy_link) — project hub for planning and docs.
- [Trello: Full Stack Team board](https://trello.com/b/yQszdwPd/full-stack-team) — task/board tracking.

## Required reading — before you start coding

Budget: **3 days or less**, roughly 2-3 hours/day. Do these in order — each one assumes the last.

**All of the paid courses below are free to you right now** through the [GitHub Student Developer Pack](GitHub-Education-and-Copilot) — get that approved first if you haven't already, then follow the "redeem" links on each provider's site.

1. **JavaScript essentials (Day 1, ~2 hrs).** You know HTML/CSS, so skip straight to the JS modules of [Complete Intro to Web Development, v3](https://frontendmasters.com/courses/web-development-v3/javascript-intro/) (Frontend Masters — free via the Student Pack, see below). Focus on: variables/scope, functions and arrow functions, arrays/objects, the DOM, and `fetch`/`async`/`await`. If you'd rather have something shorter and free without an account, [MDN's JavaScript First Steps](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting) covers the same ground.

2. **Component-based thinking (Day 1–2, ~2 hrs).** This is the actual mental-model shift from plain HTML/CSS. Watch/work through [Frontend Masters: Web Components](https://frontendmasters.com/courses/web-components/introduction/) — it teaches Custom Elements, Shadow DOM, and templates, which map directly to where the ADR is currently leaning. Even if we end up on a framework instead, this course explains *why* component-based UI exists and the vocabulary (props, state, composition) carries straight over.

3. **Design systems basics (Day 2, ~1 hr).** Skim the [Carbon Design System "Get started" guide](https://carbondesignsystem.com/) and browse a few components in its library. Carbon is the design system named in our ADR (IBM's, built for Open Liberty-style backends, with implementations for Web Components, React, Angular, Vue, and Svelte). You don't need to build anything yet — just get a feel for what "using a design system" means day-to-day: importing pre-built components, theming via tokens, and following documented usage patterns instead of hand-rolling every button and form field.

4. **Framework primer, just in case (Day 2–3, ~2-3 hrs).** The ADR isn't final, so get a light touch on the SPA-framework path too:
   - [Scrimba's free React path](https://scrimba.com/github-education) (redeem your free month through the Student Pack) for a fast, interactive intro to React — the framework Open Liberty's own guides most directly support.
   - Then skim Open Liberty's official [Consuming a RESTful web service with ReactJS](https://openliberty.io/guides/rest-client-reactjs.html) guide (or the [Angular version](https://openliberty.io/guides/rest-client-angular.html) if that's more your interest) so you can see exactly how our backend would hand data to a framework-based front end.

5. **Read the decision doc (30 min).** Read [ADR: Frontend Framework](ADR-Frontend-Framework) and [Front End UI Framework options](Front-End-UI-Framework-options) so you understand the tradeoffs the team is weighing and can speak up once you have an opinion.

## References — while you work

Keep these open once you're actually building. Not meant to be read front-to-back — dip in as needed.

**Web Components / vanilla path**
- [MDN: Web Components](https://developer.mozilla.org/en-US/docs/Web/API/Web_Components) — the canonical reference for Custom Elements, Shadow DOM, and HTML templates.
- [Carbon Design System components](https://carbondesignsystem.com/components/overview/) — component-by-component docs, including the Web Components implementation.

**If we land on a framework instead**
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

## Team notes

Add anything team-specific here as we go: setup instructions, coding conventions, useful snippets, decisions made in `#full-stack` that are worth keeping. Once we're further along, this section will probably grow into its own set of sub-pages.

See also: [Teams](Teams), [Team Workflow](Team-Workflow), [ADR: Frontend Framework](ADR-Frontend-Framework), [GitHub Education and Copilot](GitHub-Education-and-Copilot)
