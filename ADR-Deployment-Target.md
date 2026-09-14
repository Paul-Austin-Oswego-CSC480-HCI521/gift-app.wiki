# ADR-004: Deployment Target

Parent page: [Decisions](Decisions)

**Status:** Proposed. Interim frontend hosting is in use; the long-term application deployment target is not decided.

## Context

Once there's a running application and (eventually) a CI/CD pipeline, we need somewhere to actually deploy it. This is downstream of, and closely tied to, the [CI/CD Pipeline ADR](ADR-CI-CD-Pipeline). The application must support the project's required Open Liberty, MicroProfile, JWT, Maven, database, audit logging, and accessibility requirements; a static frontend host cannot host the backend by itself.

## Current interim state

The frontend is currently split across two hosting paths:

- **Storybook:** GitHub Actions builds `frontend/storybook-static` and deploys it to GitHub Pages. This is a shared static Storybook site, currently triggered by pushes to `feature/ui-start` and `main`.
- **Frontend application:** Netlify builds the Vite application from `frontend/` and publishes `dist`, using `VITE_API_BASE_URL` for the future Open Liberty API endpoint.

This setup is intentionally provisional. The backend and database are not connected to the deployed frontend yet, and the Storybook/Netlify configuration may change as the team settles on CI, PR preview, security, domain, and cost requirements.

## Options considered

Mentioned so far, informally, not evaluated in depth:

- **DigitalOcean**, with a $100 credit via the GitHub Student Developer Pack.
- **Microsoft Azure**, via student credits.
- **Oracle Cloud Always Free**, potentially a low-cost VM option for Dockerized Open Liberty and PostgreSQL; availability, account eligibility, backups, security, and resource limits need verification.
- **A self-managed Linux VM or VPS**, running Docker or Podman with Open Liberty and PostgreSQL. This can use open-source software, but the team owns patching, TLS, backups, monitoring, and incident recovery.
- **Kubernetes or OpenShift**, including a student-provided or self-managed cluster, with Open Liberty deployed as containers and PostgreSQL provided as a managed service or stateful workload. This matches the class reference architecture but has the highest operational complexity.
- **Managed PostgreSQL services** such as a free-tier or student-credit provider, paired with Open Liberty hosted on a VM or container platform. Provider limits, sleeping instances, connection limits, and data retention must be checked before choosing one.
- **Netlify**, for the static Vite frontend and deploy previews. It is not a backend host; the deployed frontend still needs an HTTPS Open Liberty API with appropriate CORS and authentication configuration.
- **GitHub Pages**, for static assets such as Storybook. It cannot host the Open Liberty backend or database.

The class reference architecture (NEST/SVT) uses Kubernetes-based deployment with an Argo CD GitOps agent on top of OpenShift or similar. Our free-tier equivalent would likely run on a standard Kubernetes cluster hosted on whichever provider we pick.

## Decision

No permanent full-stack deployment target has been selected. The current interim arrangement is GitHub Pages for Storybook and Netlify for the frontend application. Full Stack, in coordination with QA on the CI/CD ADR, should record the long-term backend, database, and frontend hosting decision here once it's settled.

## Consequences

The interim arrangement gives the team a quick static frontend and Storybook deployment, but it does not provide production hosting for Open Liberty or PostgreSQL. A permanent choice must address HTTPS, CORS, JWT secrets, database credentials, audit logs, backups, monitoring, accessibility testing, and the cost or expiry of any free tier or student credit.

See also: [Decisions](Decisions), [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline)
