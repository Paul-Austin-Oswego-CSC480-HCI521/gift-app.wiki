# E2E Testing with Playwright

End-to-end tests exercise user flows through the frontend pages in a browser. The API is mocked, so
you do not need the Java backend, a database, or secrets. Use unit tests for logic and component
behavior; use Storybook tests for story rendering, accessibility, and any story interactions.

## Run the tests

From `frontend/`, install Chromium once and run the suite:

```bash
npx playwright install chromium
npm run test:e2e
```

For interactive debugging, use `npm run test:e2e:ui`. To record browser actions and get locator
suggestions, use `npx playwright codegen http://localhost:5173`. To open the HTML report from the
last run, use `npx playwright show-report`. In CI, download the `playwright-report` artifact and open
`index.html`; failed-then-retried tests include a trace you can step through.

## Where tests and fixtures live

```text
e2e/
  fixtures/
    index.js
    api.js
    auth.js
  login.spec.js
  dashboard.spec.js
```

Add a test as `e2e/<feature>.spec.js`. Import `test` and `expect` from
`./fixtures/index.js`, not directly from Playwright, so each test gets the mocked API.

The shared `mockApi(page)` fixture uses Storybook data from `src/mocks/dashboard-user.js` and
`src/mocks/people.js`. To override a response in one test, call `mockApi` before `page.goto()`:

```js
await mockApi(page, { login: { status: 401, body: { message: "Unauthorized" } } });
```

To mock another endpoint, add its route in `e2e/fixtures/api.js` and its data under `src/mocks/` so
Storybook can reuse it.

Most tests do not need to exercise login. `signIn(page)` from the same fixtures seeds the token in
`sessionStorage`; call it before navigating to a page that requires a signed-in user. Tests of the
login flow should navigate to `/` without calling `signIn`.

## Write your first test

The login spec is a useful starting point. It opens the login page, fills the Carbon inputs through
their shadow roots, submits, and checks that the dashboard appears:

```js
import { test, expect } from "./fixtures/index.js";

test("logs in and lands on the dashboard", async ({ page }) => {
  await page.goto("/");
  await page.getByTestId("login-email-input").locator("input").fill("test@example.com");
  await page.getByTestId("login-password-input").locator("input").fill("password123");
  await page.getByTestId("login-submit-button").click();

  await expect(page).toHaveURL(/\/dashboard$/);
  await expect(page.getByTestId("dashboard-page")).toBeVisible();
});
```

For a failed login, call `mockApi(page, { login: { status: 401, body: { message: "Unauthorized" } } })`
before `page.goto("/")`, then assert that the login error banner appears. See the repository's
[login spec](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/feature/60-playwright-readiness/frontend/e2e/login.spec.js)
and [test-hook convention](Test-Hooks-data-testid-Convention) for more examples.

These tests currently use mocked APIs. Running end-to-end tests against the real backend and a seeded
test database is a possible later effort. For the unit and Storybook test layers, see the repository's
[frontend testing guide](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/feature/60-playwright-readiness/frontend/docs/frontend-testing.md).
