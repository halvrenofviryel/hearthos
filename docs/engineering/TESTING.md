# HearthOS validation

At the new source location, all 159 Core cases across ten files and TypeScript no-emit passed. JUnit and raw logs are retained in workspace `evidence/reconciliation-2026-11-27/new-location-checks/node/`.

This run used Node22.23.2 and existing read-only dependency packages through temporary links removed after the checks. All source files and test configuration came from this checkout. This is new-location execution evidence, not clean-machine dependency installation evidence.

The README's 174-test historical claim includes 15 API/database cases that were not rerun. They are not counted in this migration result. Full browser builds, API persistence behavior, live adapters and customer release qualification remain unmeasured.
