# ADR: Frontend Framework

Parent page: [Decisions](Decisions)

**Status:** Proposed. No decision yet.

## Context

Open Liberty is a backend-only Java runtime. It's unopinionated about the frontend, since it just serves JSON over REST via JAX-RS. We need to pick how the frontend actually gets built.

## Options considered

Full write-up and tradeoffs: [Front End UI Framework options](Front-End-UI-Framework-options).

In short:

1. **React or Angular** as a decoupled single-page application, fetching from Open Liberty's REST endpoints. Open Liberty has official guides for both.
2. **Jakarta Faces (JSF)**, server-side rendering built directly into Open Liberty via the `faces` feature, often paired with PrimeFaces for components.
3. **IBM Carbon Design System** as a component library on top of whichever framework is chosen (has React, Angular, Vue, and Svelte implementations).
4. **Plain web components**, discussed informally in the front-end channel as a lighter-weight alternative that's closer to HTML but still component-based.

As of early September 2026, the team has been leaning toward web components rather than the earlier React-plus-Carbon idea, but this hasn't been formally decided. Language choice (JavaScript vs. TypeScript) is tied to this decision too.

## Decision

Not yet made. Full Stack (Frontend) should record the decision here once it's settled, along with the reasoning.

## Consequences

TBD once a decision is made.

See also: [Decisions](Decisions), [Teams](Teams)
