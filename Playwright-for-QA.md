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

## Use a Codespace to write and run tests

You can create and run these tests entirely in a Codespace. Because the shared test fixture mocks API
responses, you do not need to start the Java backend or database, or configure API secrets. Open a
Codespace for a branch containing the E2E setup, then run these commands in its terminal:

```bash
cd frontend
npx playwright install chromium
npm run test:e2e
```

Install Chromium once per Codespace. `npm run test:e2e` starts the Vite dev server for you. The same
commands work from a local clone with Node installed. To pick tests and inspect their steps in a
browser UI, run `npm run test:e2e:ui`. To record browser actions and get locator suggestions, start
the app with `npm run dev`, then run:

```bash
npx playwright codegen http://localhost:5173
```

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
