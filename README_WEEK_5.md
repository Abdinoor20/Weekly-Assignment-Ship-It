# Week 5 — Sign-In, Profiles and Live Search

**Student:** Abdi Noor Abdullahi  
**Project:** Umoja Community  
**Frontend:** React, TypeScript, Vite, React Router

## What this submission adds

1. `useDebounce` delays search execution by 350 ms so the API is not called for every keystroke.
2. Communities search runs automatically as the user types. Each request has an `AbortController`; cleanup cancels obsolete requests and prevents stale results from replacing newer results.
3. `AuthProvider` and `useAuth` provide login, registration, logout, session restoration through the HttpOnly refresh cookie, and `refreshMe`.
4. Login and registration pages include controlled fields, validation attributes, loading states and error messages.
5. The header shows the signed-in user's profile link and sign-out action, or sign-in/register links.
6. `RequireAuth` protects `/profile` and returns unauthenticated visitors to the login page, then redirects them back to their original destination after login.
7. The profile form is controlled and submits profile changes to the API.
8. `JoinButton` calls the authenticated membership endpoint and handles loading, success and error states.

## Source structure added

```text
apps/web/src/core/
├── api/http.ts
├── auth/AuthContext.tsx
├── auth/RequireAuth.tsx
├── hooks/useDebounce.ts
├── components/JoinButton.tsx
└── pages/
    ├── LoginPage.tsx
    ├── RegisterPage.tsx
    └── ProfilePage.tsx
```

Existing Week 4 files remain in place and have been updated only where needed for authentication, live search and joining communities.

## API contract used by this frontend

All requests use the Vite `/api` proxy and `credentials: 'include'`.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Create account (name, email, password) |
| POST | `/api/auth/login` | Sign in; returns `accessToken`, sets refresh cookie |
| POST | `/api/auth/refresh` | Restore/refresh session using HttpOnly cookie |
| POST | `/api/auth/logout` | Revoke session and clear refresh cookie |
| GET | `/api/users/:id` | Load current user's profile (ID from JWT `sub` or `userId`) |
| PATCH | `/api/users/:id` | Save name, bio, location and skills |
| GET | `/api/communities?search=...` | Search communities |
| POST | `/api/communities/:id/members` | Join as authenticated user; no userId sent by client |

The Week 3 assignment documents the auth endpoints, `GET /api/users/:id`, and membership endpoint. **Confirm/add the `PATCH /api/users/:id` profile-update route in your NestJS UsersController** if it is not already present. It must use the authenticated user's identity/authorization and whitelist editable fields; never allow clients to update password hashes, refresh token hashes, roles or other protected fields. The frontend expects the login and refresh responses to include `accessToken`; an optional `user` object may also be returned. If the backend uses a different response field or profile route, update the API adapter accordingly.

The backend must allow credentialed requests through the Vite proxy. Keep refresh tokens in HttpOnly cookies. The frontend deliberately keeps the short-lived access token in memory rather than localStorage; a page reload restores it through `/auth/refresh`.

## Setup and run

From `apps/web`:

```bash
npm install
npm install react-router-dom
npm run build
npm run dev
```

Run the NestJS backend separately. Ensure Vite proxies `/api` to `http://localhost:3000` (the Week 4 setup requirement). Do not put JWT secrets, database credentials or payment secrets in `VITE_` variables.

## Final testing checklist

- [ ] Register a new account; confirm the API does not return password or refresh-token hashes.
- [ ] Sign in with valid credentials; invalid credentials show a useful error.
- [ ] Reload while signed in; the refresh cookie restores the session without briefly showing the login page.
- [ ] Sign out; the protected profile route redirects to login.
- [ ] Visit `/profile` while signed out; sign in and confirm return to `/profile`.
- [ ] Edit and save name, bio, location and skills; reload and confirm persistence.
- [ ] Type a search term; confirm it runs after the debounce delay and stale requests are cancelled.
- [ ] Join a community; confirm the backend adds the authenticated user, not a client-supplied user ID.
- [ ] Confirm an unauthenticated join request is rejected by the backend.
- [ ] Run `npm run build` and resolve any errors in the actual repository.

## Important grading note

This is an integration source package based on the available Week 4 frontend ZIP and Week 3 backend specification. It has not been built against your complete private repository or tested against a running API in this environment. A 100% grade cannot be guaranteed. In particular, verify the profile `PATCH` endpoint, response shape, Vite proxy, and actual backend authorization before submission.
