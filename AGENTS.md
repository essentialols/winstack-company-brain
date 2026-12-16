# AGENTS.md

Notes for a coding agent working in this repository.

## What this is

A hackathon repo with two unrelated parts. The repo root holds a static reading list (`index.html` and `pages/`). `app/` holds Outside-In Brain: a web app, API, Chrome extension and digest worker in one pnpm and Turborepo monorepo that started from the `digohq/app-starter` template.

The root has no package manifest, build or tests. Every command below runs from `app/`.

## Layout

| Path | What lives there |
| --- | --- |
| `index.html` | Reading list index. Plain HTML and CSS, no build |
| `pages/` | Five self-contained takeaway pages, each with inline CSS and one inline script |
| `DELETED.md` | Log of local files deleted to free disk space, with the command to recreate them |
| `app/apps/web` | Next.js App Router web app. Routes in `src/app`, UI components in `src/components/ui`, Outside-In Brain components in `src/components/brain`, API clients in `src/lib` |
| `app/apps/api` | NestJS API. One module per domain under `src/`. Prisma schema, migrations and seed in `prisma/` |
| `app/apps/extension` | Chrome Manifest V3 extension, plain JavaScript, no build step. `lib.js` is shared by the popup and the service worker |
| `app/apps/pipeline` | Digest worker. `src/index.ts` is the long-running worker, `src/once.ts` runs one tick and exits |
| `app/packages/shared` | Shared types and constants. `src/types/brain.ts` is the contract between API, web, extension and pipeline |
| `app/design` | Approved HTML mockups and the design brief the web pages were ported from |
| `app/docs` | Starter docs: ADRs, integrations, providers, roles, troubleshooting |
| `app/SPEC.md` | The build spec for Outside-In Brain: data model, endpoints, pages, pipeline |
| `app/DEMO.md`, `app/DEPLOY.md` | No-login demo guide and deploy guide |

Outside-In Brain code added on top of the starter in the API: `src/brains` (brains, saves, issues, schedule), `src/api-tokens`, `src/digest-preferences`, `src/internal` (pipeline-only routes), and the migration `prisma/migrations/0002_outside_in_brain`. The starter's Projects example is still in the code.

## Commands

All from `app/`. These are the scripts declared in `app/package.json`.

| Command | What it runs |
| --- | --- |
| `pnpm install --frozen-lockfile` | Install dependencies. The API's `postinstall` runs `prisma generate` |
| `pnpm bootstrap` | `scripts/bootstrap.sh`: copy env examples, install, start PostgreSQL, Redis and Mailpit with Compose, apply migrations, seed |
| `pnpm dev` | `turbo run dev` |
| `pnpm build` | `turbo run build` |
| `pnpm type-check` | `turbo run type-check` |
| `pnpm lint` | `turbo run lint` |
| `pnpm test` | `turbo run test` (API and web Jest suites) |
| `pnpm verify` | `turbo run type-check lint test` |
| `pnpm format`, `pnpm format:check` | Prettier |
| `pnpm clean` | `turbo run clean` |

Per package:

- `pnpm --filter @app-starter/api run test:e2e`: API end-to-end tests (`apps/api/test`).
- `pnpm --filter @app-starter/api exec prisma migrate deploy`: apply migrations.
- `pnpm --filter @app-starter/api run prisma:seed`: seed.
- `pnpm --filter @app-starter/web exec next dev -p 3100`: web app alone, which is all the no-login demo needs.
- `pnpm --filter @app-starter/pipeline run once --brain <brainId>`: build and publish one issue for that brain. Without `--brain` it processes only brains that are due.
- `pnpm --filter @app-starter/pipeline run dev`: long-running worker.
- `pnpm --filter @app-starter/extension zip`: write `apps/extension.zip`.

The pipeline has `build` and `type-check` scripts but no lint or test script. The extension has only `zip`.

Local addresses from the env examples: web on 3100, API on 3101 with the global prefix `/api`, Mailpit UI on 8025, PostgreSQL on 5432, Redis on 6379.

## Conventions

`app/AGENTS.md` holds the code conventions for the monorepo and `app/CLAUDE.md` points to it. Read `app/AGENTS.md` before changing app code. The points that matter most:

- `Organization` is the tenant. Every organization-scoped query filters by `organizationId`, and records are loaded by id and organization together. Role checks live in services, not guards.
- Anything that crosses the API and web boundary goes in `packages/shared`. Do not rename fields in `src/types/brain.ts`; the API, web app, extension and pipeline all depend on them.
- One NestJS module per domain. Request input is a DTO validated with `class-validator`.
- Web UI uses the components in `apps/web/src/components/ui` and the tokens in `apps/web/src/styles/tokens.css`.
- Jest tests in Arrange-Act-Assert form, with names that read as behaviour.

`app/AGENTS.md` describes two apps. There are now four packages under `app/apps`.

For the reading list: each page is one self-contained HTML file. If you add or change a page, update the count beside it in `index.html`, the total in the `index.html` headline, and the table in `README.md`.

## Generated and committed artifacts

- `app/pnpm-lock.yaml`: change it only through pnpm.
- `app/apps/api/prisma/migrations/`: add a new migration instead of editing an existing one. `0002_outside_in_brain` is hand-written SQL.
- Fonts and images under `app/apps/web/public` are binary assets.
- Not committed and ignored by `app/.gitignore`: `node_modules`, `dist`, `.next`, `.turbo`, `coverage`, `uploads`, `apps/web/next-env.d.ts`.

