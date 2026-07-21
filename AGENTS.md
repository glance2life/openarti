# AGENTS.md

## Cursor Cloud specific instructions

OpenArti is a pnpm + Turborepo monorepo: `apps/api` (Hono REST + MCP server, port 3001), `apps/web` (Next.js UI, port 3000), `packages/cli` (`arti` CLI), and `packages/shared` (shared types). PostgreSQL is the only required backing service. Standard commands live in the root `package.json` scripts and `docs/self-hosting.md`; the notes below only cover non-obvious cloud-environment caveats.

### PostgreSQL (no Docker here)

- This environment does NOT run Docker, so the `pnpm db:up` / `pnpm db:down` / `pnpm db:test:up` scripts (which call `docker compose`) do NOT work. PostgreSQL 16 is installed natively instead.
- Start the DB each session (the update script does not do this): `sudo pg_ctlcluster 16 main start`. Verify with `sudo pg_lsclusters`.
- Roles/databases are pre-created on the single native cluster at port **5432**:
  - dev: `postgresql://openarti:openarti@localhost:5432/openarti`
  - test: `postgresql://openarti_test:openarti_test@localhost:5432/openarti_test`
- Note the test DB is on port **5432**, NOT 5433 as in `docker/docker-compose.yml` / CI. Set `DATABASE_URL` explicitly when running API tests.
- If the roles/databases are ever missing, recreate them via `sudo -u postgres` (`CREATE ROLE ... LOGIN PASSWORD`, `createdb -O <role> <db>`).

### Env files

- `apps/api/.env` and `apps/web/.env.local` are gitignored and must exist for local runs (copy from the respective `.env.example`). `apps/api/.env` sets `DATABASE_URL` to `localhost:5432`, a dev `BETTER_AUTH_SECRET`, `ALLOW_REGISTRATION=true`, and admin seed creds.

### Build / run order gotcha

- `packages/shared` is consumed from its compiled `dist/`, not source. Run `pnpm build` (Turbo builds `shared` first) before `pnpm db:seed` or starting the API, otherwise you get `ERR_MODULE_NOT_FOUND` for `@openarti/shared/dist/index.js`. `pnpm dev` handles this via its own `tsc --watch` on `shared`.
- `pnpm db:seed` prints the admin email/password and an API key exactly once — save them. It is idempotent-ish but the API key is only shown at creation.

### Running

- `pnpm dev` starts API (3001) + Web (3000) + watch builds for shared/cli. The API also serves the MCP endpoint at `POST /mcp`.
- CLI usage: `export OPENARTI_ENDPOINT=http://localhost:3001` and `export OPENARTI_TOKEN=<api key>`, then `node packages/cli/dist/index.js <cmd>`. Core `write`/`read`/`collection create` work with the API key.

### Node version

- The repo declares `engines.node: "20.x"`; this environment runs Node 22, which only produces a pnpm "Unsupported engine" WARNING and otherwise works fine for install/build/test/dev.

### Lint

- `pnpm lint` runs only `apps/web`'s `next lint`. No ESLint config is committed, so `next lint` prompts interactively and fails in non-TTY (this is pre-existing; CI does not run lint).

### Tests

- CLI: `pnpm --filter openarti-cli test` (no DB needed).
- API: migrate the test DB first, then run tests with the test connection string, e.g.:
  `DATABASE_URL=postgresql://openarti_test:openarti_test@localhost:5432/openarti_test pnpm --filter @openarti/api db:migrate`
  then `DATABASE_URL=... STORAGE_DIR=./data/test-repos NODE_ENV=test pnpm --filter @openarti/api test`.
