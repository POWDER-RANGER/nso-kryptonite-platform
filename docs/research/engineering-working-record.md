# Engineering working record

Recorded 2026-12-15. This is a reconstruction from available conversation context, not a raw transcript, hidden model scratchpad, or backend trace.

## Initial objective
Implement NSO Kryptonite as a functional authorized cybersecurity range with testing, training and operator-versus-operator competition.

## Implementation history
- Created feature branch feat/safe-range-training-competition and draft PR #6.
- Implemented deterministic scenario engine with identity anomaly, wireless baseline drift and protocol anomaly scenarios, each with four synthetic stages.
- Added Red stage advancement, Blue investigation, containment and detection responses, scoring, finish and abort.
- Added REST/tRPC interfaces, in-memory session storage, range UI and debrief.
- Separated Hono application from boot; added same-origin static SPA serving; removed wildcard CORS; disabled production scaffold endpoints and production tRPC session procedures.
- Added production role bearer credentials RANGE_RED_TOKEN, RANGE_BLUE_TOKEN and RANGE_FACILITATOR_TOKEN, requiring distinct secrets of at least 32 characters. Added tab-scoped UI credential handling. Local development permits unauthenticated access.
- Added optional MySQL snapshot storage via RANGE_STORAGE=mysql and DATABASE_URL; memory remains default. Status describes configured mode, not verified connectivity.
- Added alternating Red advance, Blue response and Blue handoff; completion after final handoff; score-based winner.
- Replaced simulated command-line telemetry with read-only diagnostics: help, status, healthcheck, scenarios, sessions, scope, mesh, clear.
- Added debrief JSON export.
- Added TESTING mode with deterministic detection-rule parser: source and severity filters, contains matching, semicolon/newline field separators, comma OR within fields, AND between fields.
- Added TP, FP, FN, precision, recall and pass criteria; passing requires all positives and no false positives. Blue receives 15 points once for passing.
- Added synthetic fixture endpoint and corpus UI; ground truth uses stages 2 and 3.
- Added Vitest test source for engine, API, authorization, router and storage.
- Created feat/nso-kryptonite-detection-testing from main; attempted sequential transfer of 28 files. Final transfer outcome unavailable in retained context.

## Technical decisions and limitations
- Synthetic fixtures are deliberate educational inputs, not real sensor observations.
- Shared role credentials are not individual identities, MFA or private team access.
- Public fixtures may reveal competition answers.
- MySQL snapshots have not been validated against a running database; concurrency-safe transactions are not established.
- Detection syntax is custom, not Sigma, YARA or KQL.
- Some UI stage counts and documentation may be stale.
- Some late file updates omitted branch targeting; a documentation update returned HTTP 409. Success must not be inferred for these operations.
- Dependency and lockfile consistency remains unverified.
- No confirmed test execution, build, browser validation or deployment is present in the retained record.
- No merge or production readiness claim is justified by this record.

## Artifact inventory for reconciliation
.env.example
README.md
api/app.ts
api/boot.ts
api/queries/connection.ts
api/queries/range-auth.ts
api/queries/range-store.ts
api/router.ts
db/schema.ts
docs/IMPLEMENTATION_STATUS.md
docs/OPERATOR.md
drizzle.config.ts
engine/scenario/simulator.ts
ops/docker/api.Dockerfile
package.json
src/components/layout/Layout.tsx
src/components/layout/RangeAccess.tsx
src/components/war-room/CommandLine.tsx
src/components/war-room/TelemetryStream.tsx
src/lib/range-api.ts
src/pages/DebriefRoom.tsx
src/pages/RangeRoom.tsx
tests/range-api-auth.test.ts
tests/range-api.test.ts
tests/range-auth.test.ts
tests/range-router.test.ts
tests/range-store.test.ts
tests/scenario-simulator.test.ts

## Evidence gaps
Original conversation export, raw tool request/response records, original screen recordings, exact UTC timestamps, model routing metadata, provider job identifiers, execution intervals, retry/resume history, and independent record comparisons remain outstanding. No private chain-of-thought or hidden scratchpad is included or represented as recovered.

## Next verification
Reconcile both feature branches and PR state; preserve immutable commit references; inspect dependency lockfile; execute Linux tests and build; verify authorization, persistence and browser lifecycle. Record failures as well as successes. Do not conflate new validation activity with historical execution.
