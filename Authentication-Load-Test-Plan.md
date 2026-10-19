Status: **Draft for Backend and QA agreement** — 2026-10-19.
Tracking: [issue #63](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/issues/63).

These are proposed starting targets for a student project, not measured capacity or an agreed service-level commitment. Backend and QA must review the values before treating them as acceptance criteria. This document defines parameters; it does not implement or run the JMeter test.

## Owners and review

- Lin Thant / build coordinator: coordinate the environment, identify the build and backend URL, and maintain the agreed parameters.
- Backend (focal point TJ Tanner): confirm endpoint behavior, deployed rate limits, accounts, resource limits, and recovery support.
- QA (lead Maureen Wang): review workload and pass/fail targets, prepare the JMeter test, execute it, and record results.

Ask both Backend and QA to record agreement or revisions on #63. Leave #63 open until agreement is recorded and the final document is published. Link the final plan from Team QA and the Documentation Map, if present. Deployment and test execution remain separate tasks.

## Endpoint and prerequisites

Target `POST /gift-app/api/auth/login` on the identified backend (confirm the deployed context root). Send JSON containing `email` and `password` with `Content-Type: application/json`. Test the API directly; Netlify's static frontend is not the load target.

Before running:

1. Record backend URL, commit SHA, instance CPU/RAM, database environment, JMeter version, and load-generator machine/location. Confirm a scheduled test window with the coordinator and QA, within the host's permitted limits.
2. Confirm the real endpoint and database work with one valid login and one invalid login. For full SVT, first confirm the frontend login flow works too. A mock does not measure authentication performance.
3. Obtain at least five synthetic test accounts with valid password hashes through the private channel tracked by [#73](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/issues/73). Backend supplies setup/reset instructions. Do not use personal accounts or commit credentials.
4. Confirm a successful token can access an agreed authorized endpoint in a functional precheck; keep that request outside the measured login workload.
5. Confirm Backend can inspect logs and CPU, memory, restarts, and database connection pressure. Avoid other load tests during the run.
6. Wake sleeping services and complete warm-up before measuring. Record cold-start time separately. If the environment is unavailable, mark the run blocked.

## Proposed workload

Run phases sequentially. Each measured phase starts after its ramp-up; ramp-up time is additional to the listed duration. Reset counters between phases.

| Phase | Virtual users (threads) | Aggregate target | Ramp-up | Measured duration | Purpose |
| --- | --- | --- | --- | --- | --- |
| Warm-up | 1 | 1 request/second | 10 seconds | 60 seconds, excluded | Warm service and connections |
| Baseline | 1 | 1 request/second | 10 seconds | 2 minutes | Check the harness and low-load behavior |
| Required load | 5 | 2 requests/second total | 30 seconds | 5 minutes | Proposed light concurrent workload |
| Exploratory stress | 10 | 5 requests/second total | 60 seconds | Up to 2 minutes | Observe degradation; stop at limits below |
| Recovery | 1 | 1 request/second | 10 seconds | 2 minutes | Confirm service recovers |

Five virtual users means five active client threads; it does not guarantee five requests are simultaneously in flight. RPS is aggregate across all threads, never per user. Add a separate synchronized five-request burst after baseline to check simultaneous login handling: all five valid requests should return correct 200 responses within the 10-second request timeout. Exclude this burst from the sustained-load statistics.

Use a repeating ten-request mix: eight valid logins, one known-account/wrong-password login, and one unknown-email login. Cycle valid logins across the synthetic accounts. Do not send malformed requests as the measured workload; verify missing-field 400 responses separately before the run.

The stress phase is exploratory: missing its proposed throughput alone does not fail the required-load target. It reports limits; do not increase beyond this phase without a revised plan. Longer soak testing is outside #63.

## Expected responses and proposed acceptance criteria

- Valid credentials: 200 JSON with a nonempty `token` and the expected `userId` for that account. Never write token values to the shared report.
- Wrong password and unknown email: 401 with `message` equal to `Invalid email or password.` An expected 401 is a successful negative test, not a service error.
- Missing fields (functional precheck): 400 with `message` equal to `Email and password are required.`
- Any invalid credentials receiving a token, wrong userId, or other correctness mismatch fails the run immediately.

For baseline and required load, evaluate only measured samples:

| Metric | Proposed pass condition |
| --- | --- |
| Achieved login throughput | At least 90% of target (0.9 RPS baseline; 1.8 RPS required load) |
| End-to-end response time, including network | 95th percentile at most 2 seconds, evaluated separately for valid and invalid logins |
| Unexpected failures | At most 1% of measured attempts: timeouts, connection errors, unexpected HTTP responses, or 5xx |
| Correctness | Zero response-contract or account/token mismatches |
| Stability | No service crashes, out-of-memory kills, or unexpected restarts |

Use a 5-second connection timeout and 10-second response timeout in the harness. Report sample counts, achieved RPS, p50/p95/max response times, and unexpected failure counts/rates by scenario as well as overall. A rate target is not achieved simply because the timer was configured for it.

## Rate limiting: current behavior and review

Source review of `main` on 2026-10-19 found no application-level throttling, lockout, 429 response handling, or Retry-After generation in the login implementation. Current application behavior is **none yet**; this is an observation, not a decision to omit abuse protection. Backend must confirm the exact deployed revision and any hosting/proxy limits before the run.

Do not invent or assume a lockout threshold. If throttling is added, agree its scope (account/IP), attempt/window limits, cooldown, response status, and Retry-After behavior before updating the test. Test those limits separately. An unexpected 429 during this draft's baseline/load phases means the workload and deployed policy need investigation; do not silently count it as an expected login rejection.

## JMeter setup and reporting

Use **Apache JMeter**, with HTTP Request Defaults for backend host/protocol/port, an HTTP Header Manager, and private CSV data for credentials/scenarios. Configure JSON assertions and the expected status separately for each scenario. JMeter normally marks 401 samples as failures: use a scoped Response Assertion with Ignore Status and assert the expected 401/body so correct negative cases count as successful samples. Unexpected responses must still fail.

Use a Constant Throughput Timer shared across all active threads. It takes samples per minute: 60 for 1 RPS, 120 for 2 RPS, and 300 for 5 RPS. Scope it only to measured login samplers. The timer paces requests; it cannot guarantee the target if responses are too slow for the available threads. Run the synchronized burst separately, without this timer.

Build/debug the plan in the GUI; run load in non-GUI mode with minimal listeners. Save timings, status, scenario labels, and assertion results, not request bodies, credentials, or response tokens. Review reports for secrets before sharing. See [JMeter best practices](https://jmeter.apache.org/usermanual/best-practices.html) and [Constant Throughput Timer](https://jmeter.apache.org/usermanual/component_reference.html#Constant_Throughput_Timer).

Stop the load immediately for authentication correctness failures, service crashes, database exhaustion, or unexpected failure rate above 5% over a rolling 30-second window. QA monitors these conditions with Backend. After stopping, Backend checks health; resume only after investigating. During recovery, baseline throughput/latency criteria must pass with zero correctness failures and no restart. If recovery cannot start, record failure rather than continuing load.

QA publishes a sanitized report containing the environment/build identifiers, agreed parameters, actual phase timings and metrics, pass/fail or blocked outcome, early-stop reason, and linked defects. Record resource observations alongside response metrics. Attach the JMeter plan and sanitized results so the test can be repeated.

## Review checklist

- [ ] Backend confirms endpoint contract and deployed rate-limiting behavior.
- [ ] Backend and QA agree RPS, virtual users/burst, durations, latency, and error targets.
- [ ] Coordinator confirms environment, monitoring, accounts, and test window.
- [ ] QA confirms ownership of the JMeter implementation and result reporting.
- [ ] Final plan is linked from Team QA and #63; Documentation Map updated if available.
