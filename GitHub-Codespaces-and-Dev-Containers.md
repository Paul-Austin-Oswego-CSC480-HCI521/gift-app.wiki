# GitHub Codespaces and Dev Containers

Parent page: [About](About)

The repo ships a [`.devcontainer/devcontainer.json`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.devcontainer/devcontainer.json) so anyone can get a fully working dev environment — Java 21, Maven, Node.js, and the frontend's dependencies already installed — with one click, regardless of what OS their laptop runs. This closes the gap where a teammate couldn't get the local dev environment running at all on Linux.

## What you get for free

GitHub gives every account (student or not) a monthly quota of free Codespaces usage (core hours + storage). Students in the [GitHub Student Developer Pack](GitHub-Education-and-Copilot) get an increased quota on top of the standard free tier. You don't need to configure anything to get the free tier — it's available by default on this repo since it's public.

A Codespace is a cloud dev environment: your own container, running the config in `.devcontainer/`, that you connect to either in the browser or from VS Code Desktop. Nothing is installed on your own machine other than a browser (or VS Code, if you connect from the desktop app).

## Launching a Codespace

1. On the [repo page](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app), click the green **Code** button.
2. Switch to the **Codespaces** tab.
3. Click **Create codespace on `main`** (or on your feature branch, if you already pushed one).
4. Wait for the container to build the first time (subsequent starts are much faster, since the image is cached). This installs Java 21 + Maven and Node.js 22, then runs `npm install` in `frontend/` automatically.
5. Once it's ready, you land in a VS Code environment (in the browser, or in the desktop app if you connect it) with the repo already open.

## What's already set up

- **Java 21 + Maven** — `mvn liberty:dev` works immediately from the integrated terminal.
- **Node.js 22 + npm**, with `frontend/`'s dependencies already installed — `npm run dev` and `npm run storybook` (from inside `frontend/`) work immediately.
- **Forwarded ports**, so links show up automatically in VS Code's Ports tab as soon as something is listening:
  - `5173` — Vite dev server (`npm run dev`)
  - `6006` — Storybook (`npm run storybook`)
  - `9080` — Open Liberty (`mvn liberty:dev`)
- Useful VS Code extensions (Java pack, ESLint, Prettier, XML) are pre-installed.

## Things to still do yourself

- The backend reads the database password from a `POSTGRES_PASSWORD` environment variable via a `server.env` file next to `server.xml` (see the root [README](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app#build-and-run-locally)) — that secret isn't baked into the container, so create that file inside the Codespace. Shauna so far has not needed to run the backend at all so this may not be an issue.
- Codespaces auto-stop after a period of inactivity (and can be deleted from the **Codespaces** tab under your account, or from the repo's Code button) to avoid burning through your free quota.

## Why a dev container instead of just docs

The root [`Dockerfile`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/Dockerfile) packages the *built app* into a minimal Open Liberty runtime image for deployment — it doesn't include Maven, Node, or any dev tooling, so it isn't a good base for day-to-day development. The dev container is a separate, tooling-focused image built for editing/running the project live (`mvn liberty:dev`, `npm run dev`), not for packaging/shipping it.

See also: [About](About), [Team Backend](Team-Backend), [Team Front-End](Team-Front-End)
