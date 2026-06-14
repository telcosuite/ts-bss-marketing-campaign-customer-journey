# Marketing, Campaign, And Customer Journey App Modules And Features

Reviewed: 2026-06-06

This document expands each app module into feature-level planning guidance. It should be used to create epics, stories, API contracts, event contracts, screens, permissions, and test cases.

Source overview: [marketing-campaign-customer-journey.md](../marketing-campaign-customer-journey.md)

## App-Level Feature Principles

- Every feature must have an owning module and an owning app API.
- UI actions must call app APIs rather than writing directly to shared data stores.
- Cross-app reads should use APIs, subscribed events, governed projections, or data products.
- Each module should expose enough lifecycle state for operations, audit, automation, and customer/partner visibility.
- Feature design must include happy path, exception path, audit path, and reporting path.

## App Data Ownership Context

Owns segments, audience snapshots, campaign definitions, journey definitions, treatment rules, contact-policy decisions, and journey state. Consent remains mastered by Customer And Party 360.

## First Release Context

Deliver audience segmentation, campaign-offer linkage, contact-policy check, and journey state tracking. Integrate with external martech only where needed, while keeping telecom eligibility and contact policy in our suite.

## Module 1: Segment And Audience

Anchor: `segment-and-audience`

### Capability Intent

Define customer, prospect, household, enterprise, partner, and account segments. Use product holding, usage, serviceability, billing, assurance, churn, loyalty, and channel signals. Govern refresh, consent eligibility, suppression, and exports.

### Primary Personas Supported

- Marketing manager: plans campaigns and audience strategies.
- Campaign manager: configures launch windows, offers, channels, budgets, and performance tracking.
- Retention manager: manages save offers, churn actions, and loyalty treatments.
- Customer experience owner: designs assisted and digital journeys.
- Compliance user: verifies consent, suppression, frequency caps, and contact rules.

### Feature Backlog Candidates

- Define customer.
- And account segments.
- Use product holding.
- Serviceability.
- And channel signals.
- Govern refresh.
- Consent eligibility.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for segment and audience records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate segment and audience changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for segment and audience work. |
| API and event behavior | Expose command, query, and event contracts for segment and audience so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Segment And Audience | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate segment and audience state available through APIs |
| Handle Segment And Audience exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Segment And Audience performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF629](../../../../references/tmforum-open-apis/openapi-specs/TMF629_CustomerManagement), [TMF632](../../../../references/tmforum-open-apis/openapi-specs/TMF632_PartyManagement), [TMF637](../../../../references/tmforum-open-apis/openapi-specs/TMF637_ProductInventory), [TMF677](../../../../references/tmforum-open-apis/openapi-specs/TMF677_UsageConsumption), [TMF644](../../../../references/tmforum-open-apis/openapi-specs/TMF644_Privacy)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 2: Campaign Planning And Offer Targeting

Anchor: `campaign-planning-and-offer-targeting`

### Capability Intent

Plan acquisition, upsell, cross-sell, retention, win-back, migration, device, loyalty, and enterprise campaigns. Connect campaigns to offers, promotions, eligibility, channels, dates, approvals, A/B tests, holdouts, and metrics.

### Primary Personas Supported

- Marketing manager: plans campaigns and audience strategies.
- Campaign manager: configures launch windows, offers, channels, budgets, and performance tracking.
- Retention manager: manages save offers, churn actions, and loyalty treatments.
- Customer experience owner: designs assisted and digital journeys.
- Compliance user: verifies consent, suppression, frequency caps, and contact rules.

### Feature Backlog Candidates

