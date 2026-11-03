# Backend / Full Stack Team

Top-level home for the Backend (Full Stack) team's own documentation. Import your own docs, API references, and setup notes here as you produce them. The repository currently contains a separate Open Liberty/Maven backend and a Vite/Storybook frontend; they communicate over REST rather than being one combined Maven web application.

## Testing ownership

Per [ADR: Testing Ownership](ADR-Testing-Ownership), Back-End owns **API and database testing** — exercising the JAX-RS/Open Liberty REST layer and the Neon-hosted PostgreSQL database (see [ADR: Database](ADR-Database)) directly. QA owns end-to-end/SVT testing on top of this, using Playwright (see [Playwright for QA](Playwright-for-QA)). Backend's work is tracked on its own board view: [Backend board view](https://github.com/orgs/Paul-Austin-Oswego-CSC480-HCI521/projects/3/views/8).

## Current project state

- The backend uses Open Liberty, MicroProfile/JAX-RS patterns, Maven, and Java 21 as required by the project README.
- Current backend source and configuration live under `src/main/java/edu/oswego/csc480/rest/`, `src/main/liberty/config/`, and `src/main/resources/`.
- `mvn liberty:dev` starts the backend locally, normally at `http://localhost:9080`.
- The repository includes a root `Dockerfile` for local packaging and a `Dockerfile.render` used for production on Render (builds the WAR, includes the PostgreSQL driver, and omits the development-only `DBTest` endpoint).
- The frontend lives in `/frontend/` as a separate Node/Vite project and calls the backend through the configurable `VITE_API_BASE_URL` value.
- The backend is deployed on Render at `https://gift-app-rppl.onrender.com/gift-app/api` (health check `/gift-app/api/ping`), backed by Neon PostgreSQL, and the production Netlify frontend calls it. A sleeping instance can take about a minute to answer the first request. Setup and environment variables: [docs/render-deployment.md](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/docs/render-deployment.md).
- Storybook is built by GitHub Actions and hosted on GitHub Pages; the frontend application is hosted on Netlify. See [ADR: Deployment Target](ADR-Deployment-Target).

## Class materials: building with Open Liberty

From the "Building Cloud-Native Java Applications with Open Liberty" class session:

- **[Open Liberty](https://github.com/OpenLiberty/open-liberty)** is our application server: a fast, lightweight, fully open-source Java runtime, optimized for containers/Kubernetes, and compliant with Jakarta EE and MicroProfile. It implements the specs (database access, security, JSON processing, dependency injection, HTTP endpoints, etc.) so our application code doesn't have to.
- Configuration lives in a single `server.xml` file: enable only the features you need via `<featureManager>`, set host/port, point at your web app (WAR file). Liberty has sane defaults, so even a blank config will start.
- **Maven** is our build tool: compiles code, manages dependencies (declared in `pom.xml`, pulled from Maven Central), runs tests, and packages the app (typically as a WAR file). Standard project layout: `pom.xml` at the root, `src/main/java` for code, a `liberty` config folder, and the web app assets (HTML/JS/CSS) alongside.
- **Liberty Maven plugin** — downloads, installs, configures, and runs Liberty for you from one command. Its **dev mode** (`mvn liberty:dev`) is worth using from day one: it watches your files and automatically recompiles/redeploys on save, so there's no manual rebuild, redeploy, or restart. Works for container-based dev too.
- **Architecture: microservices, not a monolith.** Break components (UI, user management, etc.) into separately deployable services instead of one big WAR, so each can scale and be worked on independently by different people.
- **REST / JAX-RS** is how services talk to each other over HTTP — POST/GET/PUT/DELETE mapping to create/read/update/delete. JAX-RS is the Java API Open Liberty implements for writing and calling RESTful services; this is also how the front end fetches/updates data from us (see [ADR: Frontend Framework](ADR-Frontend-Framework) and the Open Liberty guides linked there).
- A hands-on starter/reference app that walks through all of the above: [microprofile-starter](https://github.com/ayoho/microprofile-starter) (from the IBM presenter) — worth working through before writing our own services.

## Local backend setup

From the repository root:

```bash
mvn liberty:dev
```

For the local PostgreSQL-backed setup, start PostgreSQL, create the `giftapp` database and the required development tables, and provide the password through `POSTGRES_PASSWORD`. The exact schema and connection settings must stay aligned with `src/main/liberty/config/server.xml` and the backend code. The root README is the source of truth for the current local database instructions.

## What might go here

- API/endpoint documentation (JAX-RS resources, request/response shapes). Frontend has written up what they expect from the backend (CORS for local dev, JWT header convention, env var conventions) at `/frontend/docs/api-expectations.md` in the repo — worth a read as you stand up services, and it's meant to be updated/corrected as real endpoints land, not treated as final.
- Data model / schema notes
- Open Liberty `server.xml` setup and local dev environment instructions (`mvn liberty:dev`)
- Decisions and conventions specific to backend code (see also [Decisions](Decisions) for project-wide ADRs like [ADR: Database](ADR-Database) and [ADR: Deployment Target](ADR-Deployment-Target))
- Testing notes that are backend-specific (coordinate with [QA](Team-QA))
- Production API, CORS, JWT, database, and deployment configuration once those decisions are finalized

## Git/GitHub practice

- [GitHub Skills: Introduction to GitHub](https://github.com/skills/introduction-to-github) — interactive, hands-on, ties into how we actually work in this repo. See [Branching and Pull Requests](Branching-and-Pull-Requests) for our specific conventions once you're comfortable with the basics.
- [git-town](https://www.git-town.com/) — once you're comfortable with the basics, this is worth installing. It automates the repetitive parts of working in feature branches (branching off `main`, keeping your branch in sync as `main` moves, shipping it once the PR merges), which is a real time-saver once you're context-switching between several branches. See [Branching and Pull Requests](Branching-and-Pull-Requests) for the full workflow it fits into.

## Team roster

See [Teams](Teams) for the current roster, focal point, and GitHub handles.

See also: [Teams](Teams), [Team Workflow](Team-Workflow), [About](About), [ADR: Testing Ownership](ADR-Testing-Ownership), [ADR: Database](ADR-Database)
