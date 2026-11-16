# Playwright for QA

[Playwright](https://playwright.dev/) runs a browser and carries out steps a person might take,
such as filling in a form and clicking a button. An **end-to-end (E2E) test** is a repeatable script
that checks a flow like logging in.

The E2E setup currently lives on `feature/60-playwright-readiness`, not `develop`. Its tests use
**mocked data**: prepared responses stand in for the backend. That lets you check frontend behavior
without starting the Java backend or database. These tests do not yet verify the full system against
the real backend.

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
   select `feature/60-playwright-readiness` (type its name into the search box if needed). Once the
   setup is merged, you can instead select a branch that includes it. The screenshot shows `develop`
   as an example; it does not yet contain this setup.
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

To run only the existing login tests, type `npx playwright test login` in the same terminal. If a
test fails, read the error and the name of the test in the terminal output; ask a teammate for help
if it is unclear. To return to the whole suite, run `npm run test:e2e` again.

## Try Codegen

**Codegen** is Playwright's test generator. It opens a browser and records your clicks and typing
as code, which you can copy and adapt into a test. Read the
[official Playwright Codegen guide](https://playwright.dev/docs/codegen) for a visual walkthrough.

Codegen opens graphical windows; a browser-based Codespace terminal does not automatically provide
a graphical desktop. You can still write and run the headless tests in your Codespace as described
above. To use Codegen, use a local checkout with Node, the frontend dependencies, and Playwright's
Chromium installed, or an environment with a graphical display.

In a terminal in `frontend/`, start the app with `npm run dev` and leave it running. Open a second
terminal in `frontend/` and run:

```bash
npx playwright codegen http://localhost:5173
```

Click through the page in the browser, then copy the generated steps into a test file and add checks
for what should happen. Codegen does **not** automatically use the project's mocked API or sign-in
fixture while recording, so a flow requiring the backend or login may not work during recording.
When adapting the generated code, import the shared fixture described below so the saved test uses
the mock API.

## Write your first test

A **test file** contains steps and checks; an **assertion** checks that the result is what you
expected. To try one based on the existing login test:

1. In the Codespace Explorer, open `frontend`, then `e2e`. Create a file there named
   `qa-login.spec.js`.
2. Paste the following into the file and save it:

   ```js
   import { test, expect } from "./fixtures/index.js";

   test("logs in and shows the dashboard", async ({ page }) => {
     await page.goto("/");
     await page.getByTestId("login-email-input").locator("input").fill("test@example.com");
     await page.getByTestId("login-password-input").locator("input").fill("password123");
     await page.getByTestId("login-submit-button").click();
     await expect(page).toHaveURL(/\/dashboard$/);
     await expect(page.getByTestId("dashboard-page")).toBeVisible();
   });
   ```

3. In the terminal, from `frontend/`, run `npx playwright test qa-login`. A passing result means
   the mocked login reached the dashboard and the dashboard was visible. This duplicates an existing
   test, so delete the practice file when you're done.

The first line imports the project's shared **fixture** (reusable test setup). It supplies the mocked
API automatically. `page.goto` opens a page, the `fill` and `click` lines interact with it, and
`expect` checks the result. For a real contribution, put new tests in
`frontend/e2e/<feature>.spec.js` and import `test` and `expect` from `./fixtures/index.js`, not
directly from Playwright.
For changes you intend to share, create a feature branch and open a pull request; see
[Branching and Pull Requests](Branching-and-Pull-Requests).

Use an accessible role or label when its name is stable, and `data-testid` as the fallback. For
repeated items, use a stable data id rather than a list position. See
[Test Hooks (data-testid) Convention](Test-Hooks-data-testid-Convention) for naming and Carbon input
details. The login spec shows filling Carbon inputs, submitting the form, and checking the resulting
page.

The shared setup uses Storybook data from `frontend/src/mocks/`. For a test that needs a different
response, import `mockApi` from `./fixtures/index.js` and call it before `page.goto()`. For tests
that need an already signed-in user, import `signIn` and call `await signIn(page)` before
`page.goto()`; it supplies the login token. Don't call `signIn` in a test of login itself. See
[E2E Testing with Playwright](E2E-Testing-with-Playwright) for examples.

## Find results and debug

To open the HTML report from the last run, use:

```bash
npx playwright show-report
```

In a Codespace, open the forwarded link shown in the terminal or the **Ports** tab in the editor.
Stop the report server with `Ctrl+C` in the terminal when you're finished.

The feature branch adds an `e2e` job to the frontend workflow for pull requests targeting `main` or
`develop`; that job is not yet on `develop`. It installs Chromium, runs `npm run test:e2e`, and
uploads `frontend/playwright-report/` as the `playwright-report` artifact for 7 days. An artifact
is a file bundle attached to a GitHub Actions run. To find it, open the repository's **Actions** tab,
select the workflow run, and download **playwright-report** from its artifacts. Open `index.html`
in the downloaded report. Playwright captures a trace on the first retry; a trace lets you step
through what happened in the browser.

Testing against the real backend and a seeded database may be a later effort. For the current
mock-based setup and complete commands, see the repository's
[E2E README](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/feature/60-playwright-readiness/frontend/e2e/README.md)
and [login spec](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/feature/60-playwright-readiness/frontend/e2e/login.spec.js).
