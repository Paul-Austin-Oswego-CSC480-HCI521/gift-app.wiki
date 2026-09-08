Open Liberty is strictly a backend Java runtime, meaning it is completely **unopinionated** about what frontend we use. It is designed to act as an API provider (using RESTful services via Jakarta EE and MicroProfile) that our frontend communicates with.

Because of this, there is no single "built-in" UI framework. However, based on official Open Liberty documentation, developer guides, and the Jakarta EE ecosystem, there are a few clear frontrunners that have the most documentation and community overlap.

### 1. React and Angular (Decoupled SPAs)

If we are building a modern Single Page Application (SPA) that communicates with an Open Liberty backend, **React** and **Angular** are the most documented choices.

* **Official Guides:** The Open Liberty project maintains official, step-by-step documentation explicitly for these two frameworks. They offer dedicated tutorials titled *"Consuming a RESTful web service with Angular"* and *"Consuming a RESTful web service with ReactJS"*.
* **How it works:** we build our Open Liberty app to serve JSON endpoints via JAX-RS, and run our React or Angular application as a completely separate Node.js project that fetches data from those endpoints.

### 2. Jakarta Faces / JSF (Server-Side Rendering)

If we do not want to build a separate frontend and instead want Open Liberty to render the HTML directly, **Jakarta Faces** (formerly JavaServer Faces or JSF) is the standard.

* **Support:** It is built directly into Open Liberty via the `faces` feature.
* **Ecosystem:** It is heavily documented within the broader Jakarta EE ecosystem. Developers commonly pair it with **PrimeFaces**, a massive UI component library specifically built for JSF that provides pre-built buttons, data tables, and forms.

### 3. IBM Carbon Design System (UI Component Library)

Since Open Liberty was created by IBM, many enterprise teams using Open Liberty pair it with the **Carbon Design System**.

* Carbon is IBM's open-source design system.
* It is extremely well-documented and provides ready-to-use UI components (buttons, navbars, data tables) that look highly professional.
* It has native implementations for **React, Angular, Vue, and Svelte**, making it an excellent UI toolkit to use on top of a chosen framework.
* It also has its own **official Web Components implementation** (`@carbon/web-components`, built on [Lit](https://lit.dev/)), which is framework-free — it works directly on top of option 4 below (Plain web components) instead of requiring React/Angular/Vue/Svelte at all.
* Carbon also ships an official **Figma library**, which the Usability team has enabled in our shared Figma file — see [Carbon Design System in Figma](Carbon-Design-System-in-Figma). Designing with the same components used in code is a big part of why this option was chosen: it keeps design-to-dev handoff and accessibility consistent across both sides.

### 4. Plain web components

Discussed informally in the front-end channel as a lighter-weight alternative that's closer to HTML but still component-based: [Custom Elements](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements), Shadow DOM, and `<template>` — no framework runtime, no build-step-mandatory component model. This is the option Carbon's Web Components implementation is built on top of.

**Decision (2026-09-04):** the team went with **Carbon via its Web Components implementation** — see [ADR: Frontend Framework](ADR-Frontend-Framework) for the full reasoning. It combines the smaller learning curve of option 4 (no framework mental model to learn) with the accessibility/design-token/theming benefits of option 3, without having to pick React/Angular first. The original "React + Carbon" recommendation below is kept for context (per our ADR convention of not deleting discarded options) but is no longer what we're building.

<details>
<summary>Original recommendation (superseded)</summary>

The most modern, highly documented approach, is to build a **React** using the **Carbon Design System** and have it fetch data from our Open Liberty REST APIs.

</details>