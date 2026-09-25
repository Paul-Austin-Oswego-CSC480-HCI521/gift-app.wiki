# Playwright for QA (System Verification Testing)

A beginner-friendly introduction to [Playwright](https://playwright.dev/) for QA, written for people with little or no coding experience. Per [ADR: Testing Ownership](ADR-Testing-Ownership), Playwright is the team's tool for end-to-end (E2E) tests, alongside Vitest for frontend unit/component tests.

## What Playwright is, and why QA uses it

Playwright drives a real browser (Chromium, Firefox, or WebKit) through an actual user workflow: it clicks buttons, fills forms, and waits for pages to load, exactly like a person would. That makes it a good fit for **System Verification Testing (SVT)** as described in [Team QA](Team-QA): SVT's job is to confirm an end-to-end flow works — front end, through the JAX-RS backend, to the database, and back — not to test every possible combination. A Playwright test is a scripted version of exactly that flow (e.g. log in, add a gift, confirm it shows up on the wishlist), so QA can re-run the same end-to-end check on demand instead of clicking through it by hand every time.

Playwright complements, it doesn't replace:
- **Vitest** (frontend unit/component tests, owned by Front-End) — Vitest checks one component in isolation; Playwright checks the whole running app.
- **Storybook + Happo** (visual regression, owned by Front-End, see [Storybook Guide](Storybook-Guide)) — those check what a component *looks like*; Playwright checks what happens when you *use* it.
- **Backend API/database tests** (owned by Back-End) — those test the REST layer and database directly; Playwright tests them indirectly, through the UI, the way a real user would.

## The easiest way to try it: use a Codespace

You do not need to install Node.js or set up the repo on your own computer to get started. See [GitHub Codespaces and Dev Containers](GitHub-Codespaces-and-Dev-Containers) — the repo's devcontainer already has Node 22 ready to go. Open a Codespace, then run the commands below from its integrated terminal. This is the recommended path if you're new to this or don't want to install anything locally.

## Getting started

From inside a Codespace (or a local clone with Node installed), from the `frontend/` folder:

```
npm install
npm init playwright@latest
```

This installs Playwright and its browser binaries, and asks you a few setup questions (defaults are fine to accept). Once set up, run the test suite with:

```
npx playwright test
```

## The beginner-friendly way to write a test: Codegen

You don't need to hand-write test code to get started. Playwright's **Codegen** tool records your clicks and typing as you use the real app in a browser, and turns them into a test script automatically:

```
npx playwright codegen http://localhost:5173
```

(Point it at whatever URL the app is running on — `5173` is the frontend's default Vite dev server port, see [Team Front-End](Team-Front-End).) A browser window opens; click through the workflow you want to test (e.g. log in, add a gift, check the wishlist), and Codegen writes the corresponding script for you in a separate window as you go. Save that script under `frontend/tests/` (or wherever the team's Playwright config points) and it becomes a re-runnable test.

## Debugging a failing test: the Trace Viewer

When a test fails, Playwright can record a full **trace** — screenshots, DOM snapshots, and a timeline of every action — so you can see exactly what happened without re-running anything:

```
npx playwright show-report
```

or open a specific trace file with:

```
npx playwright show-trace trace.zip
```

This opens an interactive, step-by-step viewer in your browser: click any step in the timeline to see exactly what the page looked like at that moment. This is usually the fastest way to understand *why* a test failed, without reading code.

## Where to learn more

- [Playwright: Getting Started](https://playwright.dev/docs/intro) — the official quickstart, matches the steps above in more detail.
- [Playwright: Codegen](https://playwright.dev/docs/codegen) — full docs on the record-your-clicks tool introduced above.
- [Playwright: Trace Viewer](https://playwright.dev/docs/trace-viewer) — full docs on debugging failed runs.
- [Playwright: Writing Tests](https://playwright.dev/docs/writing-tests) — once you're ready to read/tweak a generated script rather than only recording new ones.
- [Playwright YouTube channel](https://www.youtube.com/@Playwrightdev) — official short video walkthroughs, including a beginner-oriented getting-started series.

## Where this fits in CI

Playwright is not yet wired into the repo's GitHub Actions workflows — that's tracked as an open item under [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline). See [GitHub Actions Guide](GitHub-Actions-Guide) for how the existing workflows (Storybook, Happo) work today, as a preview of where a Playwright job would eventually plug in.

See also: [Team QA](Team-QA), [ADR: Testing Ownership](ADR-Testing-Ownership), [GitHub Codespaces and Dev Containers](GitHub-Codespaces-and-Dev-Containers), [Storybook Guide](Storybook-Guide)
