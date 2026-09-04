# ADR: Deployment Target

Parent page: [Decisions](Decisions)

**Status:** Proposed. No decision yet.

## Context

Once there's a running application and (eventually) a CI/CD pipeline, we need somewhere to actually deploy it. This is downstream of, and closely tied to, the [CI/CD Pipeline ADR](ADR-CI-CD-Pipeline).

## Options considered

Mentioned so far, informally, not evaluated in depth:

- **DigitalOcean**, with a $100 credit via the GitHub Student Developer Pack.
- **Microsoft Azure**, via student credits.

The class reference architecture (NEST/SVT) uses Kubernetes-based deployment with an Argo CD GitOps agent on top of OpenShift or similar. Our free-tier equivalent would likely run on a standard Kubernetes cluster hosted on whichever provider we pick.

## Decision

Not yet made. Full Stack, in coordination with QA on the CI/CD ADR, should record the decision here once it's settled.

## Consequences

TBD once a decision is made.

See also: [Decisions](Decisions), [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline)
