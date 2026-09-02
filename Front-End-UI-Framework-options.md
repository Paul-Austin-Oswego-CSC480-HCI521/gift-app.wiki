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
* It has native implementations for React, Angular, Vue, and Svelte, making it an excellent UI toolkit to use on top of our chosen framework.

**Recommendation:**
The most modern, highly documented approach, is to build a **React** using the **Carbon Design System** and have it fetch data from our Open Liberty REST APIs.