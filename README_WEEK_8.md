# Week 8 — Ship It

**Student:** Abdi Noor Abdullahi  
**Project:** Umoja Community  
**Base source:** Week 7 final package

## What this package adds

1. **CI:** `.github/workflows/ci.yml` defines API and web checks for pull requests and pushes to `main`.
2. **Branch protection guide:** `DEPLOYMENT.md` explains requiring PRs and passing CI status checks before merging.
3. **Render deployment template:** `render.yaml` sets the API root directory, build/start commands, empty module list, environment secret placeholders, and `/api/health` check.
4. **Vercel deployment template:** `apps/web/vercel.json` rewrites `/api/...` calls to the Render API. Replace the example hostname before deployment.
5. **Health endpoint:** `apps/api/src/health/` supplies a public JSON health route. Import `HealthModule` once in the real root `AppModule` and confirm the `/api` prefix is applied exactly once.
6. **Feature flags:** `isModuleEnabled()` reads comma-separated `ENABLED_MODULES`; an explicitly empty value disables every optional API module. The Events manifest uses this helper and retains the old `EVENTS_ENABLED` switch only for local setups where the new variable is absent. The web module catalogue similarly supports `VITE_ENABLED_MODULES` with legacy fallback.
7. **Documentation:** `README.md`, `DEPLOYMENT.md`, `CONTRIBUTIONS.md`, module README files, and `docs/DEMO_SCRIPT.md` cover platform purpose, deployment, personal contributions, API/events/risky rules, the 7-minute demo, and the live ecosystem journey.

## Important implementation boundary

The base Week 7 archive is an additive source bundle, not the full cohort monorepo. It includes an Events module and tests, but does not include the cohort's package manifests/lockfiles, full API root module, or source for Learning, Work, Marketplace, and Security. The four non-Events module READMEs are templates; the teams must merge their actual source and replace the TODOs from their API contracts and tests. This package is not proof of successful Render/Vercel deployment.

## Feature flag behaviour

Production release list examples:

- Initial deployment: `ENABLED_MODULES=` and `VITE_ENABLED_MODULES=`.
- Events only: `ENABLED_MODULES=events` and `VITE_ENABLED_MODULES=events`.
- Events plus Learning: `ENABLED_MODULES=events,learning` and `VITE_ENABLED_MODULES=events,learning`.

Add the matching module ID to both lists, restart/redeploy, and test it before adding the next ID. The frontend list is embedded at Vite build time, so every frontend flag change requires a new Vercel deployment.

## Required final checks

- [ ] Copy the CI/deployment files into the actual cohort repository and verify package manager paths/scripts.
- [ ] Merge CI by pull request; require API CI and Web CI in branch protection.
- [ ] Import `HealthModule` and verify unauthenticated `GET /api/health` returns `{"status":"ok"}`.
- [ ] Confirm Render uses production `MONGODB_URI` and two newly generated, different JWT secrets.
- [ ] Replace the Vercel rewrite hostname and verify register, sign-in, reload, refresh, and logout.
- [ ] Keep API and web module lists empty for the first deployment.
- [ ] Merge and release each module one at a time; never enable an unmerged module.
- [ ] Set Paystack's test webhook to the endpoint documented by the merged Marketplace module and verify duplicate webhook idempotency.
- [ ] Complete all seven ecosystem journey steps on the live test site.
- [ ] Replace all TODOs in README, DEPLOYMENT, CONTRIBUTIONS, module READMEs, and demo script.
- [ ] Capture non-sensitive screenshots and record the genuine deployment problem/fix story.

## Brief inconsistency to resolve

The brief describes “four modules” but names five release targets and includes Security in the seven-step journey. This package preserves all five targets (`events`, `learning`, `work`, `marketplace`, `security`) until the course lead confirms whether Security is a module or a platform capability.

## Honest completion status

CI, hosting, live module release, Marketplace test payment, and the ecosystem journey must be performed in the actual cohort repository/accounts. This package supplies the files and checklists, but it cannot truthfully mark any external deployment, live test, PR, or grade as complete from this workspace. No 100% grade is guaranteed without the cohort's grader and live verification.
