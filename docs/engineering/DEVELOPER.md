# HearthOS development

Use this independent checkout, with its existing public remote and preserved history. [pnpm-lock.yaml](../../pnpm-lock.yaml) and [package.json](../../package.json) define the workspace; use Node>=20 and pnpm9.15.0, then `pnpm install --frozen-lockfile`.

For bounded offline work, run `pnpm --dir packages/core test` and `pnpm --dir packages/core exec tsc --noEmit --incremental false`. The shared engineering config runs those same package tools from the repo root. No original dependency link is required after a normal install.

The API integration tests require their own seeded database. Never point migration tests at a family or original development database. Use an isolated database and the existing Prisma setup instructions in [README](../../README.md) for a separately authorized API test run. Live Ollama/provider adapters were not used. Browser surfaces and deployment remain separate checks.
