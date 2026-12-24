# Week 6 — Notifications and the Events Module

**Student:** Abdi Noor Abdullahi  
**Project:** Umoja Community  
**Scope:** Week 6 additions on top of the supplied Week 5 source package.

## What is included

### 1. Shared frontend API client
- `apps/web/src/core/api/http.ts` exports `apiFetch`, `setAccessToken`, and `getAccessToken`.
- Requests use the same-origin `/api` proxy, include credentials, and attach the in-memory access token.
- A 401 response triggers one shared refresh request. Concurrent 401 responses await the same promise, preventing multiple refresh calls while a rotating HttpOnly refresh token is in use.
- The original request is retried once. The refresh endpoint itself is never recursively refreshed.
- Existing authentication, profile, community and join API calls use the shared client. Community search keeps its `AbortSignal` support.

### 2. Notifications
- Mongoose notification schema with recipient, title, message, type, resource ID, read state and timestamps.
- `NotificationsService.notify()` creates a notification; list, unread count, mark-one-read and mark-all-read operations are provided.
- Controller derives the recipient from `req.user.sub`. The client cannot select another user's recipient ID.
- `MembershipJoinedListener` listens for `membership.joined` and creates a notification for the joining member.
- The authenticated header displays a bell, unread count, recent notifications and read actions. It refreshes every 30 seconds while mounted.

### 3. Events module
- NestJS Mongoose schema, DTO validation, service and controller.
- Endpoints: `GET /api/events`, `GET /api/events/:id`, `POST /api/events`, and `POST /api/events/:id/attend`.
- Event creation validates required fields and ensures the end is after the start.
- RSVP uses MongoDB `$addToSet`, so duplicate attendance is prevented.
- `manifest.ts` exposes the Events feature flag. The frontend navigation and route use `VITE_ENABLE_EVENTS`.
- React page lists events, creates events and lets a signed-in user RSVP.

### 4. Contract test
`apps/api/test/module-boundaries.spec.ts` checks that feature modules do not import another feature module and do not import core page components. Modules may use shared core services/types, but must not depend directly on sibling feature modules.

## Important integration steps in the existing NestJS backend

The Week 5 ZIP provided for this task contains the web frontend only; it does not contain the NestJS `AppModule`, membership service/controller, package manifests or the previous backend modules. The Week 6 backend source files are therefore provided as additive module files and must be wired into the actual backend repository.

1. Install/confirm backend dependencies already used by the project: `@nestjs/mongoose`, `mongoose`, `@nestjs/event-emitter`, `class-validator`, and `class-transformer`.
2. In the existing root `AppModule`, add `EventEmitterModule.forRoot()` to imports. Add `NotificationsModule` to imports. Add `EventsModule` only when `process.env.EVENTS_ENABLED === 'true'` (or use `enabledFeatureModules` from `src/modules/module-registry.ts` in the project's existing module registry). Do not register the same module twice.
3. Ensure the existing global JWT guard sets `request.user.sub`. The notification and event write routes rely on it. Do not mark notification routes public.
4. In the existing community membership service, inject `EventEmitter2` and emit only after the membership has been successfully persisted:

   ```ts
   this.eventEmitter.emit('membership.joined', {
     memberId: String(userId),
     communityId: String(communityId),
     communityName: community.name,
   });
   ```

   Import `EventEmitter2` from `@nestjs/event-emitter`. Use the authenticated user ID from the server-side request/service context, never a user ID supplied in the request body.
5. Ensure the API has a global validation pipe, for example `new ValidationPipe({ whitelist: true, transform: true })`, so `CreateEventDto` validation is applied.
6. Ensure the existing Vite `/api` proxy points to the NestJS server and that the backend CORS/cookie configuration is compatible with the existing Week 3 auth implementation.

## Frontend environment

Copy `apps/web/.env.example` to `apps/web/.env` and set:

```env
VITE_ENABLE_EVENTS=true
```

The backend also needs `EVENTS_ENABLED=true`. Restart both servers after changing environment variables. Never put MongoDB credentials, JWT secrets, refresh tokens or payment secrets in `VITE_` variables.

## Endpoint contract

| Method | Endpoint | Authentication | Purpose |
|---|---|---|---|
| GET | `/api/notifications` | Required | Current user's latest notifications |
| GET | `/api/notifications/unread-count` | Required | Current user's unread count |
| PATCH | `/api/notifications/:id/read` | Required | Mark one owned notification read |
| PATCH | `/api/notifications/read-all` | Required | Mark all current user's notifications read |
| GET | `/api/events` | Required by the project's global guard | List events |
| GET | `/api/events/:id` | Required by the project's global guard | Read one event |
| POST | `/api/events` | Required | Create event; creator comes from JWT |
| POST | `/api/events/:id/attend` | Required | RSVP as current user |

## Run and verify

Use the existing monorepo scripts and installed package versions; this Week 5 ZIP did not include `package.json`, lockfiles, Vite config or the backend root module, so those must be taken from the actual project rather than invented here.

Suggested checks:

```bash
# frontend
cd apps/web
npm install
npm run build

# backend (from apps/api)
npm test -- --runInBand
npm run test:e2e
```

### Demo checklist
- [ ] Sign in and reload: session restores through the HttpOnly refresh cookie.
- [ ] Simulate several simultaneous 401s: only one refresh request is made.
- [ ] Join a community: one `membership.joined` event is emitted after persistence and a notification appears for that member.
- [ ] User A cannot list, count or mark User B's notifications.
- [ ] Unread count decreases after marking a notification read.
- [ ] Disable `EVENTS_ENABLED`: Events is not registered by the backend; disable `VITE_ENABLE_EVENTS`: Events is not shown in frontend navigation.
- [ ] Enable both flags: Events page loads, create works, and RSVP does not add duplicate attendees.
- [ ] Event with end time before start time is rejected.
- [ ] Contract test passes and frontend production build passes.

## Submission note

This package builds on the supplied Week 5 frontend ZIP and includes the Week 6 feature source. The actual Week 5 backend project and its package/test configuration were not present in the source archive, so root module registration, membership event emission and end-to-end execution must be completed and tested in that repository. No source package can honestly guarantee a 100% grade without the cohort's exact grader and running project; use the checklist above before submitting.
