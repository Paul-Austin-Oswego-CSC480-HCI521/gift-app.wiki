
> **Status: Proposed.** This is a working strategy raised for discussion in `#full-stack` / the frontend Discord thread, not yet adopted by the team. Update this note once the team has actually agreed to it.

Parent page: [Team-Front-End](Team-Front-End)

Splits frontend work into specialized lanes so no one has to hold the whole stack (components, tests, page assembly, API integration) at once while ramping up. Lanes are self-selected, not assigned.

## Roles

| Role | Owns | Repo areas |
|---|---|---|
| **Tooling & code review** | CI, build/test config, PR review, mentoring | [`vite.config.js`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/vite.config.js), [`package.json`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/package.json), `.storybook/` |
| **Focal point** | Sprint facilitation, backlog grooming, cross-team coordination | Also picks one IC lane per sprint below rather than stepping back from shipping |
| **Component builder** | Reusable Web Components | `src/components/<tag-name>/<tag-name>.js` + `.stories.js` |
| **Test writer** | Unit/component tests, TDD | `src/components/<tag-name>/<tag-name>.test.js`, `src/api/client.test.js` |
| **Page assembler** | Page composition | `index.html`, `page-layouts/`, `src/index.js` |
| **Full-stack bridge** | Frontend/backend contract | `src/api/client.js`, [`api-expectations.md`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/docs/api-expectations.md), coordinating with Backend on real endpoint shapes |

Component builder and page assembler are the two lanes closest to reusable UI and layout, so they're the natural long-term owners of reviewing Usability's designs and turning them into tickets (see [Design handoff](#design-handoff-usability-to-frontend) below).

Since two engineers are interested in the full-stack bridge lane and Backend only has scaffolding endpoints so far, alternate which of the two holds it each sprint; the other slots into a frontend lane that sprint for cross-training.

## How a feature flows through a 2-week sprint

1. **Sprint planning (day 1).** Focal point breaks the feature into: which component(s), which page(s), what the bridge lane needs to confirm with Backend.
2. **Early week 1.** Test writer writes the failing tests first (TDD, see [`frontend-testing.md`](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/main/frontend/docs/frontend-testing.md)) while component builder scaffolds the component skeleton in parallel. Page assembler stubs the page with placeholder markup so layout work isn't blocked on the real component. Bridge lane confirms/updates the request-response shape in `api-expectations.md`, or stubs it if Backend isn't ready.
3. **Late week 1.** Component builder implements to green against the tests; test writer adds empty/error/interaction cases as behavior lands. Component gets its Storybook story.
4. **Early week 2.** Page assembler swaps stubs for the real component(s); bridge lane swaps the page's API stub for a real `client.js` call once Backend's endpoint is live (or keeps stubbing if it isn't, so the demo still works).
5. **Late week 2.** Test writer runs `npm run test:coverage` and closes real gaps (not chasing a percentage). Tooling/code-review does PR passes throughout, not just at the end.
6. **Demo (Friday).** Whoever presents collects a short status from each lane, including the bridge lane (real integration vs. still stubbed) and whether the result matches what Usability handed off.

## Design handoff (Usability to Frontend)

Not yet solved by the lane split above: who reviews designs from Usability and turns them into tickets. Component builder and page assembler are the natural long-term owners, since they're closest to "what does this screen/component need to look like and do." Until the team has reps doing that, the focal point and tooling/code-review lead handle design review and ticket creation, and bring whoever holds those two lanes in to shadow it after a sprint or two before handing it off.

## Rotation

- **Standups (2x/week)** and the **Friday demo** rotate round-robin across the whole team so presentation duty is shared.
- The **full-stack bridge** lane alternates independently, since that's driven by workload (how much real backend integration exists that sprint), not by fairness.

See also: [Team-Front-End](Team-Front-End), [Team-Workflow](Team-Workflow)
