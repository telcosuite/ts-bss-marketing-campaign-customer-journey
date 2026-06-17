# Marketing, Campaign, And Customer Journey Phase Discovery

## App Identity

| Field | Value |
| --- | --- |
| Suite | BSS Commercial |
| App | Marketing, Campaign, And Customer Journey |
| App slug | `marketing-campaign-customer-journey` |
| Implementation repo | `ts-bss-marketing-campaign-customer-journey` |
| Database | `ts_bss_commercial` |
| Schema | `marketing_journey` |
| APIs | TMF629, TMF632, TMF637, TMF677, TMF644, TMF620, TMF671, TMF679, TMF680, TMF681, TMF683, TMF663, TMF622, TMF621, TMF658, TMF678 |
| Generated date | 2026-06-17 |
| Phase/task signature | 5 phases / P01=14, P02=3, P03=3, P04=3, P05=5 |

Phase count decision: 5 phases are evidence-derived from the current app-repo state, P01 runtime bootstrap requirements, and 5 build-ready feature files grouped by lifecycle, UI/API/data/event ownership, integration risk, and release gates.

Repeated skeleton audit: Evidence-derived and accepted for this app. Even when another app shares a phase/task-count signature, this discovery file cites this app's feature files, phase files, current repo state, and split/merge decisions; regenerate and split or merge phases if those inputs change.

## Input Evidence Inventory

| Evidence | Link | Status |
| --- | --- | --- |
| App implementation usage | [../implementation-file-usage.md](../implementation-file-usage.md) | Present |
| App README | [../README.md](../README.md) | Present |
| Modules and features | [../modules-and-features.md](../modules-and-features.md) | Present |
| Personas and journeys | [../personas-and-user-journeys.md](../personas-and-user-journeys.md) | Present |
| Suite data model | [../../data-model.md](../../data-model.md) | Present |
| Suite tech/UI guidance | [../../tech-and-ui-guidance.md](../../tech-and-ui-guidance.md) | Present |
| Suite implementation guide | [../../implementation-file-usage-guide.md](../../implementation-file-usage-guide.md) | Present |
| Repository strategy | [../../../../repository-strategy.md](../../../../repository-strategy.md) | Present |
| Feature: Campaign Planning And Offer Targeting | [../features/campaign-planning-and-offer-targeting.md](../features/campaign-planning-and-offer-targeting.md) | Present |
| Feature: Contact Policy And Consent Enforcement | [../features/contact-policy-and-consent-enforcement.md](../features/contact-policy-and-consent-enforcement.md) | Present |
| Feature: Journey Orchestration | [../features/journey-orchestration.md](../features/journey-orchestration.md) | Present |
| Feature: Retention And Loyalty Treatment | [../features/retention-and-loyalty-treatment.md](../features/retention-and-loyalty-treatment.md) | Present |
| Feature: Segment And Audience | [../features/segment-and-audience.md](../features/segment-and-audience.md) | Present |

## App Repository Current State Inventory

| Marker | Value |
| --- | --- |
| Repo exists | Yes |
| Runnable frontend: | No |
| Runnable backend: | No |
| App-specific migrations: | Yes |
| OpenAPI contract | Yes |
| Event contracts | Yes |
| Deployment skeleton | Yes |
| CI workflow | No |
| Current implementation conclusion: | Keep the zero-to-one foundation explicit until runnable frontend, backend, migrations, contracts, CI, deployment, and proof-slice evidence are all present in `ts-bss-marketing-campaign-customer-journey`. |

## Feature/Module Cluster Analysis

| Feature | Feature ID | Source detail carried into tasks | Implementing task IDs | Phase |
| --- | --- | --- | --- | --- |
| [Campaign Planning And Offer Targeting](../features/campaign-planning-and-offer-targeting.md) | F-marketing-campaign-customer-journey-001 |  | DT-02-marketing-campaign-customer-journey-P03-T001, DT-02-marketing-campaign-customer-journey-P03-T002, DT-02-marketing-campaign-customer-journey-P03-T003 | P03 - Campaign Planning And Offer Targeting |
| [Contact Policy And Consent Enforcement](../features/contact-policy-and-consent-enforcement.md) | F-marketing-campaign-customer-journey-001 |  | DT-02-marketing-campaign-customer-journey-P04-T001, DT-02-marketing-campaign-customer-journey-P04-T002, DT-02-marketing-campaign-customer-journey-P04-T003 | P04 - Contact Policy And Consent Enforcement |
| [Journey Orchestration](../features/journey-orchestration.md) | F-marketing-campaign-customer-journey-001 |  | DT-02-marketing-campaign-customer-journey-P05-T001, DT-02-marketing-campaign-customer-journey-P05-T002, DT-02-marketing-campaign-customer-journey-P05-T005 | P05 - Journey Orchestration Retention And Loyalty Treatment |
| [Retention And Loyalty Treatment](../features/retention-and-loyalty-treatment.md) | F-marketing-campaign-customer-journey-001 |  | DT-02-marketing-campaign-customer-journey-P05-T003, DT-02-marketing-campaign-customer-journey-P05-T004, DT-02-marketing-campaign-customer-journey-P05-T005 | P05 - Journey Orchestration Retention And Loyalty Treatment |
| [Segment And Audience](../features/segment-and-audience.md) | F-marketing-campaign-customer-journey-001 |  | DT-02-marketing-campaign-customer-journey-P02-T001, DT-02-marketing-campaign-customer-journey-P02-T002, DT-02-marketing-campaign-customer-journey-P02-T003 | P02 - Segment And Audience Foundation |

