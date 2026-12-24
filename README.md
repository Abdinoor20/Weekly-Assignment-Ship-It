# Umoja Community — Week 8 Ship It package

**Student:** Abdi Noor Abdullahi  
**Project:** Umoja Community  
**Assignment:** Week 8 — Ship It

This package builds on the Week 7 source archive and adds release/deployment templates, CI, feature-flag support, a public API health route, project documentation, module README scaffolds, a live ecosystem checklist, and a seven-minute demo plan.

## Platform overview

Umoja Community is a shared community platform built around a common account, profile, community directory, authentication, and notifications layer. The cohort release brief names the following workstreams and suggested Sustainable Development Goal alignment:

| Workstream | Feature flag ID | Suggested SDG alignment |
|---|---|---|
| Events | `events` | SDG 11 — Sustainable Cities and Communities |
| Learning | `learning` | SDG 4 — Quality Education |
| Work | `work` | SDG 8 — Decent Work and Economic Growth |
| Marketplace | `marketplace` | SDG 8 — Decent Work and Economic Growth; SDG 9 — Industry, Innovation and Infrastructure |
| Security | `security` | SDG 16 — Peace, Justice and Strong Institutions |

**Brief clarification needed:** the assignment says “four modules” but its release order and ecosystem journey name five workstreams: Events, Learning, Work, Marketplace, and Security. This package retains all five named workstreams so Security is not accidentally omitted. Confirm with the course lead whether Security is counted as a module or as a platform capability.

## Live addresses

- Web app: `https://REPLACE-WITH-VERCEL-URL`
- API: `https://REPLACE-WITH-RENDER-URL`
- Health check: `https://REPLACE-WITH-RENDER-URL/api/health`

Replace these placeholders only after the deployments exist and have been tested. Do not present placeholders as live links.

## Technology stack

- Web: React, TypeScript, Vite, React Router
- API: NestJS, TypeScript
- Database: MongoDB with Mongoose
- Authentication: JWT access token and rotating HttpOnly refresh cookie
- CI: GitHub Actions
- Hosting: Render (API) and Vercel (web)
- Payments: Paystack test environment for Marketplace verification

## Run locally

The Week 7 ZIP used as the base is an additive source package and does not include the cohort's root/package manifests, lockfiles, full backend root module, or every team's module. Copy/merge these files into the actual cohort monorepo; keep its installed versions and scripts.

1. Install dependencies using the repository's lockfiles and package manager.
2. Copy `apps/api/.env.example` to the API's local `.env`; set a local MongoDB URI and two different random JWT secrets.
3. Copy `apps/web/.env.example` to `apps/web/.env`.
4. For local Events work, either set `ENABLED_MODULES=events` and `VITE_ENABLED_MODULES=events`, or omit the new list variables and use the legacy Events switches.
5. Start the API and web app using the existing scripts in the cohort repository.
6. Never commit `.env`, credentials, JWT secrets, refresh tokens, or payment secrets.

## Release and supporting documents

- [DEPLOYMENT.md](DEPLOYMENT.md) — CI, branch protection, Render, Vercel, environment settings, one-at-a-time module release, and deployment incident log.
- [CONTRIBUTIONS.md](CONTRIBUTIONS.md) — individual contribution and pull-request record.
- [README_WEEK_8.md](README_WEEK_8.md) — assignment coverage and final checklist.
- [docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md) — seven-minute demo structure and ecosystem journey.
- [apps/web/VERCEL_SETUP.md](apps/web/VERCEL_SETUP.md) — web hosting and rewrite setup.
- `apps/api/src/modules/*/README.md` — module API/events/risky-rule documentation.

## Important source-package limitation

This archive contains the Week 7 Events implementation and tests. The other module READMEs are scaffolds only; the Learning, Work, Marketplace, and Security source code must come from their owners' merged pull requests in the actual cohort repository. The live journey, deployment, and CI results must be completed in that repository. This package does not claim that an external service has already been deployed or that live tests have passed.
