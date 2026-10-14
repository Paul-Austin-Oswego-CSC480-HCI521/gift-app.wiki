# ADR-004: Deployment Target

Parent page: [Decisions](Decisions)

**Status:** Proposed. Interim frontend hosting is in use; the long-term application deployment target is not decided. This revision adds evaluated options from the Netlify/Open Liberty spike (issue #54).

## Context

Once there's a running application and (eventually) a CI/CD pipeline, we need somewhere to actually deploy it. This is downstream of, and closely tied to, the [CI/CD Pipeline ADR](ADR-CI-CD-Pipeline). The application must support the project's required Open Liberty, MicroProfile, JWT, Maven, database, audit logging, and accessibility requirements; a static frontend host cannot host the backend by itself.

The database is already decided: [ADR-003](ADR-Database) selects Neon hosted PostgreSQL. This ADR covers the frontend host and the Open Liberty backend host.

### Decision drivers

1. **Longevity.** Teammates want the app to stay hosted and working after the course ends so it can be used in portfolios. Student credits and course-time perks do not meet this on their own.
2. **Cost.** Free tier, or a free allowance a small app stays comfortably inside. No ongoing spend.
3. **Cold start behavior.** A portfolio visitor clicks once. A backend that sleeps and takes tens of seconds to wake makes the app look broken.
4. **Ownership.** Whose account holds the hosting, and what happens when that person stops maintaining it.
5. **Portability.** Free tiers change often, so we should be able to move hosts quickly.
6. **Operational effort.** Patching, TLS, backups, and monitoring are ours to do on any self-managed VM.

## Current interim state

The frontend is currently split across two hosting paths:

- **Storybook:** GitHub Actions builds `frontend/storybook-static` and deploys it to GitHub Pages. This is a shared static Storybook site, currently triggered by pushes to `feature/ui-start` and `main`.
- **Frontend application:** Netlify builds the Vite application from `frontend/` and publishes `dist`, using `VITE_API_BASE_URL` for the Open Liberty API endpoint.

Known gaps in the current setup:

- `netlify.toml` sets `VITE_API_BASE_URL` to `http://localhost:9080`, so the deployed site cannot reach any backend. The frontend falls back to the same value in `frontend/src/api/client.js`.
- The root `Dockerfile` already builds an Open Liberty container (Java 21) from the WAR, so the backend is container-ready.
- `server.xml` already defines a PostgreSQL data source with `sslmode="require"` and `POSTGRES_PASSWORD` from the environment, and a `<cors>` element driven by `${cors.allowed.domain}`.

## Answers to the spike questions (issue #54)

- **Where will Open Liberty run?** Not decided. See the options below. Netlify cannot host it.
- **Direct call or proxy?** Direct calls work with the existing CORS configuration: set `cors.allowed.domain` to the frontend origin. A proxy for `/api/*` avoids CORS but ties API traffic to the frontend host's limits and still needs a public HTTPS backend. Direct is the default.
- **Does the backend need HTTPS?** Yes. An HTTPS frontend calling an `http://` backend is blocked as mixed content. Managed container hosts terminate TLS at their edge, so Liberty can serve plain HTTP inside the container.
- **How does the frontend get the backend URL per environment?** Set `VITE_API_BASE_URL` in the host's environment settings rather than committing it in `netlify.toml`. Vite inlines it at build time, so changing it requires a rebuild.

## Options considered

> Pricing and free-tier terms in this section come mostly from third-party 2026 comparison articles, not vendor pricing pages, and these terms change frequently. **Verify each figure on the vendor's official page before relying on it.** In particular, confirm the current GitHub Student Developer Pack offers at [education.github.com/pack](https://education.github.com/pack).

### Frontend hosting

| Option | Cost / limits | Longevity | Notes |
|---|---|---|---|
| **Cloudflare Pages** | Free; unmetered static bandwidth; ~500 builds/month | No credits or enrollment condition | Best fit for a static Vite app. Proxying through Pages Functions falls under Workers limits (~100k requests/day free). |
| **GitHub Pages** | Free | No expiry; already used for Storybook | No server-side rewrites, so SPA routing needs a `404.html` workaround. No proxy, so the API must allow CORS. |
| **Netlify (current)** | Free plan is credit-based (~300 credits/month; each production deploy costs credits) | Terms have changed recently | Works today. Effective bandwidth and overage costs are the weakest of the static options. Sync function timeout is short. |
| **Vercel Hobby** | Free | Non-commercial use only | Acceptable for a class/portfolio project; terms restrict commercial use. |
| **Azure Static Web Apps** | Free tier | Account tied to Azure for Students while enrolled | Makes sense only if the backend also moves to Azure. Limits not evaluated. |

### Backend (Open Liberty container) hosting

Open Liberty needs roughly 512 MB of RAM or more, which rules out the smallest free tiers.

| Option | Cost / limits | Longevity | Catch |
|---|---|---|---|
| **Google Cloud Run** | Always-free quota (reported ~2M requests, 180k vCPU-seconds, 360k GiB-seconds per month); scales to zero; runs the existing Docker image | Free quota has no expiry | Requires a card on file. Cold start while Liberty boots. Set a budget alert. |
| **Render free web service** | 750 instance-hours/month; Docker supported; no card | No expiry, but terms have been cut before (bandwidth reduced in 2026) | Spins down after about 15 minutes idle; 30 to 60 second wake plus Liberty startup. Its free Postgres is not suitable here; we use Neon. |
| **Oracle Cloud Always Free VM** | Most raw compute (reported 2 OCPU / 12 GB Arm after a June 2026 reduction) | No expiry, but capacity is unreliable | Needs card and phone verification. "Out of host capacity" errors are common. We would run Docker, TLS, patching, and backups ourselves. |
| **Azure for Students** (Container Apps / App Service) | About $100/year credit, no card required | Renews only while enrolled | Fine for the semester; lapses after graduation. |
| **Heroku (Student Pack)** | About $13/month credit for 24 months | Time-limited | Fine for the semester; ends after about two years. |
| **DigitalOcean** | $100 to $200 student credit (see Existing notes) | Reportedly discontinued for new redemptions in August 2026 | Verify availability before listing it as an option. |
| **Koyeb free** | 0.1 vCPU / 512 MB | Sign-up reportedly requires a card | Likely too small for Liberty. |
| **Fly.io** | Trial only | No standing free tier | Likely out. |
| **Self-managed VM or VPS (Docker/Podman)** | Depends on provider | Depends on provider | Open-source stack, but the team owns patching, TLS, backups, monitoring, and recovery. |
| **Kubernetes / OpenShift** | Depends on provider | Depends on provider | Matches the class reference architecture (NEST/SVT, Argo CD GitOps) but has the highest operational complexity for an app this size. |

### Frontend demo mode (complements any option above)

Add a build flag (for example `VITE_DEMO_MODE`) so the frontend serves seeded fixture data when the API is unreachable or the flag is set.

- **Advantages:** the portfolio link keeps working on a static host indefinitely, at zero cost, even if the backend is later turned off.
- **Costs:** extra frontend work, and it demonstrates the UI rather than real persistence or auth.

## Bundles under consideration

| # | Frontend | Backend | Database | Strengths | Weaknesses |
|---|---|---|---|---|---|
| 1 | Cloudflare Pages | Google Cloud Run | Neon | No expiry on the free allowances; Docker image works as is; scale-to-zero | Needs a card; cold starts (Liberty plus Neon wake) |
| 2 | GitHub Pages | Render free | Neon | No card; nothing to pay | Sleeps when idle; Render's free terms are the likeliest to change |
| 3 | Cloudflare Pages | Oracle Always Free VM | Neon | Always on; best experience once running | Capacity not guaranteed; we manage the VM; card required |
| 4 | Any of the above | Azure or Heroku student credit | Neon | Easy while enrolled; good for the semester | Does not satisfy the longevity driver on its own |

Demo mode can be added to any bundle as a backstop. Student-credit options (Bundle 4) are reasonable for development and the semester but should not be the long-term target.

## Decision

No permanent full-stack deployment target has been selected. The current interim arrangement is GitHub Pages for Storybook and Netlify for the frontend application, with the database on Neon ([ADR-003](ADR-Database)).

Recommendation for the team to discuss: **Bundle 1** (Cloudflare Pages + Google Cloud Run + Neon), with **demo mode** as the fallback. It has the best match for the longevity and cost drivers, reuses the existing Dockerfile, and keeps the stack portable. Full Stack, in coordination with QA on the CI/CD ADR, should record the final decision here.

## Consequences

If we adopt the recommendation:

- Move `VITE_API_BASE_URL` out of `netlify.toml` and into the frontend host's environment settings. Set `cors.allowed.domain` on the backend to the frontend origin.
- Pick an account owner for the backend host and document a handover process, so the app does not depend on one person's personal account.
- Set a budget alert on any account that needs a card.
- Expect a slow first request after idle (Cloud Run cold start plus Neon wake). The UI should show a loading state rather than fail.
- Keep the stack portable (Docker image, environment-variable configuration, standard PostgreSQL) so we can move if a free tier changes.

A permanent choice must also address JWT secrets, database credentials, audit logs, backups, monitoring, and accessibility testing, plus the cost or expiry of any free tier or student credit.

## Existing notes

Earlier informal mentions, kept for history:

- **DigitalOcean**, with a $100 credit via the GitHub Student Developer Pack.
- **Microsoft Azure**, via student credits.
- **Oracle Cloud Always Free**, potentially a low-cost VM option for Dockerized Open Liberty and PostgreSQL; availability, account eligibility, backups, security, and resource limits need verification.

See also: [Decisions](Decisions), [ADR: CI/CD Pipeline](ADR-CI-CD-Pipeline), [ADR: Database](ADR-Database)
