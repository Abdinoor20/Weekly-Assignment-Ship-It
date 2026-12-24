# Deployment record — Umoja Community

**Owner:** Abdi Noor Abdullahi  
**Release:** Week 8 — Ship It  
**Status:** Preparation template. Complete the actual URLs, dates, CI run links, deployment IDs, and incident notes during the real release. Never paste secret values here.

## 1. CI and branch protection

### GitHub Actions

The workflow is `.github/workflows/ci.yml`. It creates two required checks:

- **API CI:** installs the API dependencies, runs unit tests, runs the e2e script when one is configured, and builds the API.
- **Web CI:** installs web dependencies and runs the production build.

Before merging the workflow, confirm that `apps/api/package-lock.json` and `apps/web/package-lock.json` exist in the actual repository. If the cohort uses pnpm or yarn, update the workflow to use that lockfile and package manager rather than mixing package managers.

### Branch protection

1. Open the cohort GitHub repository → **Settings** → **Branches** (or **Rules** → **Rulesets**, depending on the repository UI).
2. Add a rule for `main`.
3. Require pull requests before merging. Set the approval count according to the cohort's team policy.
4. Require status checks to pass before merging; select **API CI** and **Web CI** after the workflow has completed at least once.
5. Require branches to be up to date before merging when practical.
6. Block force pushes and branch deletion.
7. Save the rule and verify that a direct push to `main` is blocked.

Record the ruleset URL: `TODO`  
Record the first successful CI run: `TODO`

## 2. Render API deployment

The root `render.yaml` is a starting Blueprint. It assumes the API package is in `apps/api` and exposes `/api/health`.

1. Open Render → **New** → **Web Service** (or use the Blueprint flow if the team repository is configured for it).
2. Connect the cohort repository and select the correct branch.
3. Set root directory to `apps/api`.
4. Confirm the build command matches the actual API package scripts. Template: `npm ci && npm run build`.
5. Confirm the start command exists in the actual package file. Template: `npm run start:prod`.
6. Set health check path to `/api/health`.
7. Add environment variables using the exact names expected by the API code:

| Variable | Production setting |
|---|---|
| `NODE_ENV` | `production` |
| `MONGODB_URI` | MongoDB Atlas production connection string; secret |
| `JWT_ACCESS_SECRET` | Newly generated, long random secret; secret |
| `JWT_REFRESH_SECRET` | A different newly generated, long random secret; secret |
| `ENABLED_MODULES` | Empty for the first deploy; later a comma-separated list of approved module IDs |
| `WEB_URL` | Exact deployed Vercel origin, with no trailing path |
| Paystack variables | Add the exact names read by the merged Marketplace module; use test credentials only for the test release |

8. Do not reuse development JWT secrets. Generate two independent values and enter them directly in Render's secret environment settings. Never commit or paste them into `DEPLOYMENT.md`.
9. Deploy. Open `https://YOUR-API.onrender.com/api/health`; it must return JSON like `{"status":"ok"}`.
10. Confirm API logs show a successful startup and a successful database connection. Register/sign-in tests must use the real production database configured for the team test environment, not a personal database.

Render service name: `TODO`  
Render API URL: `TODO`  
Health check result and date: `TODO`

### Health endpoint integration note

This package adds `HealthModule` and `HealthController`. Import `HealthModule` once in the existing root `AppModule`. The sample controller uses the explicit `api/health` path, matching the Week 3 API style. If the actual `main.ts` calls `app.setGlobalPrefix('api')`, change the controller path to `health` so the final URL remains `/api/health`; do not create `/api/api/health`. Keep the route public using the existing `@Public()` decorator so Render does not need an access token.

Also confirm the actual `main.ts` listens on `process.env.PORT` (the Week 3 source already used `Number(process.env.PORT) || 3000`). Render supplies the port at runtime.

## 3. Vercel web deployment and rewrite

1. Import the cohort repository into Vercel.
2. Set Root Directory to `apps/web`.
3. Use the package manager and lockfile actually committed by the cohort. For npm, the expected settings are install `npm ci`, build `npm run build`, output `dist`.
4. In `apps/web/vercel.json`, replace the example Render hostname with the actual API origin in both rewrite destinations. Keep the mapping `/api/...` → `https://YOUR-API.onrender.com/api/...`.
5. Set `VITE_ENABLED_MODULES` to an empty value for the first deployment. These values are read during the Vite build; redeploy after changing the module list.
6. Deploy the web app. Open the Vercel URL, register a new test user, sign in, reload, and sign out. Confirm all `/api` requests use the Vercel same-origin path and are forwarded to the Render API.
7. Set Render's `WEB_URL` to the exact Vercel origin. Confirm the authentication cookie is HttpOnly, Secure in production, and scoped to `/api/auth` as intended by the existing auth implementation. Do not weaken cookie security to make a failed rewrite appear to work.