## Secrets and files never to commit or print

- Env files: `app/.env`, `app/apps/api/.env`, `app/apps/api/.env.test`, `app/apps/web/.env.local`, `app/apps/pipeline/.env`. They are gitignored. Only the `*.example` files are committed. `app/.claude/settings.json` denies reading the real ones.
- Secret variables by name: `DATABASE_URL`, `JWT_SECRET`, `PIPELINE_SECRET`, `SMTP_PASSWORD`, `R2_SECRET_ACCESS_KEY`, `AUTH_GOOGLE_CLIENT_SECRET`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `ELEVENLABS_API_KEY`, `TRIGGERWARE_API_KEY`, `SUPABASE_SERVICE_ROLE_KEY`.
- Extension keys start with `oib_`. The API shows a key once and stores only its hash. Never log or commit one.
- The seed creates demo accounts with a password that is printed in `app/README.md` and `prisma/seed.ts`. The seed refuses to run with `NODE_ENV=production` unless `SEED_ALLOW_PRODUCTION=true`.
- Two pages under `pages/` contain raw podcast transcripts and all five quote the episodes. Do not add more third-party transcript text.

## Gotchas

- `node_modules` is not present after a clone, and `DELETED.md` records that the owner removed it locally. Run `pnpm install --frozen-lockfile` in `app/` first.
- `pnpm dev` starts every package that has a `dev` script: API, web, `packages/shared` (`tsc --watch`) and the pipeline. The pipeline throws at startup unless `PIPELINE_SECRET` and `ANTHROPIC_API_KEY` are set. To run only the API and web app, use `pnpm --filter @app-starter/api dev` and `pnpm --filter @app-starter/web dev`.
- The API `lint` script runs ESLint with `--fix`, so `pnpm lint` and `pnpm verify` can rewrite files under `apps/api`.
- API tests need PostgreSQL and Redis running and `apps/api/.env.test`. Jest's global setup creates the test database, applies migrations and seeds it. The CI file adds Mailpit as well, because the notification tests deliver real mail to it.
- The CI workflow and Dependabot config are in `app/.github`. GitHub reads them only from `.github` at the repository root, so neither runs here. Nothing checks a push automatically.
- The brains, saves, issues, API token and internal modules, the pipeline and the extension have no tests.
- `app/DEPLOY.md` says the API was type-checked without the generated Prisma client and that the Triggerware setup in `apps/pipeline/src/triggerware.ts` uses guessed formats. Treat both as unverified.
- Ports disagree across files. The env examples and `apps/api/src/config/config.validation.ts` use 3100 (web) and 3101 (API). `app/.devcontainer/devcontainer.json`, the fallbacks in `apps/api/src/main.ts`, the API and web Dockerfiles, `apps/api/README.md`, `apps/web/README.md`, parts of `app/docs` and the extension defaults in `app/SPEC.md` still say 3000 and 3001. The extension's real defaults are in `apps/extension/lib.js`.
- `apps/api/README.md` and `apps/web/README.md` list framework versions and Node requirements that do not match the `package.json` files. Trust the manifests.
- `app/README.md` is the starter's README. Its title, clone instructions, architecture tree and "Making it yours" section describe the template, not Outside-In Brain.
- Names from the template remain: the `@app-starter/*` package scope, the `app-starter` Compose project and the `app_starter` database, user and password in `docker-compose.yml`.
- The extension has no key by default. With an empty key it runs in demo mode and sends saves to the web app's `/api/demo` routes instead of the API.
- Demo saves live in server memory unless `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` are set. The pipeline's run log (`GET /runs`) is also in memory and keeps the last 200 runs.
- `/api/internal/*` returns 503 when the API has no `PIPELINE_SECRET`. `POST /api/internal/brains/:brainId/run` is a stub that accepts the request and does nothing.
- With `STORAGE_PROVIDER=local`, podcast audio is written to the API's uploads directory. `app/DEPLOY.md` says to use R2 or S3 in production because local files are lost on redeploy.
- `apps/pipeline/triggerware/Dockerfile` is marked as a sketch. It pipes a remote installer script into a shell at build time.
- Branch `outside-in-brain-app` is 5 commits ahead of `main` (dated 2026-11-15). Those commits rewrite the API and web READMEs, edit `app/README.md`, `app/DEPLOY.md`, `app/CONTRIBUTING.md` and the pipeline README, remove `app/SPEC.md` and touch `apps/web/src/lib/brain-api.ts`. This file describes `main`. Check that branch before editing docs under `app/`.

## Do not do without the owner

- Deploy anything (Vercel, Railway, Supabase) or change deployed environment variables.
- Run anything that calls paid APIs: the pipeline (`once` or `dev`) calls the Anthropic API and a text-to-speech provider, and the demo's "Build this week's issue" calls the Anthropic API when `ANTHROPIC_API_KEY` is set.
- Publish an issue against a real database. Publishing emails and notifies every member of the organization.
- Run `prisma migrate reset`, `prisma db push` or `docker compose down -v`. They destroy data, and `app/.claude/settings.json` denies them.
- Seed a production database.
- Publish the extension or push to `main`.
