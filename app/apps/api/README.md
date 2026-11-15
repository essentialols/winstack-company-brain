# @app-starter/api

NestJS API. It owns the database and the business logic for the web app, the Chrome extension and the digest pipeline. The [root README](../../README.md) covers setup; this file covers what is specific to the API.

## Run

```bash
pnpm --filter @app-starter/api dev   # http://localhost:3101/api, with hot reload
```

Swagger lists the routes at `http://localhost:3101/api/docs`. Environment variables are documented in `.env.example`, and [docs/integrations.md](../../docs/integrations.md) covers the optional ones.

## Database

The data model is `prisma/schema.prisma`. Read it there rather than a copy here.

```bash
pnpm --filter @app-starter/api prisma:generate
pnpm --filter @app-starter/api prisma:migrate         # create and apply a migration (dev)
pnpm --filter @app-starter/api prisma:migrate:deploy  # apply migrations (production)
pnpm --filter @app-starter/api prisma:studio          # browse the data
pnpm --filter @app-starter/api prisma:seed
```

Do not run `prisma migrate reset` to fix a migration problem, because it drops the database. [docs/troubleshooting.md](../../docs/troubleshooting.md) has the safe paths.

## Tests

```bash
pnpm --filter @app-starter/api test          # unit
pnpm --filter @app-starter/api test:e2e      # end to end
pnpm --filter @app-starter/api test:cov      # coverage
```

`jest.setup.js` loads `.env.test` and `.env.test.local`, never `.env`. Copy `.env.test.example` to `.env.test` and point `DATABASE_URL` at a separate test database so the tests cannot touch your development data.

## Layout

One NestJS module per domain under `src/`. The backend conventions are in [AGENTS.md](../../AGENTS.md).
