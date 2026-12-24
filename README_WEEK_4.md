# Week 4 — The App Shell and Communities Directory

**Student:** Abdi Noor Abdullahi  
**Project:** Umoja Community  
**Frontend:** React, TypeScript, Vite, React Router

## Included work

- Organised `apps/web/src` into `core/` and `modules/` (create an empty `apps/web/src/modules/` directory in the project; Git does not track empty directories).
- Added the `PlatformModule` interface and environment-controlled feature flags.
- Built the shared `AppShell` with header, navigation, enabled module links, footer, and nested `<Outlet />`.
- Built a searchable Communities Directory and reusable `CommunityCard`.
- Built a community details page that reads the route `:id`.
- Added a not-found page and wired nested routes in `App.tsx`.
- Added responsive styling, loading/error/empty states, abortable requests, and API response normalization for MongoDB `_id` or `id`.

## Integration steps

1. Copy the contents of `apps/web/src/` into the same folder in your existing Umoja Community repository.
2. Ensure `apps/web/src/modules/` exists. It can contain a `.gitkeep` file until modules are implemented.
3. In the `apps/web` directory, install React Router if it is not already installed:

   ```bash
   npm install react-router-dom
   ```

4. Copy `.env.example` to `.env` if you want to enable any future navigation modules. Keep all secrets out of Vite environment variables.
5. Confirm the Vite proxy sends `/api` requests to the NestJS server at `http://localhost:3000`.
6. Start the backend and frontend in separate terminals, then run:

   ```bash
   npm run dev
   ```

## Backend compatibility checks

The frontend calls:

- `GET /api/communities`
- `GET /api/communities?search=term`
- `GET /api/communities/:id`

The Week 3 backend description documents community creation and update endpoints, but the available Week 3 controller excerpt does not show these two GET handlers. Confirm they exist in your actual backend and are registered. Add them if missing. Because Week 3 uses a global JWT guard by default, decide whether browsing should be public; if so, mark the GET handlers with the project's `@Public()` decorator. Otherwise, sign in and send the access token using your existing auth flow.

The Week 3 backend uses MongoDB ObjectIds, so this frontend treats IDs as strings and supports MongoDB's `_id` response field. It does not assume numeric IDs.

## Verification before submission

Run the following from `apps/web`:

```bash
npm install
npm install react-router-dom
npm run build
npm run dev
```

Then test:

1. The directory loads successfully.
2. Search returns matching communities.
3. Selecting a card opens `/communities/:id`.
4. An unknown community displays a useful error and a back link.
5. An unknown route displays the 404 page.
6. Enabled feature flags appear in the navigation.
7. The browser console and terminal show no TypeScript or runtime errors.

## Important grading note

This is a source-code integration package, not a verified build of your private repository. A guaranteed grade cannot be promised without running it against your exact project and grader. The backend GET endpoints, auth policy, Vite proxy, and installed dependency versions must be checked in the actual repository.