## Phase Decision Matrix

| Phase file | Task count | Evidence basis | Exit gate |
| --- | --- | --- | --- |
| [P01-from-scratch-app-foundation-and-delivery-runtime.md](P01-from-scratch-app-foundation-and-delivery-runtime.md) | 14 | The planning pack and local repo inspection do not prove a complete runnable implementation for `ts-bss-marketing-campaign-customer-journey`; this from-scratch foundation phase creates the app-root runtime, governance, contracts, data, CI, deployment, observability, and proof slice before feature delivery. | A clean checkout of `ts-bss-marketing-campaign-customer-journey` can run Angular and Spring Boot, apply `marketing_journey` migrations, validate contracts/events, run Docker Compose and Helm checks, and prove one UI/API/data/event slice. |
| [P02-segment-and-audience-foundation.md](P02-segment-and-audience-foundation.md) | 3 | Build the Segment And Audience capability cluster for Marketing, Campaign, And Customer Journey, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Marketing, Campaign, And Customer Journey can execute the Segment And Audience workflows through UI, API, `marketing_journey` persistence, outbox events, audit evidence, and release tests. |
| [P03-campaign-planning-and-offer-targeting.md](P03-campaign-planning-and-offer-targeting.md) | 3 | Build the Campaign Planning And Offer Targeting capability cluster for Marketing, Campaign, And Customer Journey, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Marketing, Campaign, And Customer Journey can execute the Campaign Planning And Offer Targeting workflows through UI, API, `marketing_journey` persistence, outbox events, audit evidence, and release tests. |
| [P04-contact-policy-and-consent-enforcement.md](P04-contact-policy-and-consent-enforcement.md) | 3 | Build the Contact Policy And Consent Enforcement capability cluster for Marketing, Campaign, And Customer Journey, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Marketing, Campaign, And Customer Journey can execute the Contact Policy And Consent Enforcement workflows through UI, API, `marketing_journey` persistence, outbox events, audit evidence, and release tests. |
| [P05-journey-orchestration-retention-and-loyalty-treatment.md](P05-journey-orchestration-retention-and-loyalty-treatment.md) | 5 | Build the Journey Orchestration, Retention And Loyalty Treatment capability cluster for Marketing, Campaign, And Customer Journey, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Marketing, Campaign, And Customer Journey can execute the Journey Orchestration, Retention And Loyalty Treatment workflows through UI, API, `marketing_journey` persistence, outbox events, audit evidence, and release tests. |

## Split/Merge Decisions

- P01 remains the app-runtime foundation because the local repo inspection does not prove a complete runnable implementation for `ts-bss-marketing-campaign-customer-journey`.
- Feature phases are grouped from source `features/*.md` files by lifecycle ownership, UI workbench/API/data/event coupling, security/privacy controls, observability, and release-test needs.
- Every feature file appears in task `Source evidence`, the tracker coverage matrix, and this discovery artifact; tracker-only feature references are not accepted as coverage.
- Generic phase names from older task packs are retired by this refresh and replaced with feature-derived phase names.

## Validator and Regeneration Notes

- Run `python3 telcosuite-skills/skills/tmf-dev-task-planner/scripts/validate_dev_tasks.py --root ts-planning/planning/suite-details/02-bss-commercial/marketing-campaign-customer-journey --strict` after refresh.
- Re-run the mirror driver after validation so `ts-bss-marketing-campaign-customer-journey/dev-tasks/` remains byte-identical to the planning source.
- If a source feature changes, refresh this app pack and verify phase count, feature coverage, task detail quality, and mirror parity again.