- Plan acquisition.
- And enterprise campaigns.
- Connect campaigns to offers.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for campaign planning and offer targeting records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate campaign planning and offer targeting changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for campaign planning and offer targeting work. |
| API and event behavior | Expose command, query, and event contracts for campaign planning and offer targeting so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Campaign Planning And Offer Targeting | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate campaign planning and offer targeting state available through APIs |
| Handle Campaign Planning And Offer Targeting exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Campaign Planning And Offer Targeting performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF620](../../../../references/tmforum-open-apis/openapi-specs/TMF620_ProductCatalog), [TMF671](../../../../references/tmforum-open-apis/openapi-specs/TMF671_Promotion), [TMF679](../../../../references/tmforum-open-apis/openapi-specs/TMF679_ProductOfferingQualification), [TMF680](../../../../references/tmforum-open-apis/openapi-specs/TMF680_Recommendation), [TMF681](../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 3: Journey Orchestration

Anchor: `journey-orchestration`

### Capability Intent

Design onboarding, buying, renewal, upgrade, relocation, complaint, care, payment recovery, and retention journeys. Track state, next-best action, abandonment, conversion, fallout, and customer experience signals.

### Primary Personas Supported

- Marketing manager: plans campaigns and audience strategies.
- Campaign manager: configures launch windows, offers, channels, budgets, and performance tracking.
- Retention manager: manages save offers, churn actions, and loyalty treatments.
- Customer experience owner: designs assisted and digital journeys.
- Compliance user: verifies consent, suppression, frequency caps, and contact rules.

### Feature Backlog Candidates

- Design onboarding.
- Payment recovery.
- And retention journeys.
- Next-best action.
- And customer experience signals.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for journey orchestration records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate journey orchestration changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for journey orchestration work. |
| API and event behavior | Expose command, query, and event contracts for journey orchestration so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Journey Orchestration | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate journey orchestration state available through APIs |
| Handle Journey Orchestration exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Journey Orchestration performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF680](../../../../references/tmforum-open-apis/openapi-specs/TMF680_Recommendation), [TMF683](../../../../references/tmforum-open-apis/openapi-specs/TMF683_PartyInteraction), [TMF681](../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication), [TMF663](../../../../references/tmforum-open-apis/openapi-specs/TMF663_ShoppingCart), [TMF622](../../../../references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder), [TMF621](../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 4: Retention And Loyalty Treatment

Anchor: `retention-and-loyalty-treatment`

### Capability Intent

Define churn-risk treatments, save offers, renewal treatments, loyalty benefits, service recovery gestures, eligibility, approval, acceptance, cost, and outcome.

### Primary Personas Supported

- Marketing manager: plans campaigns and audience strategies.
- Campaign manager: configures launch windows, offers, channels, budgets, and performance tracking.
- Retention manager: manages save offers, churn actions, and loyalty treatments.
- Customer experience owner: designs assisted and digital journeys.
- Compliance user: verifies consent, suppression, frequency caps, and contact rules.

### Feature Backlog Candidates

- Define churn-risk treatments.
- Renewal treatments.
- Loyalty benefits.
- Service recovery gestures.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for retention and loyalty treatment records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate retention and loyalty treatment changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for retention and loyalty treatment work. |
| API and event behavior | Expose command, query, and event contracts for retention and loyalty treatment so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Retention And Loyalty Treatment | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate retention and loyalty treatment state available through APIs |
| Handle Retention And Loyalty Treatment exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Retention And Loyalty Treatment performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF658](../../../../references/tmforum-open-apis/openapi-specs/TMF658_LoyaltyManagement), [TMF680](../../../../references/tmforum-open-apis/openapi-specs/TMF680_Recommendation), [TMF671](../../../../references/tmforum-open-apis/openapi-specs/TMF671_Promotion), [TMF678](../../../../references/tmforum-open-apis/openapi-specs/TMF678_CustomerBill), [TMF621](../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Module 5: Contact Policy And Consent Enforcement

Anchor: `contact-policy-and-consent-enforcement`

### Capability Intent

Enforce consent, communication preferences, quiet hours, frequency caps, suppression lists, regulatory rules, customer-protection policies, and auditable contact decisions.

### Primary Personas Supported

- Marketing manager: plans campaigns and audience strategies.
- Campaign manager: configures launch windows, offers, channels, budgets, and performance tracking.
- Retention manager: manages save offers, churn actions, and loyalty treatments.
- Customer experience owner: designs assisted and digital journeys.
- Compliance user: verifies consent, suppression, frequency caps, and contact rules.

### Feature Backlog Candidates

- Enforce consent.
- Communication preferences.
- Frequency caps.
- Suppression lists.
- Regulatory rules.
- Customer-protection policies.
- And auditable contact decisions.

### Feature Groups

| Feature group | Feature detail |
| --- | --- |
| Record and lifecycle management | Create, search, view, update, retire, reinstate, and track lifecycle state for contact policy and consent enforcement records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. |
| Validation, policy, and eligibility | Validate contact policy and consent enforcement changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. |
| Work queues and approvals | Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. |
| Search, timeline, and operational views | Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for contact policy and consent enforcement work. |
| API and event behavior | Expose command, query, and event contracts for contact policy and consent enforcement so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. |
| Audit, evidence, and reporting | Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. |

### User Journey Coverage

| Journey | Trigger | App behavior | Successful outcome |
| --- | --- | --- | --- |
| Maintain Contact Policy And Consent Enforcement | User creates or updates domain information | Validate context, capture change, publish event, update projections | Accurate contact policy and consent enforcement state available through APIs |
| Handle Contact Policy And Consent Enforcement exception | Conflict, validation failure, policy exception, fallout, or missing dependency | Route to owner, capture evidence, resolve or escalate, notify dependent work | Exception closed with auditable reason and downstream handoff |
| Review Contact Policy And Consent Enforcement performance | Supervisor, planner, compliance, or operations user needs visibility | Filter records, inspect trend, export/report, create follow-up task | Actionable operational insight and accountable next step |

### API And Integration Alignment

Related APIs and API areas: [TMF644](../../../../references/tmforum-open-apis/openapi-specs/TMF644_Privacy), [TMF681](../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication), [TMF629](../../../../references/tmforum-open-apis/openapi-specs/TMF629_CustomerManagement), [TMF683](../../../../references/tmforum-open-apis/openapi-specs/TMF683_PartyInteraction)

Implementation guidance:

- Provide create, read, update, lifecycle transition, search, event notification, and audit retrieval behavior where the domain lifecycle requires it.
- Publish domain events for state changes that other apps need for projections, workflow triggers, analytics, or customer/partner communication.
- Keep integration retries, idempotency keys, correlation IDs, and external reference IDs visible to operators.

### Data, Control, And Reporting Needs

- Store app-owned operational records in the app's logical database defined in the database setup document.
- Store external IDs, source channel, owner, status reason, timestamps, and relationship references needed for traceability.
- Provide operational metrics for volume, aging, fallout, SLA/OLA status, exception rate, policy overrides, and automation success.
- Support role-based access, tenant/region boundaries, sensitive-data masking, and export controls where applicable.

### First Release Interpretation

For the first release, implement the minimum lifecycle, search, validation, API, event, audit, and operational queue behavior needed for this module to participate in the app's core workflow. Advanced automation, AI assistance, bulk optimization, simulation, and deep analytics can follow after the app proves the core operating loop.

## Critical Feature Review Enhancements (2026-06-14)

### Critical Assessment

The baseline modules are directionally right, but marketing must not become an unsafe shadow customer database. This app needs governed audience snapshots, consent/contact-policy enforcement, offer eligibility, journey state, treatment evidence, suppression handling, campaign measurement, and clear handoffs to sales, care, digital, and notification apps.

### Enhancements To Add

| Enhancement | Modules | Implementation need |
| --- | --- | --- |
| Audience snapshot governance | Segment And Audience | Build audience snapshots from customer, consent, product, usage, billing, loyalty, and risk projections with source lineage, refresh time, retention, and suppression status. |
| Campaign readiness and approval | Campaign Planning And Offer Targeting | Validate offer availability, promotion status, eligibility, serviceability, channel, budget, legal copy, consent, contact policy, and approval evidence before launch. |
| Contact policy decision service | Contact Policy And Consent Enforcement | Enforce consent, purpose, frequency cap, quiet hours, vulnerability, market, language, residency, opt-out, and suppression rules for each touch. |
| Journey state and treatment workbench | Journey Orchestration; Retention And Loyalty Treatment | Manage triggered journeys, next-best treatment, holdout/control groups, fallback paths, exit criteria, and handoff to sales/care/digital. |
| Retention and churn treatment board | Retention And Loyalty Treatment | Prioritize churn risk, complaint/billing/service signals, loyalty status, treatment eligibility, expected value, and save-offer approval. |
| Campaign performance loop | Campaign Planning And Offer Targeting; Journey Orchestration | Track sends, contacts, conversions, opt-outs, complaints, revenue, churn impact, cost, and attribution back to audience/treatment version. |
| Suppression and compliance evidence | Contact Policy And Consent Enforcement | Preserve why a customer was included/excluded, which consent/profile was used, and which policy decision protected the customer. |

### Required Screens

| Screen | Required behavior |
| --- | --- |
| Audience builder | Source filters, projected counts, consent/suppression checks, refresh status, sample records, and export restrictions. |
| Campaign launch checklist | Offer/promotion readiness, legal approval, budget, channel, contact policy, holdout, schedule, and blockers. |
| Journey operations board | Active journeys, stuck states, next actions, treatment outcomes, opt-outs, complaints, and handoff status. |
| Contact policy inspector | Decision reason, consent profile, frequency cap, suppression, vulnerability, market/language, and audit trail. |

### Open-Source Decision Points

| Need | Candidate options | Decision prompt |
| --- | --- | --- |
| Audience query and segmentation | PostgreSQL read models/materialized views; DuckDB offline analysis; Apache Superset for analysis | Start with governed PostgreSQL projections; ask before adding analytics engines. |
| Journey orchestration | Spring state machines/table workflows; Flowable/Camunda Community | Ask before adding a workflow engine; use one only if journey branching and retries require it. |
| Decisioning/personalization | Deterministic rules; Drools/Kogito; governed ML service later | Do not add ML by default; require explainability, consent, and measurement before personalization. |

### API/Event/Data Additions

| Area | Additions |
| --- | --- |
| APIs | Audience build/approve/refresh, campaign readiness validate, contact policy evaluate, journey state update, treatment decision record, suppression explain, performance ingest. |
| Events | `AudienceSnapshotCreated`, `CampaignApproved`, `CampaignLaunched`, `ContactPolicyDecisionMade`, `JourneyStateChanged`, `TreatmentPresented`, `SuppressionApplied`, `CampaignPerformanceUpdated`. |
| Data | Marketing stores audience snapshots and treatment decisions; customer identity, consent, product inventory, billing, usage, and loyalty records remain mastered by owning apps. |

### First Release Scope

Include audience snapshot governance, campaign launch checklist, contact policy evaluation, journey state board, retention treatment board, and performance loop. Defer advanced personalization and omnichannel journey automation until consent-safe measurement is reliable.