Vercel project: `TODO`  
Vercel URL: `TODO`  
Rewrite verified: `TODO`

## 4. Release modules one at a time

The API and web lists must match. Add an ID; do not replace an existing enabled ID when releasing the next module.

| Release order | Module ID | API setting | Web setting | Main live proof |
|---:|---|---|---|---|
| 1 | `events` | Add to `ENABLED_MODULES` | Add to `VITE_ENABLED_MODULES`, then redeploy | Create/list event and RSVP; repeat RSVP and confirm no duplicate attendee |
| 2 | `learning` | Add to `ENABLED_MODULES` | Add to `VITE_ENABLED_MODULES`, then redeploy | Complete course; profile displays verified skill |
| 3 | `work` | Add to `ENABLED_MODULES` | Add to `VITE_ENABLED_MODULES`, then redeploy | Gig poster sees matching/ranking based on verified skills |
| 4 | `marketplace` | Add to `ENABLED_MODULES` | Add to `VITE_ENABLED_MODULES`, then redeploy | Test purchase is confirmed by Paystack webhook; seller is notified |
| 5 | `security` | Add to `ENABLED_MODULES` | Add to `VITE_ENABLED_MODULES`, then redeploy | Anonymous report is submitted and checked with a case code; officer/admin permissions and audit record are verified |

For each row:

1. Merge the module PR into the shared repository while its API and web flags are off.
2. Add the module ID to Render's `ENABLED_MODULES`; save and wait for the API service to restart successfully.
3. Add the same ID to Vercel's `VITE_ENABLED_MODULES`; trigger a new production deployment and wait for it to complete.
4. Run the main flow and risky-rule test on the live test site. Record the URL, date, result, and evidence link in the table below.
5. If it fails, remove only that module ID from both settings, redeploy/restart, fix on a branch, pass CI, merge, and try again.

Marketplace-specific check: configure the Paystack **test** dashboard webhook with the exact webhook endpoint documented by the merged Marketplace module. Use only Paystack test credentials and test payment methods. Prove webhook signature verification and duplicate-webhook idempotency; do not mark an order paid merely because a browser returns to a callback page.

| Module | API flag on/date | Web flag on/deployment | Live test result/evidence | Owner |
|---|---|---|---|---|
| Events | TODO | TODO | TODO | TODO |
| Learning | TODO | TODO | TODO | TODO |
| Work | TODO | TODO | TODO | TODO |
| Marketplace | TODO | TODO | TODO | TODO |
| Security | TODO | TODO | TODO | TODO |

## 5. Live ecosystem journey

Use a brand-new test account and complete the steps in `docs/DEMO_SCRIPT.md`. Record each step as pass/fail and retain non-sensitive screenshots or short screen recordings. Never use real personal data, real purchases, or production customer reports for a classroom demo.

| Step | Result | Evidence / issue |
|---:|---|---|
| 1. Sign up, join a community, add skills to profile | TODO | TODO |
| 2. RSVP to a community event | TODO | TODO |
| 3. Complete a course; verify skill appears in profile | TODO | TODO |
| 4. Check the gig poster's skill-based match ranking | TODO | TODO |
| 5. Buy a product with test M-Pesa/card; seller gets notification | TODO | TODO |
| 6. Submit anonymous report and check status privately using case code | TODO | TODO |
| 7. Officer opens case; admin sees audit entry | TODO | TODO |

## 6. Incident and fix log

Record the actual issue and the fix. Do not invent an incident for the presentation. If there were no incidents, write “No deployment incidents encountered.”

| Date | Problem / exact symptom | Root cause | Fix / PR or deployment link | Verified by |
|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO |

## 7. Security and release hygiene

- Never commit `.env`, private keys, JWT secrets, MongoDB credentials, Paystack secrets, access tokens, refresh tokens, webhook signing secrets, or real anonymous-report data.
- Keep the first deployment's `ENABLED_MODULES` and `VITE_ENABLED_MODULES` empty.
- Ensure the API route is protected by server-side authentication and authorization; a hidden navigation item is not access control.
- Validate webhook signatures and make payment state transitions idempotent.
- Anonymous reporting must not persist reporter identity in the report document or expose identifying request metadata. Demonstrate this with a synthetic test report.
- Use least-privilege production database credentials and test-only payment credentials during the cohort demo.
