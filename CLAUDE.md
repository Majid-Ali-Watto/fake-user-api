# CLAUDE.md

Fake User API: a free, in-memory fake REST backend (users CRUD, JWT auth, roles) with a web UI and API reference, deployed to Vercel. Full API docs are in [README.md](README.md).

## Commands

- `npm install`: install (`package-lock.json` is committed). Node 24.x (`engines`).
- `npm run dev`: `nodemon server.js` on `PORT` (default 3000).
- `npm start`: `node server.js`.
- `npm test`: `vitest run`, 12 files and 214 tests, about 3 seconds. Last run passed.
- `npm run test:watch`: Vitest in watch mode.

No lint or build script exists. On Vercel, the build command is `npm test`, so a failing test blocks the deploy.

## Layout

- `server.js`: local entry point. `api/index.js`: Vercel serverless entry that exports the Express app.
- `src/app.js`: Express app (helmet, compression, CORS, rate limits, `/api` index).
- `src/v1/routes/`: user, auth and role routes. `src/controllers/`, `src/services/`, `src/middlewares/`.
- `src/validations/`: Joi schemas. `src/database/`: in-memory `User` and `Role` stores, seeded at startup.
- `public/`: the UI (`index.html`, `app.js`, `dom.js`, `docs.js`, `styles.css`) and `openapi.json`.
- `tests/`: Vitest with Supertest for the API and jsdom for the UI. `tests/helpers.js` is shared.
- `vercel.json`: `public/` is the output directory and `/api/*` is rewritten to `api/index.js`.

## Rules

- `public/openapi.json` is the source of the API reference. `tests/openapi.test.js` sends the documented examples to the real app, so update the spec with any endpoint change.
- Seed data is deterministic (a fixed mulberry32 seed in `src/database/User.js`). Changing the seed or generation order changes every seeded user, id and token, which the README promises to keep stable.
- `vitest.config.js` forces `NODE_ENV=test` and sets `DISABLE_RATE_LIMIT=1`. Keep both; Vercel's production `NODE_ENV` breaks the jsdom suites.
- Responses use `{ status: "OK", data }` on success and `{ status: "FAILED", ... }` on errors.
- Data lives in memory only. Do not add a database without changing the README's promises.

## Done means

- `npm test` passes (it is also the production gate on Vercel).
- Endpoint changes update `src/`, `public/openapi.json`, and the README endpoint table.
