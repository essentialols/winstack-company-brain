# winstack-company-brain
Winstack — a living Company Brain for organizational memory, decision timelines, wins, and open loops. Company Brain Hackathon.

## What is in this repo

Two separate things from the hackathon:

- A static reading list at the repo root (`index.html` and `pages/`). See [Reading list](#reading-list).
- `app/`: Outside-In Brain, a web app, API, Chrome extension and digest worker. See [Outside-In Brain app](#outside-in-brain-app-app).

Nothing at the repo root builds or connects the two. The root has no package manifest. All app commands run from `app/`.

## Reading list

Open `index.html` in a browser to browse takeaway notes from five podcast episodes. There is no build step. The pages use plain HTML, CSS and a little JavaScript, and load their fonts from Google Fonts.

| Page | Source | Ideas |
| --- | --- | --- |
| [Stripe's company agent, Kai](pages/kai-company-brain.html) | How I AI · Stripe | 10 |
| [Building companies as loops](pages/companies-as-loops.html) | Lenny's Podcast · Anish Acharya, a16z | 36 |
| [Putting Jev to work on your own data](pages/how-to-use-jev.html) | How I AI · Claire Vo | 26 |
| [Jev use cases](pages/jev-use-cases.html) | How I AI · John Lindquist and Claire Vo | 27 |
| [A live model blind test](pages/opus-vs-gpt6-sol.html) | How I AI · Claire Vo | 29 |

`pages/jev-use-cases.html` and `pages/opus-vs-gpt6-sol.html` include raw episode transcripts and all five pages quote the episodes. Review that before making this repo public.

## Outside-In Brain app (`app/`)

People save what they find while browsing into a shared "brain" of their workspace, either with one click in a Chrome extension or by pasting a link or text on the website. On each brain's schedule (once or twice a week), a worker turns everything saved since the last issue into an issue: up to five takeaways with fold-out detail, plus a two-voice podcast. Members get the issue by email and in the app. Saving happens only on click.

`app/` is a pnpm and Turborepo monorepo that started from the `digohq/app-starter` template (see `app/SPEC.md`). The package names still use the `@app-starter/*` scope.

| Folder | What it is |
| --- | --- |
| `app/apps/web` | Next.js (App Router) web app: landing and marketing pages, dashboard, issue view, extension key page, and a no-login demo |
| `app/apps/api` | NestJS and Prisma API on PostgreSQL and Redis: auth, organizations, brains, saves, issues, extension API tokens, and pipeline-only routes under `/api/internal` |
| `app/apps/extension` | Chrome extension (Manifest V3), plain JavaScript, no build step |
| `app/apps/pipeline` | Node and TypeScript worker: asks the API which brains are due, writes the issue with the Anthropic API, synthesizes the audio with OpenAI or ElevenLabs text-to-speech, and publishes the issue back to the API. Triggerware is optional |
| `app/packages/shared` | Types and constants shared by the other packages. The brain contract is `src/types/brain.ts` |

### Requirements

- Node 22 or newer (`app/.nvmrc`)
- pnpm (`app/package.json` pins `pnpm@10.26.0`)
- Docker with Compose, or `podman-compose`, for PostgreSQL, Redis and Mailpit. The no-login demo does not need them.

### Run the no-login demo

The demo needs only the web app. It uses no API, database or sign-in.

```
cd app
pnpm install
pnpm --filter @app-starter/web exec next dev -p 3100
```

Open http://localhost:3100. `app/DEMO.md` lists the pages to show, the extension's demo mode and the optional environment variables.

### Run the full stack

```
cd app
pnpm bootstrap
pnpm dev
```

`pnpm bootstrap` runs `app/scripts/bootstrap.sh`. It copies the env example files, installs dependencies, starts PostgreSQL, Redis and Mailpit with Compose, applies the Prisma migrations and seeds demo accounts. It does not overwrite an env file that already exists.

| Service | Local address |
| --- | --- |
| Web | http://localhost:3100 |
| API | http://localhost:3101 (Swagger at `/api/docs` outside production) |
| Mailpit | http://localhost:8025 |

The digest worker has its own env file. Copy `app/apps/pipeline/.env.example` to `app/apps/pipeline/.env` and set at least `PIPELINE_SECRET` (the same value as the API's) and `ANTHROPIC_API_KEY`. To build one issue now:

```
pnpm --filter @app-starter/pipeline run once --brain <brainId>
```

`app/apps/pipeline/README.md` covers the worker. `app/apps/extension/README.md` covers loading the extension unpacked from `app/apps/extension` and connecting it with a key from the web app's `/extension` page.

### Commands

Run these from `app/`:

| Command | What it does |
| --- | --- |
| `pnpm dev` | `turbo run dev`: starts the `dev` script of every package that has one |
| `pnpm build` | Build everything |
| `pnpm test` | Run the API and web Jest tests |
| `pnpm verify` | Type-check, lint and test |
| `pnpm lint` | Lint |
| `pnpm type-check` | Type-check |
| `pnpm format` | Format with Prettier |
| `pnpm clean` | Remove build output |
| `pnpm --filter @app-starter/api run test:e2e` | API end-to-end tests |

The API tests need PostgreSQL and Redis running and `app/apps/api/.env.test` (copy `.env.test.example`).

### Configuration

Each part reads its own env file. The example files list every variable:

- `app/.env.example`: host ports for the Compose containers
- `app/apps/api/.env.example` and `app/apps/api/.env.test.example`: API
- `app/apps/web/.env.example`: web app
- `app/apps/pipeline/.env.example`: digest worker

The demo's optional variables (`ANTHROPIC_API_KEY`, `ANTHROPIC_MODEL`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`) are described in `app/DEMO.md`.

### Deployment

`app/DEPLOY.md` is the deploy guide: web on Vercel, API and pipeline on Railway from their Dockerfiles, PostgreSQL on Supabase, Redis on Railway, and the extension loaded unpacked.

### Status and known gaps

- This is a hackathon build. All app code on `main` was committed on 2026-11-05.
- `app/DEPLOY.md` ends with a "Not verified yet" list: the API was type-checked without the generated Prisma client, and the Triggerware table and trigger setup uses guessed formats.
- The brains, saves, issues, API token and internal API modules, the pipeline and the extension have no tests. The existing tests cover the starter's code.
- The CI workflow is at `app/.github/workflows/ci.yml`. GitHub only reads workflows from `.github/workflows` at the repository root, so it does not run in this repo.
- `app/README.md`, `app/apps/api/README.md` and `app/apps/web/README.md` came with the starter and still describe the template. `app/DEMO.md`, `app/DEPLOY.md`, `app/apps/pipeline/README.md` and `app/apps/extension/README.md` describe Outside-In Brain.
- `app/LICENSE` is the MIT license that came with the starter. The repo root has no license file.
- `DELETED.md` records local files that were deleted to free disk space, and how to recreate them.
