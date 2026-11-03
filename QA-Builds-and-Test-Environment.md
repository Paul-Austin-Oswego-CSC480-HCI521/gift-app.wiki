# QA builds and test environment

Parent page: [Team QA](Team-QA). Documents [issue #72](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/issues/72).

## Choose the build

| What you are testing | Where to open it |
| --- | --- |
| A change proposed in a pull request | The successful Netlify deploy preview for that PR's latest commit (steps below). |
| Smoke testing the latest deployed `main` | [Gift App on Netlify](https://gift-app-project.netlify.app/), after confirming the deployment matches `main`. |
| An individual component | [Shared Storybook](https://paul-austin-oswego-csc480-hci521.github.io/gift-app/); this does not verify the complete app. |

### Open a pull request preview

1. Open the requested PR from [Pull requests](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/pulls). Read its description, linked acceptance criteria, and testing notes.
2. On **Conversation**, find Netlify's latest bot comment or the deployment checks near the bottom. Open **Deploy Preview** / **Visit Preview** when the deployment succeeds. If only a details link is shown, open it and use the successful deploy's preview link.
3. Confirm that the deploy's commit matches the latest commit on the PR. Record the PR number, full commit SHA, and preview URL with your results. A new commit means the previous test result does not cover the new changes.
4. If the preview is pending, wait for completion. If it is failed, canceled, missing, or inaccessible, report an environment blocker to the build coordinator. Do not substitute the main site or an older preview and report the PR as tested. The coordinator or PR author can inspect the deploy log and arrange a retry or another identified build.

See [Reviewing Pull Requests](Reviewing-Pull-Requests) for leaving feedback and submitting a review.

### Get the latest build from main

1. Open the [repository README's Deployments section](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app#deployments) and follow the frontend link to [the shared app](https://gift-app-project.netlify.app/).
2. Compare the latest commit on [main](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/commits/main/) with the currently published production deploy in [Netlify deploys](https://app.netlify.com/projects/gift-app-project/deploys). Confirm its source branch is `main` and record its commit SHA. If a newer build is pending or failed, the public URL may still serve an older successful build.
3. If you cannot access deploy details, ask the build coordinator to confirm the published SHA. Record an older build by its actual SHA; do not label it the latest main build.
4. Open the confirmed site in a fresh browser session and run the smoke checks below before full testing. Record the URL, SHA, date/time, browser/OS, scope, and result.

## Before full testing

The build coordinator and feature owner should supply a handoff in the PR or QA test-run notes containing:

- Frontend URL and commit, plus the workflows ready to test and known limitations.
- For API-backed tests: reachable backend base URL and backend revision, required services, and confirmation that database connectivity and browser CORS are configured for this frontend.
- Test account roles, the private location of their credentials, the data set to use, and reset/recreate instructions.
- Relevant test cases, expected results, and any setup steps.

**Current boundary:** Netlify hosts the frontend at https://gift-app-project.netlify.app/, and the production site calls the Open Liberty backend on Render (`https://gift-app-rppl.onrender.com/gift-app/api`, health check `/gift-app/api/ping`) with Neon PostgreSQL. Test API-backed workflows on the production site, not on Netlify Deploy Previews: backend CORS allows only the production origin, so previews cannot log in or call the API. A sleeping Render instance can take about a minute to answer the first request, so wait and retry before reporting a failure. For local runs, `VITE_API_BASE_URL` falls back to `http://localhost:9080/gift-app`. A page loading or redirecting after login is still not evidence of successful authentication or a saved database change; confirm in the browser Network tab that requests reach the Render API. See [Deployment Target ADR](ADR-Deployment-Target) for details.

If accounts, data, or services are missing, record the affected workflow as **blocked**. Visual, navigation, and input checks may proceed with their limited scope recorded. Do not report blocked end-to-end cases as passed.

## Test accounts, data, and instructions

- **Shared accounts, data set, and reset procedure:** [issue #73](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/issues/73) tracks their setup and documentation. Until its handoff is available, ask the QA lead and Backend for the approved account/data set and reset instructions. Credentials belong in the team's agreed private channel, never public issues, screenshots, or this wiki. Use synthetic data; coordinate resets with other testers.
- **QA plan and test-run materials:** [QA Drive folder](https://drive.google.com/drive/folders/16LnTMFnFck3afqziX4xWzCSLs02L1Oap?usp=sharing) and [QA Testing Approach Plan](https://docs.google.com/document/d/1XVWmJOExEsamj6JSeBgX4Qn6Q4w30yun4ivTrr9qeLY/edit?usp=sharing). Request folder access from the QA lead if needed.
- **Manual smoke testing:** [checklist ticket #78](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/issues/78), with existing cases [page load #131](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/issues/131), [login inputs #132](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/issues/132), and [create-account navigation #134](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/issues/134). Follow each case's expected results; unavailable functionality is blocked.
- **Automated and component testing:** [Playwright for QA](Playwright-for-QA), [Storybook Guide](Storybook-Guide), and [GitHub Actions Guide](GitHub-Actions-Guide). Use the commands/configuration in the selected build's README for the tests that actually exist in that revision.

## Environment support

Contacts follow the existing [team roster](Teams).

| Need | Contact |
| --- | --- |
| Build URL/SHA, failed or missing preview, unavailable environment, unclear setup | **Build coordinator: Lin Thant ([@linthantaung-gif](https://github.com/linthantaung-gif))**, first contact to coordinate recovery with the owning team. |
| Test scope, test accounts/data handoff, blocked run, QA Drive access | **QA lead: Maureen Wang ([@mwangster](https://github.com/mwangster))**. |
| Backend/API/database availability, authentication setup, data reset support | **Backend**, focal point **TJ Tanner ([@ttanner04](https://github.com/ttanner04))**, coordinated through the build coordinator. |
| Frontend build or UI issue | PR author / **Frontend**, lead **Lauren Johnson ([@ljohnsonsf](https://github.com/ljohnsonsf))**. |
| GitHub access, permissions, integration settings | **GitHub admin: Shauna Keating ([@shkeating](https://github.com/shkeating))**. |

Report the blocker on the relevant PR or QA issue and notify the build coordinator and QA lead. Include the URL, PR/commit SHA, time and timezone, browser/OS, steps, expected/actual result, and a screenshot or sanitized error/deploy log. Exclude passwords, tokens, and personal data. State whether all testing or only a particular workflow is blocked.

If smoke testing reveals a critical blocker, stop full testing on that build, file a defect with the evidence and affected cases, and request triage from the QA lead and build coordinator. After recovery, confirm the new deployment SHA, repeat smoke checks, and record the retest result before resuming full testing.
