# Microsoft Clarity for unmoderated usability testing

Microsoft Clarity is enabled in the Gift App frontend as a usability research tool. It provides session recordings, heatmaps, and interaction signals that can help the Usability team identify friction in unmoderated test sessions.

## What this tool is for

Use Clarity as supporting evidence for:

- task friction, hesitation, and abandonment;
- interaction patterns that are difficult to observe through survey responses alone; and
- follow-up questions for usability findings and product issues.

Clarity does not replace a task script, participant consent, accessibility review, interview notes, or a reproducible defect report.

## Current integration

- **Provider:** Microsoft Clarity
- **Project ID:** `yjthhigok4`
- **Frontend entry point:** [`frontend/src/index.js`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/src/index.js)
- **Repo implementation guide:** [`frontend/docs/clarity-unmoderated-testing.md`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/docs/clarity-unmoderated-testing.md)

The project ID is a client-side identifier, not an API secret. Credentials and access tokens must never be placed in frontend source code.

## Requirements before a study

1. Use test accounts and synthetic gift data. Participants must not enter real names, addresses, payment details, passwords, or other sensitive personal information.
2. Tell participants that interaction analytics and session recording are being used, and obtain the consent required by the study plan and applicable policy.
3. Define which pages and tasks are in scope. Exclude authentication, administrative, and any future pages that could expose sensitive data unless masking and consent have been reviewed.
4. Record the deployment URL or commit, task script version, study date, and Clarity project used.
5. Have the Usability and QA leads agree on access, retention, consent, and masking expectations before recruitment.

## Recommended workflow

1. Define the task, success criteria, participant notice, and data boundary.
2. Deploy the candidate build and record its URL and commit.
3. Run an internal smoke test with synthetic data and verify that Clarity receives a session.
4. Run the unmoderated study using the approved notice and test data.
5. Review recordings and aggregate signals, grouping observations by task and severity.
6. Create an issue with the task, evidence, expected behavior, and reproduction details. Do not attach sensitive recordings to public issues.
7. Retest the affected flow after a fix and document whether the finding is resolved.

## Interpretation and access

- Limit recordings and dashboards to contributors who need them for the study or follow-up work.
- Do not use a recording as the sole basis for identifying a participant or making a high-impact decision.
- Pair a Clarity observation with task outcome and context before treating it as a product finding.
- Remove or avoid sharing recordings that expose participant information.
- Coordinate questions about consent, masking, retention, and access with the Usability and QA leads.

## Verification checklist

Before inviting participants, the study owner should confirm:

- [ ] The candidate deployment and commit are recorded.
- [ ] The task uses synthetic data only.
- [ ] The participant notice and consent plan are approved.
- [ ] The in-scope pages and data boundary are documented.
- [ ] An internal test session appears in the Clarity project.
- [ ] The team knows who may access recordings and how findings will be reported.

---

See also: [Team Usability](Team-Usability), [Team QA](Team-QA), [Team Workflow](Team-Workflow)
