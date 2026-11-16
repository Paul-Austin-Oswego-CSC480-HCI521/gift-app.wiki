# Playwright for QA

Playwright runs browser tests that follow user flows through the frontend. The current E2E tests use a
mocked API, so they check frontend behavior without starting the Java backend or database. They are
not yet full system-verification tests against the live backend.

Playwright complements, rather than replaces:

- **Vitest** — frontend logic and component tests.
- **Storybook tests** — story rendering, accessibility, and any story interactions.
- **Backend tests** — API and database behavior.

See [ADR: Testing Ownership](ADR-Testing-Ownership) for the team responsibilities and
[E2E Testing with Playwright](E2E-Testing-with-Playwright) for the frontend test walkthrough.

## Start a Codespace

A **repository** (repo) is the project's collection of files on GitHub. A **Codespace** is your own
development environment in the cloud: it opens the repo in a browser-based editor, so you can edit
files and run commands without installing the project on your computer. A **branch** is a separate
line of work in the repo.

1. Sign in to GitHub and open the [Gift App repository](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app).
2. Above the file list, use the branch dropdown (the button showing the current branch name) to
   select a branch that contains the E2E setup. The setup is on `feature/60-playwright-readiness`;
   use that branch until it is merged into your working branch. The branch shown in the screenshot
   is an example, not necessarily the branch with the tests.
3. Click the green **Code** button and select the **Codespaces** tab. Click the **+** button
   (or **Create codespace on ...**), and check that the displayed branch is the one you selected.

   ![The GitHub Code menu with the Codespaces tab selected and the plus button for creating a Codespace](https://raw.githubusercontent.com/wiki/Paul-Austin-Oswego-CSC480-HCI521/gift-app/Playwright-QA-create-codespace.png)

4. Wait for the Codespace to open and finish setting up. You'll see an editor with the project files
   in the left-hand Explorer. The initial setup installs the frontend dependencies.
5. In the editor, choose **Terminal > New Terminal**. A terminal is the panel where you type
   commands; press Enter after each command below. See
   [GitHub Codespaces and Dev Containers](GitHub-Codespaces-and-Dev-Containers) for more detail.

## Run the tests

You can create and run these tests entirely in the Codespace. Because the shared test fixture mocks
API responses, you do not need to start the Java backend or database, or configure API secrets. In
the terminal, type:

```bash
cd frontend
npx playwright install --with-deps chromium
npm run test:e2e
```

`cd frontend` moves the terminal into the frontend folder. Install Chromium and its system
dependencies once per Codespace; `npm run test:e2e` starts the Vite dev server and runs the tests
without opening a browser window. Read the terminal output to see which tests passed or failed.

The same tests can also run from a local clone with Node installed. Playwright's UI mode
(`npm run test:e2e:ui`) and Codegen open graphical windows and need a graphical display. For
Codegen, first start the app with `npm run dev`, then run this in another terminal:

```bash
npx playwright codegen http://localhost:5173
```

Codegen does not automatically use the test fixtures; import the shared fixture in your saved test.
For Codespace setup and usage limits, see
[GitHub Codespaces and Dev Containers](GitHub-Codespaces-and-Dev-Containers).

## Write and debug a test

Tests live in `frontend/e2e/` as `*.spec.js`. Start from `login.spec.js` or add a new
`e2e/<feature>.spec.js`. Import `test` and `expect` from `./fixtures/index.js`, not directly from
Playwright; this shared fixture provides the mocked API for every test.

Use an accessible role or label when its name is stable, and `data-testid` as the fallback. For
repeated items, use a stable data id rather than a list position. See
[Test Hooks (data-testid) Convention](Test-Hooks-data-testid-Convention) for naming and Carbon input
details. The login spec shows filling Carbon inputs, submitting the form, and checking the resulting
page.

The `mockApi(page)` fixture uses shared Storybook data from `frontend/src/mocks/`. Override a route
before navigating when testing an error or other response. For tests that need a signed-in user,
call `signIn(page)` before `page.goto()`; it seeds the app's `sessionStorage` token. Login tests
should not call `signIn`.

To open the HTML report from the last local run, use:

```bash
npx playwright show-report
```

In CI, the `e2e` job runs on pull requests targeting `main` or `develop`. It installs Chromium, runs
`npm run test:e2e`, and uploads `frontend/playwright-report/` as the `playwright-report` artifact
for 7 days. Playwright captures a trace on the first retry; download the report artifact and open
`index.html` to inspect results and available traces.

Testing against the real backend and a seeded database may be a later effort. For the current
mock-based setup and complete commands, see the repository's
[E2E README](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/feature/60-playwright-readiness/frontend/e2e/README.md)
and [login spec](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/feature/60-playwright-readiness/frontend/e2e/login.spec.js).
