# HearthOS — as-built boundaries

The existing public `halvrenofviryel/hearthos` identity is preserved. [README](../../README.md) is the richer project guide; this note records migration scope.

[packages/core](../../packages/core/) contains TypeScript policy, planner, orchestrator, audit/activity stream, household state, safety and approval gates. Its deterministic mock adapter permits offline testing. [theme-sdk](../../packages/theme-sdk/) defines UI themes. [apps/demo](../../apps/demo/) is a browser-only demonstration; chat and console are reference surfaces. [services/api](../../services/api/) uses Express, Prisma and a development SQLite database.

The current Core package has no direct Python Phionyx Core integration. Shared terminology is not proof of runtime integration. Proposal, approval and execution remain distinct. A model adapter change must not bypass application policy or parent approval. The original README describes a reference implementation, not a certified family service.
