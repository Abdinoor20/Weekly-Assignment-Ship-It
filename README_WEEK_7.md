# Week 7 — Build and Test Your Module

**Student:** Abdi Noor Abdullahi  
**Project:** Umoja Community  
**Module used for this package:** Events  
**Base:** Week 6 source package (Week 4–6 files are retained)

## What this package adds

Week 7 uses the Events module from the previous assignment as the implementation pattern and adds the testing and module-contract work requested in the weekly brief.

### 1. Day 1 — manifest, schema and agreed API

- `apps/api/src/modules/events/manifest.ts` identifies the module, feature flag, frontend entry, backend entry, shared dependencies and API endpoints.
- `apps/api/src/modules/events/event.schema.ts` defines the persisted event shape, creator reference, attendee references, timestamps and indexes.
- `apps/api/src/modules/events/dto/create-event.dto.ts` validates the public create-event payload. The client cannot provide `createdBy` or `attendees`.
- `apps/api/src/modules/events/API.md` contains the API table and agreed rules for the frontend/backend hand-off.
- `apps/web/src/modules/events/events.api.ts` uses the same four routes and request fields described in that contract.

### 2. Core pull requests

No new shared-core method is required for this Events implementation. It reuses the existing shared `apiFetch` client and the platform's verified JWT identity. The Events page and its protected route were added in Week 6 and remain registered through `VITE_ENABLE_EVENTS`.

If the cohort requires feature catalogue entries to be approved separately, open that catalogue change as a small core PR before merging this module. Do not import another feature module to bypass the shared-core boundary.

### 3. Backend implementation

- `EventsService.list()` sorts by start date and limits results to 100.
- `EventsService.get()` validates an ObjectId and returns 404 for malformed or missing records.
- `EventsService.create()` validates the date range and authenticated user ID; it assigns the creator and starts the attendees list on the server.
- `EventsService.attend()` uses `$addToSet` so duplicate RSVP requests do not duplicate the same user.
- `EventsController` exposes the API contract and obtains the user ID from the server-verified `req.user.sub` claim.
- `EventsModule` registers the event Mongoose schema, controller and service.
- `module-registry.ts` loads Events only when `EVENTS_ENABLED=true`.

### 4. Tests added for risky rules

| Test file | What it protects |
|---|---|
| `apps/api/test/events.service.spec.ts` | Date ordering, invalid/missing IDs, invalid time ranges, authenticated creator, server-owned fields, idempotent RSVP, missing event handling |
| `apps/api/test/events.e2e-spec.ts` | HTTP route paths/status codes, DTO validation, creator assignment, RSVP update contract |
| `apps/api/test/events-manifest.spec.ts` | Manifest identity, frontend/backend entry points and API route agreement |
| `apps/api/test/module-boundaries.spec.ts` | Existing shared-core/module isolation contract retained from Week 6 |

The HTTP-level tests use a test-only guard to supply the verified-user shape and a mocked Mongoose model. They test the controller/service HTTP flow without requiring a running MongoDB instance. They do **not** replace an authentication test against the full production `AppModule` and its JWT guard.

### 5. Frontend page and registration

The Week 6 files are retained:

- `apps/web/src/modules/events/EventsPage.tsx` — lists events, creates an event and submits an RSVP.
- `apps/web/src/modules/events/events.api.ts` — calls the agreed routes using `apiFetch`.
- `apps/web/src/App.tsx` — registers the protected `/events` route when enabled.
- `apps/web/src/core/modules.tsx` and `apps/web/.env.example` — expose the `VITE_ENABLE_EVENTS` flag.

## Integration instructions

The Week 6 ZIP is an additive source package, not the complete NestJS monorepo. It does not include the backend root `AppModule`, package manifests, lockfiles, or the cohort's JWT guard configuration. Copy the Week 7 files into the corresponding folders of the actual cohort repository and retain its installed versions and scripts.

1. In the existing backend root `AppModule`, import the existing `enabledFeatureModules` from `src/modules/module-registry.ts` and spread it into the root `imports` array, alongside `EventEmitterModule.forRoot()`. The registry already includes `NotificationsModule` and adds `EventsModule` only when enabled; do not import either module a second time.
2. Ensure `EVENTS_ENABLED=true` is set in the backend environment and `VITE_ENABLE_EVENTS=true` is set in `apps/web/.env`. Restart both development servers after changing environment variables.
3. Ensure the existing global JWT guard is installed and supplies `req.user.sub`; this module does not implement a second authentication system.
4. Ensure the existing global `ValidationPipe` uses at least `{ whitelist: true, transform: true }`.
5. Confirm the Vite `/api` proxy points to the backend server and that the existing credential/cookie configuration still works.
6. Never add `.env`, MongoDB credentials, JWT secrets or refresh tokens to Git.

## Run checks in the actual repository

Use the package scripts already installed by the cohort project. Typical commands are:

```bash
# Backend unit and contract tests
cd apps/api
npm test -- --runInBand

# Backend HTTP/e2e tests (use the repository's configured e2e script)
npm run test:e2e

# Frontend production build
cd ../web
npm run build
```

If the repository's Jest configuration does not automatically discover the new test files, include `test/**/*.spec.ts` and `test/**/*.e2e-spec.ts` in its existing test configuration rather than replacing the cohort's config.

## Submission checklist

- [ ] Manifest, schema, DTO and API table are reviewed with the frontend lead.
- [ ] API routes and frontend API calls match exactly.
- [ ] Backend feature flag controls Events registration.
- [ ] No client-supplied creator or attendee identity is trusted.
- [ ] Event end time is later than start time.
- [ ] Invalid and missing IDs return 404.
- [ ] Repeated RSVP is idempotent through `$addToSet`.
- [ ] Unit and HTTP-level tests pass in the actual cohort repository.
- [ ] Full production JWT guard is exercised in the cohort's authenticated e2e suite.
- [ ] Frontend build passes and `/events` is visible only when enabled.
- [ ] Module-boundary test passes and PR is opened into `main`.

## Honest test status

The source package has been reviewed for consistency, but the cohort's full monorepo, installed dependencies, MongoDB test environment and root Jest configuration were not included in the Week 6 archive. Therefore the new Jest suites could not be executed against the actual repository in this workspace. Run the commands above after merging these files into that repository; no ZIP can guarantee a 100% grade without the course's exact grader and runtime.
