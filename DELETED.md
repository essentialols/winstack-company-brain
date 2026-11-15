# Deleted items

- 2026-11-12 app/node_modules (1.0 GB): gitignored dependencies. Recreate: `cd app && pnpm install --frozen-lockfile`.
- 2026-11-14 app/SPEC.md: build brief for the agents that scaffolded the Outside-In Brain app. Its product overview moved to app/README.md; the rest is in the schema, Swagger, and the pipeline and extension READMEs. Recover: `git show d199d2e:app/SPEC.md`.
- 2026-11-14 app/apps/web/.next (307 MB), app/apps/api/dist, app/packages/shared/dist, app/apps/{api,web,pipeline}/node_modules, app/packages/shared/node_modules, app/.turbo: gitignored build output and the broken pnpm links left after the 2026-11-12 deletion. Recreate: `cd app && pnpm install --frozen-lockfile && pnpm build`.
