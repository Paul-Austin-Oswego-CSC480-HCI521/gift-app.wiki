# QA Team

Top-level home for the Quality Assurance team's own documentation. Import your own docs, test plans, and process notes here as you produce them.


## Getting a testable build

See [QA builds and test environment](QA-Builds-and-Test-Environment) for PR previews, main builds, test resources, and support contacts.

Build coordinator: Lin Thant (@linthantaung-gif).
QA lead: Maureen Wang (@mwangster).

## Testing ownership

Per [ADR: Testing Ownership](ADR-Testing-Ownership) (decided 2026-09-25), QA owns **user workflows, regression runs, load/stress testing, and system verification (SVT)** — the cross-cutting, end-to-end layer, sitting on top of Front-End's component/visual tests and Back-End's API/database tests. The team is standardizing on **Playwright** for end-to-end tests; see [Playwright for QA](Playwright-for-QA) for a beginner-friendly setup guide aimed specifically at SVT use.

QA's work is tracked on the QA-filtered view of the Gift App F26 Project board: [QA board view](https://github.com/orgs/Paul-Austin-Oswego-CSC480-HCI521/projects/3/views/12) (migrated from Trello — see [GitHub Issues and Projects](GitHub-Issues-and-Projects)).

## Class materials: SVT & testing fundamentals

From Rumana Haque's (IBM) "System Verification Test (SVT) Requirements" class session (9/2/2026):

- **System Verification Test (SVT)** acts as the first customer for the application: it doesn't test every combination, but validates that an end-to-end flow works successfully — including usability testing (can someone actually follow our documentation to run the app).
- Example SVT flow for a feature: attend the design discussion to understand it, understand the high-level functions involved, update the SVT/test application to exercise the feature, run it against the updated config to confirm it works, verify the full end-to-end scenario (e.g. a token propagating from the front end all the way through the JAX-RS backend), then stress test with multiple threads/logins. You don't need every combination — e.g. testing login with just two providers instead of all of them is fine if the end-to-end path (including the database) is covered.
- **Load/stress testing tool**: [Apache JMeter](https://github.com/apache/jmeter) — used to drive multiple threads and run long-duration (24hr+) stress tests.
- **Don't make testing an afterthought** — three practices that keep it from becoming one:
  - Practice **Agile** methodology (small, working iterations you can actually run and test) rather than Waterfall.
  - Use **Test-Driven Development (TDD)** — see [this TDD/DevOps overview](https://iq.opengenus.org/test-driven-development-devops/).
  - Use **CI/CD** so the app can be built, tested, and deployed automatically and often. See [Red Hat: What is CI/CD?](https://www.redhat.com/en/topics/devops/what-is-ci-cd) and our own [CI/CD Pipeline ADR](ADR-CI-CD-Pipeline).
- IBM's internal example of testing taken to scale: **NEST (Never Ending System Test)** — many environments running continuously under JMeter-driven load (typically >50% CPU), deployed via GitOps (deployment YAML stored in Git) onto Kubernetes/OpenShift using the WebSphere/Open Liberty Operators. A good real-world illustration of where "testing as a first-class, automated part of the pipeline" leads. See also [SVT CI/CD Flow with GitOps](SVT-CI-CD-Flow-with-GitOps-(Student-%26-Free-Tier-Alternative)) for our student/free-tier-scaled version of this idea.

## Tools

- [Storybook Guide](Storybook-Guide) — how to run the frontend's Storybook locally and use it for visual review, edge-case testing (long titles, broken images, empty states), and accessibility (WCAG) checks on individual UI components, without needing a full app build or real account data.
- [Playwright for QA](Playwright-for-QA) — QA's standardized tool for end-to-end/SVT tests: what it is, how to record a test with Codegen without writing code, and how to debug a failure with the Trace Viewer. Written for people with no coding experience.
- [GitHub Actions Guide](GitHub-Actions-Guide) — how the repo's CI checks work today (Storybook, Happo), how to read check results on a PR, and where a future Playwright CI job would plug in.

## What might go here

- Test plan(s) and test case docs — see [QA Testing Approach Plan](https://docs.google.com/document/d/1XVWmJOExEsamj6JSeBgX4Qn6Q4w30yun4ivTrr9qeLY/edit?usp=sharing) in the team Drive folder
- Bug tracking / triage process and severity definitions
- QA/audit logging notes
- CI test-run results or links to test dashboards, once [CI/CD](ADR-CI-CD-Pipeline) is set up
- Coordination notes with Full Stack ([Frontend](Team-Front-End), [Backend](Team-Backend)) on what's testable each sprint

## Reviewing pull requests

Manual QA review happens against a live Netlify deploy preview of a pull request, not just the finished app. See [Reviewing Pull Requests](Reviewing-Pull-Requests) for how to find a PR, open its preview, try it out, and leave feedback (via GitHub or the Netlify feedback drawer) using approve / request changes / comment.

## Git/GitHub practice

- [GitHub Skills: Introduction to GitHub](https://github.com/skills/introduction-to-github) — interactive, hands-on, ties into how we actually work in this repo. See [Branching and Pull Requests](Branching-and-Pull-Requests) for our specific conventions once you're comfortable with the basics.
- [git-town](https://www.git-town.com/) — once you're comfortable with the basics, this is worth installing. It automates the repetitive parts of working in feature branches (branching off `main`, keeping your branch in sync as `main` moves, shipping it once the PR merges), which is a real time-saver once you're context-switching between several branches. See [Branching and Pull Requests](Branching-and-Pull-Requests) for the full workflow it fits into.

## Team roster

See [Teams](Teams) for the current roster and lead.

See also: [Teams](Teams), [Team Workflow](Team-Workflow), [About](About), [ADR: Testing Ownership](ADR-Testing-Ownership), [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline), [Storybook Guide](Storybook-Guide), [Playwright for QA](Playwright-for-QA), [Reviewing Pull Requests](Reviewing-Pull-Requests)
