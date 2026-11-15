# @app-starter/web

Next.js App Router frontend. It calls the API at `NEXT_PUBLIC_API_URL`. The [root README](../../README.md) covers setup; this file covers what is specific to the web app.

## Run

```bash
cp .env.example .env.local   # sets PORT=3100 and NEXT_PUBLIC_API_URL
pnpm --filter @app-starter/web dev
```

The dev script loads `.env.local`, then `.env`. Variables prefixed `NEXT_PUBLIC_` are exposed to the browser; everything else stays on the server. `NEXT_PUBLIC_API_URL` is the API origin without `/api`.

```bash
pnpm --filter @app-starter/web build
pnpm --filter @app-starter/web start
```

For the no-login demo, which runs without the API, see [DEMO.md](../../DEMO.md).

## Structure

- Routes live in `src/app/`, using the App Router. Global styles are in `src/app/globals.css`.
- The shared component set is in `src/components/ui/`. Use it before writing a new component.
- Types shared with the API come from `@app-starter/shared`.

The frontend conventions are in [AGENTS.md](../../AGENTS.md).
