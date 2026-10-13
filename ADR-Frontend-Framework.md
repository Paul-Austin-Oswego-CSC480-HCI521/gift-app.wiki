# ADR-001: Frontend Framework

Parent page: [Decisions](Decisions)

**Status:** Decided (2026-09-04).

## Context

Open Liberty is a backend-only Java runtime. It's unopinionated about the frontend, since it just serves JSON over REST via JAX-RS. We need to pick how the frontend actually gets built.

## Options considered

Full write-up and tradeoffs: [Front End UI Framework options](Front-End-UI-Framework-options).

In short:

1. **React or Angular** as a decoupled single-page application, fetching from Open Liberty's REST endpoints. Open Liberty has official guides for both.
2. **Jakarta Faces (JSF)**, server-side rendering built directly into Open Liberty via the `faces` feature, often paired with PrimeFaces for components.
3. **IBM Carbon Design System** as a component library on top of whichever framework is chosen (has React, Angular, Vue, and Svelte implementations, plus its own official Web Components implementation, `@carbon/web-components`).
4. **Plain web components**, discussed informally in the front-end channel as a lighter-weight alternative that's closer to HTML but still component-based.

As of early September 2026, the team had been leaning toward web components rather than the earlier React-plus-Carbon idea, but hadn't formally decided. It turns out those two directions weren't actually in tension: Carbon ships its own official Web Components implementation, so we don't have to choose between "the lighter-weight path the team was leaning toward" and "a real design system."

## Decision

**IBM Carbon Design System via its Web Components implementation (`@carbon/web-components`, built on Lit)**, in a decoupled Vite frontend fetching from Open Liberty's REST endpoints (not JSF). The current app uses multiple HTML entry points with shared JavaScript modules and custom elements; it is not a client-routed single-page app.

Reasoning:
- **Matches the team's existing lean toward web components.** Everyone on Frontend started from HTML/CSS only. Web Components are the smaller conceptual jump from that — custom elements, templates, and the DOM APIs they already have some exposure to — versus learning a full framework's component/state model (React, Angular) from scratch at the same time as everything else.
- **Still gets a real design system.** Carbon is WCAG-aligned out of the box, themeable via design tokens, and has a mature Figma library ([enabled in our shared Figma file](Carbon-Design-System-in-Figma)), which matters for accessibility (a course requirement) and for design-to-dev handoff.
- **No dependency on a JS framework.** Removes React/Angular from the stack entirely for now; nothing here blocks adopting one later if a real need shows up.
- **Language:** plain JavaScript to start, not TypeScript. The team is new to JavaScript itself, and `@carbon/web-components` can be consumed from plain JS without a TS build step. TypeScript can be introduced incrementally later once the team is comfortable — see [Team-Front-End](Team-Front-End).

## Consequences

- Frontend code lives in `/frontend/` (already reserved in [CODEOWNERS](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/CODEOWNERS)), built with Vite, no framework dependency. Vite builds the app's HTML entry points; shared UI is registered as Carbon or project `gift-*` custom elements.
- [Storybook](https://storybook.js.org/) (`@storybook/web-components-vite`) is the component development/documentation environment. The current frontend uses Happo for visual/accessibility snapshots; Chromatic is available but is not an adopted or required workflow. See [Team-Front-End](Team-Front-End) for the current code conventions and the `/frontend/README.md` in the repo for hands-on setup.
- The "framework primer" step in the team's learning plan (React/Angular) is now optional background rather than required reading.
- The repository-wide CI/CD decision remains open, while Storybook deployment and Happo visual/accessibility workflows are already configured. Chromatic is not the current regression workflow. See [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline) for the interim setup and remaining joint QA + Full Stack decision.

See also: [Decisions](Decisions), [Teams](Teams), [Team-Front-End](Team-Front-End), [Carbon Design System in Figma](Carbon-Design-System-in-Figma)
