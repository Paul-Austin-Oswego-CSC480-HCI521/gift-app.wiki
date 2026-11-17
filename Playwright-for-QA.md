# Playwright for QA

[Playwright](https://playwright.dev/) runs a real browser through user flows and checks the results.
The repository has two separate end-to-end (E2E) suites: a **mocked suite** for fast, reliable
frontend checks, and a **live suite** for flows that must use the real backend and database.

The setup and starter tests are introduced in [PR #242](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/pull/242).
While that PR is open, create a Codespace from its `feature/60-playwright-readiness` branch. After it
is merged, use a branch that includes the setup. The PR's
[E2E README](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/feature/60-playwright-readiness/frontend/e2e/README.md)
explains the fixtures and test conventions; the
[candidate tests guide](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/feature/60-playwright-readiness/frontend/e2e/CANDIDATE-TESTS.md)
walks through recording and saving a test.

Playwright complements, rather than replaces:

- **Vitest** for frontend logic and component tests.
- **Storybook tests** for story rendering, accessibility, and story interactions.
- **Backend tests** for API and database behavior.

See [ADR: Testing Ownership](ADR-Testing-Ownership) for team responsibilities and
[E2E Testing with Playwright](E2E-Testing-with-Playwright) for the frontend test walkthrough.

## Set up a Codespace

1. Open the [Gift App repository](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app),
   select a branch that contains PR #242, then choose **Code > Codespaces > +**.
2. Wait for setup to finish. The dev container installs Node.js 22, frontend dependencies, and
   Playwright's Chromium browser and system dependencies automatically.
3. Open **Terminal > New Terminal** and check the mocked suite:
   ```bash
   cd frontend
   npm run test:e2e
   ```
   The initial suite has 8 tests. These tests use a fake API; no Java backend, database, or account
   credentials are needed.

If you already had a Codespace before the setup was added, rebuild it with **Rebuild Container** from
the command palette (`Ctrl+Shift+P` or `Cmd+Shift+P`) so it picks up the dev container changes.

## Mocked tests: run and record

Put ordinary frontend-flow tests in `frontend/e2e/`. The API is mocked for every test, so runs are
repeatable and do not change real data. The main Playwright config only discovers tests in `e2e/`;
the live suite is kept out of CI.

From `frontend/`, use:

```bash
npm run test:e2e                  # all mocked tests, headless; starts Vite automatically
npx playwright test login         # only tests whose names/files match "login"
npm run test:e2e:ui                # choose tests and step through them in UI mode
npm run test:e2e -- --headed       # show the browser while tests run
npm run record -- --list           # list the ready-made recording scenarios
npm run record -- people           # record a mocked, signed-in People-page flow
npm run record -- people --url=/upcoming-dates
npx playwright show-report         # open the last HTML report
```

In a Codespace, recorded browser windows appear in its virtual desktop. Open the **Ports** tab,
select port **6080** ("Desktop (noVNC)"), click **Connect**, and enter `vscode`. Keep that desktop
tab open, then run `npm run record -- <scenario>` in a terminal in `frontend/`. The app, fake API,
and Playwright Inspector start for you. Click **Record** in the Inspector, interact with the app,
and use its assertion tools to add at least one check. The terminal prints a test scaffold; copy
that scaffold and the recorded `await` steps into a new `e2e/<feature>.spec.js` file.

For detailed recording instructions and troubleshooting, follow
[Record your first test](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/feature/60-playwright-readiness/frontend/e2e/CANDIDATE-TESTS.md#record-your-first-test).
It also explains how to copy code from the virtual desktop if its clipboard does not paste directly
into VS Code.

Import `test` and `expect` from `./fixtures/index.js` so the test uses the mocked API. Use
`signIn(page)` before `page.goto()` when the test needs an already signed-in user; do not use it to
test login. Call `mockApi(page, overrides)` before navigation to simulate errors, empty responses,
or delays. Prefer accessible roles and labels; use stable `data-testid` hooks when needed, especially
for repeated items and Carbon controls. For Carbon text inputs, the test id is on the wrapper, so
fill the nested input, e.g.:

```js
await page.getByTestId("login-email-input").locator("input").fill("test@example.com");
```

Run the new test by name and then run the full suite before opening a PR:

```bash
npx playwright test people-profile
npm run test:e2e
```

## Live tests: real service and database

Tests that verify real login, database persistence, or real authorization belong in
`frontend/e2e-live/`, not `e2e/`. The live suite uses the deployed application and real backend; it
can be affected by service availability and shared test data. It is run manually, not in CI, and the
backend is expected to be reliably awake at **8pm EST**.

Ask a developer for the shared test account, then set `LIVE_TEST_EMAIL` and `LIVE_TEST_PASSWORD` in
your terminal environment. Never put credentials in a test or commit them. From `frontend/`:

```bash
npm run test:e2e:live
npm run record:live
npx playwright show-report playwright-report-live
```

If the live setup cannot wake the backend, report the run as **blocked**, not as a test failure.
Record the site URL, commit SHA, date/time, and result. Live tests share an account and database:
they run one at a time without retries, and must clean up any data they create. See the
[live testing README](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/feature/60-playwright-readiness/frontend/e2e-live/README.md)
before running or adding one. `npm run test:e2e:all` runs the mocked suite and then the live suite;
use it only when you intend to run both.

## CI results and reports

The frontend workflow runs the mocked E2E suite for pull requests targeting `main` or `develop`.
It also checks test IDs and enforces that workflows and the main Playwright config cannot reach
`e2e-live/`. CI never runs against the live service. On a failed run, download the
`playwright-report` artifact from the Actions run and open `index.html`; a failed test's first retry
also captures a trace that can be inspected step by step.

For more information about other frontend test layers, see
[Frontend Testing](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/feature/60-playwright-readiness/frontend/docs/frontend-testing.md).
