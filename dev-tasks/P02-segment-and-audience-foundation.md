# Marketing, Campaign, And Customer Journey P02 - Segment And Audience Foundation Development Tasks

Suite: BSS Commercial

App: Marketing, Campaign, And Customer Journey

App slug: `marketing-campaign-customer-journey`

Implementation repository: `ts-bss-marketing-campaign-customer-journey`

Phase: P02 - Segment And Audience Foundation

Phase file: `P02-segment-and-audience-foundation.md`

Phase rationale: Build the Segment And Audience capability cluster for Marketing, Campaign, And Customer Journey, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work.

Phase exit gate: Marketing, Campaign, And Customer Journey can execute the Segment And Audience workflows through UI, API, `marketing_journey` persistence, outbox events, audit evidence, and release tests.

Out of scope for this phase: Runtime bootstrap is in P01; unrelated feature clusters and post-launch operations remain in their own phases.

Source tracker: [development-task-tracker.md](development-task-tracker.md)

Repository strategy: [TelcoSuite Repository Strategy](../../../../repository-strategy.md)

## Phase Coverage

- [Segment And Audience](../features/segment-and-audience.md)

## Phase Tasks

### DT-02-marketing-campaign-customer-journey-P02-T001: Build Segment And Audience API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P02 - Segment And Audience Foundation |
| Priority | P0 |
| Source evidence | [Segment And Audience](../features/segment-and-audience.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../marketing-campaign-customer-journey.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Segment And Audience |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/bsscommercial/marketingcampaigncustomerjourney/SegmentAndAudienceController.java`, `marketing_journey.segment_and_audience`, `contracts/events/SegmentAndAudienceStateChangedEvent.json`, and `/api/02-bss-commercial/marketing-campaign-customer-journey/v1/segment-and-audience` |
| Dependencies | DT-02-marketing-campaign-customer-journey-P01-T013 |
| Outputs | `SegmentAndAudienceController`, `SegmentAndAudienceService`, `marketing_journey.segment_and_audience` migration, `SegmentAndAudienceStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/02-bss-commercial/marketing-campaign-customer-journey/v1/segment-and-audience` using TMF629, TMF632, TMF637, TMF644, TMF677, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Segment And Audience` state in `marketing_journey.segment_and_audience` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `SegmentAndAudienceStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: create or update, validate, close.
- Carry source details into code and tests for personas authorized operator and objects segment and audience; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/02-bss-commercial/marketing-campaign-customer-journey/v1/segment-and-audience`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `marketing_journey.segment_and_audience.id`, and appends `SegmentAndAudienceStateChangedEvent` to `marketing_journey.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/02-bss-commercial/marketing-campaign-customer-journey/v1/segment-and-audience/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Segment And Audience` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `marketing_journey.segment_and_audience` is required.

#### Definition Of Done

- `SegmentAndAudienceController`, service, repository, DTOs, validation, error model, and migration for `marketing_journey.segment_and_audience` are committed under `ts-bss-marketing-campaign-customer-journey`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/02-bss-commercial/marketing-campaign-customer-journey/v1/segment-and-audience`, `marketing_journey.segment_and_audience`, and `SegmentAndAudienceStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/02-bss-commercial/marketing-campaign-customer-journey/v1/segment-and-audience` return `403` and write a denial audit row instead of exposing `Segment And Audience` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `marketing_journey.segment_and_audience` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `SegmentAndAudienceStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Segment And Audience` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `marketing_journey.segment_and_audience` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `SegmentAndAudienceService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/02-bss-commercial/marketing-campaign-customer-journey/v1/segment-and-audience` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `marketing_journey.segment_and_audience` columns and indexes; event replay tests validate `contracts/events/SegmentAndAudienceStateChangedEvent.json` and `marketing_journey.event_outbox` ordering.

### DT-02-marketing-campaign-customer-journey-P02-T002: Build Segment And Audience workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P02 - Segment And Audience Foundation |
| Priority | P1 |
| Source evidence | [Segment And Audience](../features/segment-and-audience.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../marketing-campaign-customer-journey.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Segment And Audience |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/segment-and-audience/`, `tests/e2e/segment-and-audience.spec.ts`, Grafana panel `segment-and-audience`, and `docs/operations-runbook.md#segment-and-audience` |
| Dependencies | DT-02-marketing-campaign-customer-journey-P02-T001 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/segment-and-audience/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas authorized operator.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows create or update, validate, close, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/marketing-campaign-customer-journey/segment-and-audience`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Segment And Audience` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `segment-and-audience` refreshes, then it shows the metric and links to `docs/operations-runbook.md#segment-and-audience`.

#### Definition Of Done

- `frontend/src/app/pages/segment-and-audience/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/segment-and-audience.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Segment And Audience` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Segment And Audience` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/segment-and-audience.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-02-marketing-campaign-customer-journey-P02-T003: Prove Segment And Audience Foundation release gate, replay, and handoff evidence

| Field | Value |
| --- | --- |
| Phase | P02 - Segment And Audience Foundation |
| Priority | P1 |
| Source evidence | [Segment And Audience](../features/segment-and-audience.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../marketing-campaign-customer-journey.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Segment And Audience Foundation |
| Build area | Test/Ops/Release/Event |
| Target artifact | `tests/release/segment-and-audience-foundation.spec.ts`, `docs/release-notes/segment-and-audience-foundation.md`, Grafana dashboard `segment-and-audience-foundation`, and replay fixtures |
| Dependencies | DT-02-marketing-campaign-customer-journey-P02-T002 |
| Outputs | Release-gate test, replay/reconciliation evidence, accessibility/security/performance reports, dashboard/runbook links, support handoff notes |
| Missing evidence | No |

#### Implementation Notes

- Create a release-gate checklist for `segment-and-audience-foundation` covering Segment And Audience, with happy path, assisted path, negative path, edge cases, event replay, data reconciliation, security, accessibility, performance, and support evidence.
- Record producer and consumer acknowledgements for phase events, reconcile `marketing_journey.event_outbox`, and link replay fixtures and correlation IDs.
- Update `docs/operations-runbook.md`, `docs/release-notes/segment-and-audience-foundation.md`, and `development-task-tracker.md` with release evidence and unresolved blockers.

#### Acceptance Criteria

1. Given all tasks in `P02-segment-and-audience-foundation.md` are complete, when `tests/release/segment-and-audience-foundation.spec.ts` runs, then it returns exit code `0` and links evidence for UI, API, data, event, security, ops, and test gates.
2. Given a consumer rejects an event from `segment-and-audience-foundation`, when replay is triggered, then the replay fixture preserves `$.correlationId`, `$.eventId`, and consumer acknowledgement state.
3. Given release notes are generated, when support reviews `docs/release-notes/segment-and-audience-foundation.md`, then open blockers, rollback steps, runbook links, and ownership contacts are present.

#### Definition Of Done

- `tests/release/segment-and-audience-foundation.spec.ts`, replay fixtures, dashboard/runbook links, and release notes are committed.
- Accessibility, security, contract, migration, event replay, performance, and operational-readiness evidence is linked from the tracker.
- Open blockers have owner, due date, target increment, and rollback or removal criteria.

#### Negative Scenarios

- Do not mark the phase Done if event replay, reconciliation, accessibility, security, or downstream acknowledgement evidence is missing.
- Do not release `segment-and-audience-foundation` with unresolved cross-app writes, direct schema coupling, or stale source authority assumptions.
- Do not suppress failed release gates; record failures with owner, due date, and target increment.

#### Edge Cases

- Coordinated release gates may require downstream app windows; record scheduling, owner, and fallback route in release notes.
- Historical backfill, replay, bulk update, or migration repair runs must include preview, partial failure report, and rollback evidence.
- High-volume launch periods require dashboard thresholds, alert owners, queue back-pressure, and support escalation paths.

#### Test Expectations

- `tests/release/segment-and-audience-foundation.spec.ts`, `mvn test`, OpenAPI/event replay tests, Flyway checks, Playwright/Cypress E2E, accessibility, security, and k6/performance gates pass.
- `docker compose config`, clean-checkout smoke, `helm lint`, Kubernetes dry-run, dashboard JSON validation, and runbook link checks pass.
- Tracker evidence links command output, PRs, screenshots, replay payloads, dashboards, release notes, and support handoff notes.
