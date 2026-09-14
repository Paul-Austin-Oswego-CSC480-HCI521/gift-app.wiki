# Storybook Guide

## [gift-app storybook](https://paul-austin-oswego-csc480-hci521.github.io/gift-app/ )
Our live story is continuously deployed via github pages to https://paul-austin-oswego-csc480-hci521.github.io/gift-app/ 

A beginner-friendly introduction to Storybook for the gift-app frontend, written for full-stack and QA folks who haven't used it before, not just frontend specialists.

## What is Storybook, and why do we have it?

Storybook is a tool that lets you view and interact with individual UI components in isolation, outside of the actual running app. Think of it as a "component playground."

Normally, to see what a button, form field, or card looks like, you'd have to run the whole app, navigate to the right page, and get the app into the right state (logged in, cart has items, etc.). Storybook skips all of that. Each component gets its own "story", a small file that says "render this component, with these example props", and you can view it instantly in a browser tab.

For gift-app specifically, this matters because:

- **Frontend devs** can build and test a component (like a gift card tile or wishlist item) without wiring up the backend first.
- **QA** can test edge cases directly, a gift card with a very long title, a broken image, an empty wishlist state, without needing to manually create that data in a real account.
- **Everyone** gets a shared, browsable reference of what components exist and how they're supposed to look/behave, which is useful for accessibility (WCAG) review too.

## Where it lives in this repo

Storybook is set up inside the `frontend/` folder (the separate Node/Vite project using Carbon Web Components). It is **not** part of the Java/Open Liberty backend, you don't need Maven, Java, or the backend running to use it.

```
gift-app/
└── frontend/
    ├── .storybook/       # Storybook configuration
    ├── src/
    │   └── components/   # Components + their .stories files live here
    └── package.json
```

## Prerequisites

- [Node.js](https://nodejs.org/) (check `frontend/package.json` for the exact version expected)
- npm (comes with Node)
- The repo cloned locally:
  ```
  git clone https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app.git
  cd gift-app/frontend
  ```

## Running Storybook locally

From inside the `frontend/` folder:

```
npm install
npm run storybook
```

This starts a local dev server (Storybook will tell you the URL in the terminal, usually something like `http://localhost:6006`) and opens automatically in your browser. Leave that terminal running, it live-reloads as files change, similar to how `mvn liberty:dev` works for the backend.

> If `npm run storybook` doesn't work, check the `"scripts"` section of `frontend/package.json`, the exact command name can vary by project setup.

## Building and deploying Storybook

The repository includes a static Storybook build command:

```
npm run build-storybook
```

Run it from `frontend/`. The generated site is written to `frontend/storybook-static/`. This output directory is temporary and should not be committed.

Storybook is deployed to GitHub Pages by the workflow at [`.github/workflows/storybook-pages.yml`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/.github/workflows/storybook-pages.yml). The workflow:

- installs dependencies with `npm ci` using `frontend/package-lock.json`;
- runs `npm run build-storybook` from `frontend/`;
- uploads `frontend/storybook-static` as the Pages artifact; and
- deploys the artifact with the official GitHub Pages actions.

### GitHub Pages setup

The repository administrator must enable Pages once:

1. Open the repository on GitHub and go to **Settings → Pages**.
2. Set **Source** to **GitHub Actions**.
3. Open the **Actions** tab and select **Deploy Storybook to GitHub Pages** to view the build and deployment status.

The published URL appears in the workflow summary and under **Settings → Pages**, usually in this form:

```
https://<owner>.github.io/<repository>/
```

### Branches and pull requests

The workflow runs on pushes to both `feature/ui-start` and `main`, and it can also be started manually with **Actions → Deploy Storybook to GitHub Pages → Run workflow**. A push to `feature/ui-start` is useful for testing the setup before merging the frontend work. After the pull request is merged, pushes to `main` keep the published Storybook current.

GitHub Pages has one published site per repository. A deployment from a feature branch can replace the currently published Storybook while it is being tested, so confirm the branch and workflow run before sharing the Pages URL. The workflow itself should be merged into `main` for the long-term deployment configuration to remain available on the default branch.

## Finding your way around the Storybook UI

When it opens, you'll see three main areas:

1. **Sidebar (left):** A tree of every component that has stories, grouped by folder/category. Click any item to view it.
2. **Canvas (center):** A live, interactive render of the selected component. You can actually click buttons, type in fields, etc.
3. **Controls panel (bottom):** Lets you change the component's props on the fly, e.g., switch a button from "primary" to "danger" variant, or toggle a checkbox from unchecked to checked, without touching any code.

There's usually also a **"Docs"** tab per component showing auto-generated documentation (prop types, descriptions) alongside the live example.

## What a "story" actually is

A story is just a small file that lives next to the component, usually named `ComponentName.stories.js` (or `.jsx`/`.ts`). Each story describes one specific way to render that component. For example, a gift card component might have stories for:

- `Default` a normal gift card with a title, image, and price
- `LongTitle` same card, but with an unusually long title, to check text wrapping
- `NoImage` what it looks like when the image fails to load
- `OnSale` with a discount badge showing

You don't need to write stories to *use* Storybook, you can browse and test existing ones just by running it and clicking around. Writing new stories comes later, once you're adding or changing components yourself.

## How QA can use this

- **Visual review:** Check that a component actually matches the design (e.g., against Figma/Carbon Design System specs) without needing a full app build.
- **Edge case testing:** Use the Controls panel to push props into unusual states (empty strings, very long text, missing data) and see how the component reacts, without needing to manufacture that data in a real database.
- **Accessibility checks:** Many Storybook setups include an "Accessibility" addon tab that flags contrast issues, missing labels, etc. per component, worth checking for our WCAG requirement.
- **Bug reports:** If something looks wrong, you can link directly to the specific story (Storybook gives each one its own URL) instead of describing steps to reproduce in the full app.

## How full-stack devs can use this

- Build and sanity-check a new UI component before it's wired up to a real API call.
- Reference existing stories as documentation when you need to know "what props does this component expect?"
- Add a new story whenever you add or meaningfully change a component, so it stays covered for the next person (frontend, QA, or future you).

## Common issues

| Problem | Likely cause |
|---|---|
| `npm run storybook` fails immediately | Run `npm install` first, or check you're inside `frontend/`, not the repo root |
| Storybook opens but a component is missing | It doesn't have a `.stories` file yet, that's expected for newer components |
| Port already in use | Another Storybook instance (or something else) is already running on that port; stop it or Storybook will usually offer the next free port automatically |

## Where to go next

- [Carbon Design System in Figma](Carbon-Design-System-in-Figma) for the design specs components should match
- [Team Front-End](Team-Front-End)
- [Team QA](Team-QA)
- Official [Storybook docs](https://storybook.js.org/docs) for anything not covered here

*This page is a living doc, if something's out of date once we lock in our actual Storybook config/scripts, please correct it.*

See also: [Team Front-End](Team-Front-End), [Team QA](Team-QA), [Carbon Design System in Figma](Carbon-Design-System-in-Figma)
