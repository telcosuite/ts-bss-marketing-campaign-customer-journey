| Field | Value |
| --- | --- |
| Feature ID | F-marketing-campaign-customer-journey-001 |
| App | Marketing Campaign Customer Journey |
| App slug | `marketing-campaign-customer-journey` |
| Module | Marketing, Campaign, And Customer Journey |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Campaign Planning And Offer Targeting Feature Specification


Reviewed: 2026-06-07

Suite: BSS Commercial

App: [Marketing, Campaign, And Customer Journey App](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `campaign-planning-and-offer-targeting`

## Feature Intent

Plan acquisition, upsell, cross-sell, retention, win-back, migration, device, loyalty, and enterprise campaigns. Connect campaigns to offers, promotions, eligibility, channels, dates, approvals, A/B tests, holdouts, and metrics.

Campaign Planning And Offer Targeting turns that intent into a controlled segmentation to campaign to journey orchestration to lead, retention, winback, loyalty, and care handoff capability: the app owns the campaign planning and offer targeting lifecycle state, validates customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality, and leaves customer, product, sales, billing, usage, care, notification, analytics, and partner channels consumers with auditable status rather than spreadsheet or direct-database workarounds.

## Personas Covered

- Marketing manager: plans campaigns and audience strategies.
- Campaign manager: configures launch windows, offers, channels, budgets, and performance tracking.
- Retention manager: manages save offers, churn actions, and loyalty treatments.
- Customer experience owner: designs assisted and digital journeys.
- Compliance user: verifies consent, suppression, frequency caps, and contact rules.

## Persona-Specific Outcomes

| Persona | Decision rights and jobs-to-be-done | Feature outcome |
| --- | --- | --- |
| Marketing manager | Acts on campaign planning and offer targeting only within audience selection, treatment eligibility, channel contact decision, suppression, journey transition, lead handoff, and retention/winback outcome decisions and role-based evidence visibility. | Marketing manager can complete, approve, monitor, or audit campaign planning and offer targeting with segment/campaign/journey/contact-policy context state, customer, product, sales, billing, usage, care, notification, analytics, and partner channels handoff status, and immutable policy/evidence trail. |
| Campaign manager | Acts on campaign planning and offer targeting only within audience selection, treatment eligibility, channel contact decision, suppression, journey transition, lead handoff, and retention/winback outcome decisions and role-based evidence visibility. | Campaign manager can complete, approve, monitor, or audit campaign planning and offer targeting with segment/campaign/journey/contact-policy context state, customer, product, sales, billing, usage, care, notification, analytics, and partner channels handoff status, and immutable policy/evidence trail. |
| Retention manager | Acts on campaign planning and offer targeting only within audience selection, treatment eligibility, channel contact decision, suppression, journey transition, lead handoff, and retention/winback outcome decisions and role-based evidence visibility. | Retention manager can complete, approve, monitor, or audit campaign planning and offer targeting with segment/campaign/journey/contact-policy context state, customer, product, sales, billing, usage, care, notification, analytics, and partner channels handoff status, and immutable policy/evidence trail. |
| Customer experience owner | Acts on campaign planning and offer targeting only within audience selection, treatment eligibility, channel contact decision, suppression, journey transition, lead handoff, and retention/winback outcome decisions and role-based evidence visibility. | Customer experience owner can complete, approve, monitor, or audit campaign planning and offer targeting with segment/campaign/journey/contact-policy context state, customer, product, sales, billing, usage, care, notification, analytics, and partner channels handoff status, and immutable policy/evidence trail. |
| Compliance user | Audits campaign planning and offer targeting decisions against consent, do-not-contact, purpose limitation, contact frequency cap, vulnerable-customer suppression, outage/collections suppression, data minimization, retention, accessibility, localization, and tenant isolation and can require correction or legal/regulatory evidence. | Compliance user can complete, approve, monitor, or audit campaign planning and offer targeting with segment/campaign/journey/contact-policy context state, customer, product, sales, billing, usage, care, notification, analytics, and partner channels handoff status, and immutable policy/evidence trail. |

## Core User Journeys Covered

| Step | User or system intent | Feature responsibility |
| ---: | --- | --- |
| 1 | Build segments and audiences from customer, product, usage, billing, assurance, serviceability, loyalty, and channel behavior. | Campaign Planning And Offer Targeting captures the intake and source authority for lead-to-order demand creation, trouble-to-resolve suppression, usage-to-cash retention treatment, and govern-to-comply consent enforcement; it records campaign planning and offer targeting state, correlation ID, source channel, owner, policy decision, and customer, product, sales, billing, usage, care, notification, analytics, and partner channels handoff evidence. |
| 2 | Plan campaign objectives, eligible offers, promotions, channels, launch windows, budgets, and success metrics. | Campaign Planning And Offer Targeting validates eligibility, policy, and dependency state for lead-to-order demand creation, trouble-to-resolve suppression, usage-to-cash retention treatment, and govern-to-comply consent enforcement; it records campaign planning and offer targeting state, correlation ID, source channel, owner, policy decision, and customer, product, sales, billing, usage, care, notification, analytics, and partner channels handoff evidence. |
| 3 | Orchestrate journeys across communication, recommendation, cart, order, ticket, appointment, billing, and care actions. | Campaign Planning And Offer Targeting orchestrates owned lifecycle updates and downstream handoffs for lead-to-order demand creation, trouble-to-resolve suppression, usage-to-cash retention treatment, and govern-to-comply consent enforcement; it records campaign planning and offer targeting state, correlation ID, source channel, owner, policy decision, and customer, product, sales, billing, usage, care, notification, analytics, and partner channels handoff evidence. |
| 4 | Enforce consent, contact policy, suppression, regulatory rules, and vulnerable-customer protections. | Campaign Planning And Offer Targeting routes fallout, approval, retry, cancellation, or compensation work for lead-to-order demand creation, trouble-to-resolve suppression, usage-to-cash retention treatment, and govern-to-comply consent enforcement; it records campaign planning and offer targeting state, correlation ID, source channel, owner, policy decision, and customer, product, sales, billing, usage, care, notification, analytics, and partner channels handoff evidence. |
| 5 | Measure conversion, churn reduction, save rate, channel effectiveness, and customer experience outcomes. | Campaign Planning And Offer Targeting publishes completion, reconciliation, and evidence events for lead-to-order demand creation, trouble-to-resolve suppression, usage-to-cash retention treatment, and govern-to-comply consent enforcement; it records campaign planning and offer targeting state, correlation ID, source channel, owner, policy decision, and customer, product, sales, billing, usage, care, notification, analytics, and partner channels handoff evidence. |

## Missing Use Cases And Scenarios

| Scenario | Required behavior |
| --- | --- |
| Happy path | Campaign Planning And Offer Targeting must support this path for campaign planning and offer targeting: A campaign manager selects a consented segment, attaches an approved product offering or promotion, and hands qualified leads or journeys to sales, digital, or care. |
| Assisted path | Campaign Planning And Offer Targeting must support this path for campaign planning and offer targeting: Marketing operations reviews excluded customers because consent, vulnerable-customer status, complaint state, billing arrears, or outage impact blocks contact. |
| Automated path | Campaign Planning And Offer Targeting must support this path for campaign planning and offer targeting: A real-time usage, churn, loyalty, or order event advances a journey state and triggers an approved treatment through the notification platform. |
| Channel path | Campaign Planning And Offer Targeting must support this path for campaign planning and offer targeting: Retail, partner, self-care, outbound, and contact-center channels receive the same treatment code, suppression decision, and attribution token. |
| Back-office path | Campaign Planning And Offer Targeting must support this path for campaign planning and offer targeting: Campaign analytics reconciles spend, attribution, lead conversion, opt-out rate, complaint rate, and retention outcome against the original audience snapshot. |
| Trouble-to-resolve suppression | Campaign Planning And Offer Targeting must support this path for campaign planning and offer targeting: Customers in active complaint, outage, service restriction, or hardship workflows are suppressed or routed to care-safe retention treatments. |

## Core Workflow And Control Points

| Control point | Required behavior | Evidence captured |
| --- | --- | --- |
| Trigger | Start campaign planning and offer targeting from a campaign plan, product launch, churn model signal, outage/service impact, collection suppression, loyalty trigger, winback event, or API journey event with source channel, actor, tenant, customer/account/product/order references where applicable, and idempotency key. | Intake timestamp, source, actor, correlation ID, initiating record, and submitted payload hash. |
| Validation | Validate customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality before mutating segment/campaign/journey/contact-policy context state or handing work to another app. | Validation result, policy decision, source authority, missing fields, and permitted next action. |
| Orchestration | Coordinate Customer And Party 360 for consent and customer state, Product And Offer Studio for offers and promotions, Sales CPQ for lead/opportunity and cart handoff, Billing and Usage for value/churn signals, Care for complaints and retention cases, notification platforms, data lakehouse, and partner channels using APIs, events, workflow tasks, or governed projections while preserving app mastership: Marketing, Campaign, And Customer Journey owns campaign intent, audience snapshots, contact-policy decisions, journey state, treatment assignment, and lead/opportunity handoff state while consuming customer, product, usage, billing, and consent masters. | Downstream owner, dependency state, request/response reference, retry counter, and event IDs. |
| Exception | Route campaign planning and offer targeting fallout, policy failures, manual approvals, retries, rollback, compensation, and cancellation to accountable queues. | Queue owner, severity, due date, customer/revenue/compliance impact, reason code, comments, and evidence links. |
| Completion | Close campaign planning and offer targeting only when owned lifecycle state, downstream handoffs, reconciliation, notifications, and reporting facts are complete or explicitly excepted. | Completion state, before/after values, reconciliation result, notification status, approver, and closure event. |
| Evidence | Preserve audit and regulatory evidence for consent, do-not-contact, purpose limitation, contact frequency cap, vulnerable-customer suppression, outage/collections suppression, data minimization, retention, accessibility, localization, and tenant isolation with role-aware masking and retention/legal-hold controls. | Audit log, policy version, document/evidence reference, retention class, legal hold flag, and export controls. |

## Detailed Feature Backlog

| Feature ID | Feature | Parent feature area | Priority guidance |
| --- | --- | --- | --- |
| F-campaign-planning-and-offer-targeting-01 | Plan acquisition | Campaign Planning And Offer Targeting | P2: required when plan acquisition blocks segmentation to campaign to journey orchestration to lead, retention, winback, loyalty, and care handoff; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |
| F-campaign-planning-and-offer-targeting-02 | enterprise campaigns | Campaign Planning And Offer Targeting | P2: required when enterprise campaigns blocks segmentation to campaign to journey orchestration to lead, retention, winback, loyalty, and care handoff; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |
| F-campaign-planning-and-offer-targeting-03 | Connect campaigns to offers | Campaign Planning And Offer Targeting | P2: required when connect campaigns to offers blocks segmentation to campaign to journey orchestration to lead, retention, winback, loyalty, and care handoff; phase optimization after the app-owned lifecycle, handoff, and audit controls are stable. |

## Acceptance Criteria

### Record and lifecycle management

Feature detail: Create, search, view, update, retire, reinstate, and track lifecycle state for campaign planning and offer targeting records. Maintain ownership, status reason, timestamps, and relationships to upstream and downstream entities. For campaign planning and offer targeting, this controls segment/campaign/journey/contact-policy context through segmentation to campaign to journey orchestration to lead, retention, winback, loyalty, and care handoff while respecting that Marketing, Campaign, And Customer Journey owns campaign intent, audience snapshots, contact-policy decisions, journey state, treatment assignment, and lead/opportunity handoff state while consuming customer, product, usage, billing, and consent masters.

Acceptance criteria:

1. **AC-campaign-planning-and-offer-targeting-01-01 Happy path:** Given a permitted Marketing manager has valid segment/campaign/journey/contact-policy context, when they complete record and lifecycle management for campaign planning and offer targeting, then the app validates customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-campaign-planning-and-offer-targeting-01-02 Assisted path:** Given campaign planning and offer targeting needs manual review, when a persona resolves missing data, approval, or policy conflict in record and lifecycle management, then the app shows the blocking customer, product, sales, billing, usage, care, notification, analytics, and partner channels dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-campaign-planning-and-offer-targeting-01-03 Automated path:** Given an API consumer or event submits campaign planning and offer targeting data for record and lifecycle management, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-campaign-planning-and-offer-targeting-01-04 Exception path:** Given validation, downstream response, or compliance control fails during record and lifecycle management, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-campaign-planning-and-offer-targeting-01-05 Completion evidence:** Given record and lifecycle management is ready to close for campaign planning and offer targeting, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Validation, policy, and eligibility

Feature detail: Validate campaign planning and offer targeting changes against catalog rules, customer/account context, serviceability, inventory state, compliance policy, role permissions, and data-quality constraints relevant to this app. For campaign planning and offer targeting, this controls segment/campaign/journey/contact-policy context through segmentation to campaign to journey orchestration to lead, retention, winback, loyalty, and care handoff while respecting that Marketing, Campaign, And Customer Journey owns campaign intent, audience snapshots, contact-policy decisions, journey state, treatment assignment, and lead/opportunity handoff state while consuming customer, product, usage, billing, and consent masters.

Acceptance criteria:

1. **AC-campaign-planning-and-offer-targeting-02-01 Happy path:** Given a permitted Marketing manager has valid segment/campaign/journey/contact-policy context, when they complete validation, policy, and eligibility for campaign planning and offer targeting, then the app validates customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-campaign-planning-and-offer-targeting-02-02 Assisted path:** Given campaign planning and offer targeting needs manual review, when a persona resolves missing data, approval, or policy conflict in validation, policy, and eligibility, then the app shows the blocking customer, product, sales, billing, usage, care, notification, analytics, and partner channels dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-campaign-planning-and-offer-targeting-02-03 Automated path:** Given an API consumer or event submits campaign planning and offer targeting data for validation, policy, and eligibility, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-campaign-planning-and-offer-targeting-02-04 Exception path:** Given validation, downstream response, or compliance control fails during validation, policy, and eligibility, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-campaign-planning-and-offer-targeting-02-05 Completion evidence:** Given validation, policy, and eligibility is ready to close for campaign planning and offer targeting, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Work queues and approvals

Feature detail: Provide queues for draft, pending approval, blocked, exception, fallout, rejected, completed, and archived work. Support assignment, SLA/OLA tracking, escalation, comments, and handoff. For campaign planning and offer targeting, this controls segment/campaign/journey/contact-policy context through segmentation to campaign to journey orchestration to lead, retention, winback, loyalty, and care handoff while respecting that Marketing, Campaign, And Customer Journey owns campaign intent, audience snapshots, contact-policy decisions, journey state, treatment assignment, and lead/opportunity handoff state while consuming customer, product, usage, billing, and consent masters.

Acceptance criteria:

1. **AC-campaign-planning-and-offer-targeting-03-01 Happy path:** Given a permitted Marketing manager has valid segment/campaign/journey/contact-policy context, when they complete work queues and approvals for campaign planning and offer targeting, then the app validates customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-campaign-planning-and-offer-targeting-03-02 Assisted path:** Given campaign planning and offer targeting needs manual review, when a persona resolves missing data, approval, or policy conflict in work queues and approvals, then the app shows the blocking customer, product, sales, billing, usage, care, notification, analytics, and partner channels dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-campaign-planning-and-offer-targeting-03-03 Automated path:** Given an API consumer or event submits campaign planning and offer targeting data for work queues and approvals, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-campaign-planning-and-offer-targeting-03-04 Exception path:** Given validation, downstream response, or compliance control fails during work queues and approvals, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-campaign-planning-and-offer-targeting-03-05 Completion evidence:** Given work queues and approvals is ready to close for campaign planning and offer targeting, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Search, timeline, and operational views

Feature detail: Offer filtered search, saved views, dependency views, lifecycle timeline, related orders/tickets/events, and persona-specific dashboards for campaign planning and offer targeting work. For campaign planning and offer targeting, this controls segment/campaign/journey/contact-policy context through segmentation to campaign to journey orchestration to lead, retention, winback, loyalty, and care handoff while respecting that Marketing, Campaign, And Customer Journey owns campaign intent, audience snapshots, contact-policy decisions, journey state, treatment assignment, and lead/opportunity handoff state while consuming customer, product, usage, billing, and consent masters.

Acceptance criteria:

1. **AC-campaign-planning-and-offer-targeting-04-01 Happy path:** Given a permitted Marketing manager has valid segment/campaign/journey/contact-policy context, when they complete search, timeline, and operational views for campaign planning and offer targeting, then the app validates customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-campaign-planning-and-offer-targeting-04-02 Assisted path:** Given campaign planning and offer targeting needs manual review, when a persona resolves missing data, approval, or policy conflict in search, timeline, and operational views, then the app shows the blocking customer, product, sales, billing, usage, care, notification, analytics, and partner channels dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-campaign-planning-and-offer-targeting-04-03 Automated path:** Given an API consumer or event submits campaign planning and offer targeting data for search, timeline, and operational views, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-campaign-planning-and-offer-targeting-04-04 Exception path:** Given validation, downstream response, or compliance control fails during search, timeline, and operational views, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-campaign-planning-and-offer-targeting-04-05 Completion evidence:** Given search, timeline, and operational views is ready to close for campaign planning and offer targeting, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### API and event behavior

Feature detail: Expose command, query, and event contracts for campaign planning and offer targeting so UIs, workflows, partner channels, analytics, and downstream apps do not bypass the owning app. For campaign planning and offer targeting, this controls segment/campaign/journey/contact-policy context through segmentation to campaign to journey orchestration to lead, retention, winback, loyalty, and care handoff while respecting that Marketing, Campaign, And Customer Journey owns campaign intent, audience snapshots, contact-policy decisions, journey state, treatment assignment, and lead/opportunity handoff state while consuming customer, product, usage, billing, and consent masters.

Acceptance criteria:

1. **AC-campaign-planning-and-offer-targeting-05-01 Happy path:** Given a permitted Marketing manager has valid segment/campaign/journey/contact-policy context, when they complete API and event behavior for campaign planning and offer targeting, then the app validates customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-campaign-planning-and-offer-targeting-05-02 Assisted path:** Given campaign planning and offer targeting needs manual review, when a persona resolves missing data, approval, or policy conflict in API and event behavior, then the app shows the blocking customer, product, sales, billing, usage, care, notification, analytics, and partner channels dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-campaign-planning-and-offer-targeting-05-03 Automated path:** Given an API consumer or event submits campaign planning and offer targeting data for API and event behavior, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-campaign-planning-and-offer-targeting-05-04 Exception path:** Given validation, downstream response, or compliance control fails during API and event behavior, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-campaign-planning-and-offer-targeting-05-05 Completion evidence:** Given API and event behavior is ready to close for campaign planning and offer targeting, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

### Audit, evidence, and reporting

Feature detail: Capture actor, reason, before/after state, source channel, approval evidence, policy decisions, and reporting measures needed for operations, compliance, and continuous improvement. For campaign planning and offer targeting, this controls segment/campaign/journey/contact-policy context through segmentation to campaign to journey orchestration to lead, retention, winback, loyalty, and care handoff while respecting that Marketing, Campaign, And Customer Journey owns campaign intent, audience snapshots, contact-policy decisions, journey state, treatment assignment, and lead/opportunity handoff state while consuming customer, product, usage, billing, and consent masters.

Acceptance criteria:

1. **AC-campaign-planning-and-offer-targeting-06-01 Happy path:** Given a permitted Marketing manager has valid segment/campaign/journey/contact-policy context, when they complete audit, evidence, and reporting for campaign planning and offer targeting, then the app validates customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
2. **AC-campaign-planning-and-offer-targeting-06-02 Assisted path:** Given campaign planning and offer targeting needs manual review, when a persona resolves missing data, approval, or policy conflict in audit, evidence, and reporting, then the app shows the blocking customer, product, sales, billing, usage, care, notification, analytics, and partner channels dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
3. **AC-campaign-planning-and-offer-targeting-06-03 Automated path:** Given an API consumer or event submits campaign planning and offer targeting data for audit, evidence, and reporting, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
4. **AC-campaign-planning-and-offer-targeting-06-04 Exception path:** Given validation, downstream response, or compliance control fails during audit, evidence, and reporting, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
5. **AC-campaign-planning-and-offer-targeting-06-05 Completion evidence:** Given audit, evidence, and reporting is ready to close for campaign planning and offer targeting, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.

## Negative Scenarios

| Scenario | Expected behavior |
| --- | --- |
| Unauthorized campaign planning and offer targeting access or mutation | Reject the request, mask segment/campaign/journey/contact-policy context data, and record actor, channel, tenant, policy decision, and correlation ID. |
| Missing mandatory campaign planning and offer targeting context | Keep campaign planning and offer targeting in draft, blocked, or rejected state with field-level errors for customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality and do not publish downstream handoff events. |
| Invalid campaign planning and offer targeting lifecycle transition | Block the transition, show allowed next states, preserve prior state/version, and require permitted role or automated policy to resubmit. |
| Conflicting master data for campaign planning and offer targeting | Route correction to the owning app named by data mastery and prevent local shadow updates to customer, catalog, order, inventory, billing, usage, risk, or partner masters. |
| Downstream customer, product, sales, billing, usage, care, notification, analytics, and partner channels dependency unavailable | Fail fast for synchronous decisions or queue controlled retry with owner, due date, backoff policy, and customer/revenue impact flag. |
| Duplicate, stale, or out-of-order campaign planning and offer targeting request | Use optimistic locking, event version, source timestamp, and idempotency key so retries cannot duplicate work or corrupt current state. |
| Policy, consent, regulatory, or geography breach | Stop the transaction, preserve the policy decision, notify only permitted roles, and enforce consent, do-not-contact, purpose limitation, contact frequency cap, vulnerable-customer suppression, outage/collections suppression, data minimization, retention, accessibility, localization, and tenant isolation. |
| Manual override for campaign planning and offer targeting | Require approval role, reason code, expiry, compensating action, post-action review, and searchable audit evidence. |
| Sensitive evidence requested for campaign planning and offer targeting | Mask or deny restricted KYC, payment, fraud, complaint, usage, tax, or legal evidence while keeping operational task status visible. |
| Reconciliation mismatch after campaign planning and offer targeting completion | Reopen or hold closure until customer, product, sales, billing, usage, care, notification, analytics, and partner channels state agrees or an approved exception with finance/customer/compliance impact is recorded. |

## Edge Cases

| Edge case | Expected handling |
| --- | --- |
| Bulk or project-scale campaign planning and offer targeting processing | Support validation preview, staged commit, partial failure report, throttling, replay, and rollback or repair plan before production release. |
| Long-running campaign planning and offer targeting journey | Expose waiting, blocked, retrying, escalated, compensated, corrected, and completed states with timers, owners, and customer/revenue impact. |
| Historical campaign planning and offer targeting correction | Allow effective-dated correction with reason, old/new values, approver, downstream recalculation trigger, and retention/legal-hold validation. |
| Multi-brand, multi-tenant, or data-residency boundary | Apply tenant, brand, market, geography, language, currency, and data-residency controls consistently in UI, API, event, and reporting paths. |
| High-volume operational period for campaign planning and offer targeting | Protect critical flows with pagination, async export, queue back-pressure, circuit breakers, dashboard filters, and runbook-defined load-shedding. |
| Consent revoked during campaign run | Stop pending communications, update contact-policy decisions, and retain evidence of the last lawful contact state. |
| Customer enters collections or outage impact | Apply suppression or care-safe messaging before the next journey step and record the source decision. |
| Audience source data late or stale | Mark the audience snapshot with freshness, prevent high-risk treatments, and queue refresh or analyst approval. |
| A/B experiment imbalance | Freeze the experiment cell, preserve allocation evidence, and keep lead/opportunity attribution stable. |
| Partner channel contact conflict | Apply the operator contact policy to partner/dealer campaigns and reject duplicate or unauthorized outreach. |

## Suite Gap Review Closure Addendum

Source review: [02 Bss Commercial Gap Review](../../../../suite-gap-reviews/02-bss-commercial-gap-review.md)

This addendum applies the suite gap-review findings tied to this feature file. It supplements the baseline feature specification and should be carried into epic, story, API, event, data, and test refinement.

### Review Backlog Items Addressed

| Severity | Gap-review item | Closure expectation |
| --- | --- | --- |
| High | Experimentation, holdout, and incrementality governance. | Add concrete happy path, negative path, edge-case, API/event/data control, reporting, and test evidence for this feature area. |

### Acceptance Criteria Additions

1. Given a campaign contact is requested, when consent, quiet hours, frequency cap, outage, complaint, hardship, billing dispute, or fraud lock prohibits contact, then the decision is denied with reason and no outbound message is sent.
2. Given a campaign uses an audience export, when source data freshness or sensitive-attribute policy fails, then export is blocked and the audience owner receives correction tasks.
3. Given a retention treatment is approved, when the customer accepts, then cost, margin, churn risk, commitment, order/billing handoff, and outcome measurement are recorded.

### Negative Scenario Additions

1. A service outage event arrives after a promotional SMS batch is queued; suppress unsent messages and record affected audience.
2. Consent is revoked after audience export; downstream channel provider receives suppression/revocation event.
3. A save offer exceeds margin guardrail; require manager approval or deny treatment.

### API, Event, Data, And Reporting Updates

- Add or refine command/query APIs so the owning app remains the system of record and consumers do not bypass app APIs.
- Add lifecycle events for the reviewed gap, including created, validated, blocked, approved, completed, failed, corrected, replayed, and reconciliation-failed variants where applicable.
- Capture idempotency keys, correlation IDs, source freshness, lineage, confidence, policy version, owner, SLA/OLA timers, and audit evidence.
- Add dashboards or operational reports for aging, failure reason, confidence/quality, consumer impact, exception backlog, and closure proof.
- Extend the test approach with happy-path, negative, edge-case, contract, event replay, data reconciliation, security, accessibility, and operational-readiness tests for the listed review items.

## API, Event, And Data Requirements

Related APIs and API areas: [TMF620](../../../../../references/tmforum-open-apis/openapi-specs/TMF620_ProductCatalog), [TMF671](../../../../../references/tmforum-open-apis/openapi-specs/TMF671_Promotion), [TMF679](../../../../../references/tmforum-open-apis/openapi-specs/TMF679_ProductOfferingQualification), [TMF680](../../../../../references/tmforum-open-apis/openapi-specs/TMF680_Recommendation), [TMF681](../../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication)

TMF API fit and extension notes:

- Use TMF620, TMF671, TMF679, TMF680, TMF681 for the TMF resource areas already identified in this feature specification; do not replace those resources with local-only contracts when the TMF API covers the lifecycle or query behavior.
- Extension APIs are allowed only for journey state machine, frequency-cap ledger, suppression decision evidence, experimentation allocation, lead scoring, campaign budget attribution, and real-time event-trigger orchestration where no direct TMF resource exists; each extension must be explicitly labelled non-TMF, documented with OpenAPI, and aligned to TMF-style id, href, lifecycle state, relatedParty, relatedEntity, error, pagination, and event-envelope patterns where practical.
- Command APIs for campaign planning and offer targeting must cover create/initiate, validate, update, approve/reject, hold/release, cancel, rollback or compensate where applicable, retry, correct, and close.
- Query APIs for campaign planning and offer targeting must cover search, detail, timeline, related segment/campaign/journey/contact-policy context references, dependency graph, work queue, metrics, and audit/evidence retrieval with role-aware masking.
- Domain events for campaign planning and offer targeting must include created, validated, blocked, approved, rejected, updated, handoff requested, exception raised, exception resolved, cancelled, compensated, completed, corrected, and reconciliation failed where the lifecycle uses those states.

Data and ownership requirements:

- Marketing, Campaign, And Customer Journey owns campaign intent, audience snapshots, contact-policy decisions, journey state, treatment assignment, and lead/opportunity handoff state while consuming customer, product, usage, billing, and consent masters; other apps consume campaign planning and offer targeting state through APIs, events, governed projections, workflow tasks, or certified data products.
- Store source channel, actor, tenant/brand/market, external references, status reason, timestamps, policy decision, before/after values, related customer/account/product/order/bill/usage/ticket references where applicable, and evidence links.
- Keep read projections, analytics extracts, and DWH/lakehouse outputs separate from operational writes so Campaign Planning And Offer Targeting does not create shadow mastership.
- Provide reconciliation outputs that prove customer, product, sales, billing, usage, care, notification, analytics, and partner channels dependencies have completed, failed, or remain explicitly owned.

Integration and handoff requirements:

- Campaign Planning And Offer Targeting must exchange campaign planning and offer targeting state or evidence with Customer And Party 360 for consent and customer state through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Campaign Planning And Offer Targeting must exchange campaign planning and offer targeting state or evidence with Product And Offer Studio for offers and promotions through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Campaign Planning And Offer Targeting must exchange campaign planning and offer targeting state or evidence with Sales CPQ for lead/opportunity and cart handoff through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Campaign Planning And Offer Targeting must exchange campaign planning and offer targeting state or evidence with Billing and Usage for value/churn signals through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Campaign Planning And Offer Targeting must exchange campaign planning and offer targeting state or evidence with Care for complaints and retention cases through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Campaign Planning And Offer Targeting must exchange campaign planning and offer targeting state or evidence with notification platforms through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Campaign Planning And Offer Targeting must exchange campaign planning and offer targeting state or evidence with data lakehouse through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.
- Campaign Planning And Offer Targeting must exchange campaign planning and offer targeting state or evidence with partner channels through APIs, events, workflow tasks, files, or governed projections as appropriate to that owner.

## Non-Functional Requirements

- Scale and latency: audience refresh completion within the campaign SLA, real-time suppression decision P95 below 150 ms, 99.9% availability for contact-policy decisions, resilient event ingestion, and auditable treatment history retention.
- Availability and resilience: Campaign Planning And Offer Targeting must support 99.9% or higher availability for interactive and API paths that gate lead-to-order demand creation, trouble-to-resolve suppression, usage-to-cash retention treatment, and govern-to-comply consent enforcement, with queue back-pressure, retry, replay, and circuit-breaker controls for downstream integrations.
- Auditability and retention: campaign planning and offer targeting history must preserve actor, channel, reason, old/new value, policy version, approval, event ID, external reference, and retention/legal-hold class for consent, do-not-contact, purpose limitation, contact frequency cap, vulnerable-customer suppression, outage/collections suppression, data minimization, retention, accessibility, localization, and tenant isolation.
- Localization and accessibility: Campaign Planning And Offer Targeting user tasks, customer/partner communications, currency/date formats, invoice or offer disclosures where applicable, and error messages must support market localization, WCAG-aligned accessibility, and role-aware data masking.
- Data protection: API, event, export, and dashboard paths must enforce tenant isolation, data residency, purpose limitation, least privilege, field-level masking, and secure evidence storage for segment/campaign/journey/contact-policy context.

## Compliance, Security, And Privacy

- Campaign Planning And Offer Targeting must enforce consent for campaign planning and offer targeting records, UI actions, API payloads, events, reports, and evidence exports.
- Campaign Planning And Offer Targeting must enforce do-not-contact for campaign planning and offer targeting records, UI actions, API payloads, events, reports, and evidence exports.
- Campaign Planning And Offer Targeting must enforce purpose limitation for campaign planning and offer targeting records, UI actions, API payloads, events, reports, and evidence exports.
- Campaign Planning And Offer Targeting must enforce contact frequency cap for campaign planning and offer targeting records, UI actions, API payloads, events, reports, and evidence exports.
- Campaign Planning And Offer Targeting must enforce vulnerable-customer suppression for campaign planning and offer targeting records, UI actions, API payloads, events, reports, and evidence exports.
- Campaign Planning And Offer Targeting must enforce outage/collections suppression for campaign planning and offer targeting records, UI actions, API payloads, events, reports, and evidence exports.
- Campaign Planning And Offer Targeting must enforce data minimization for campaign planning and offer targeting records, UI actions, API payloads, events, reports, and evidence exports.
- Campaign Planning And Offer Targeting must enforce retention for campaign planning and offer targeting records, UI actions, API payloads, events, reports, and evidence exports.
- Campaign Planning And Offer Targeting must enforce accessibility for campaign planning and offer targeting records, UI actions, API payloads, events, reports, and evidence exports.
- Campaign Planning And Offer Targeting must enforce localization for campaign planning and offer targeting records, UI actions, API payloads, events, reports, and evidence exports.
- Campaign Planning And Offer Targeting must enforce tenant isolation for campaign planning and offer targeting records, UI actions, API payloads, events, reports, and evidence exports.
- Privileged actions on campaign planning and offer targeting require role-based approval, reason code, expiration where relevant, and post-action review by marketing operations, customer journey operations, consent governance, and campaign analytics.
- Sensitive segment/campaign/journey/contact-policy context evidence must be masked in search, timelines, exports, analytics, partner views, and operational dashboards unless the persona has a permitted purpose.

## Observability And Operations

- Metrics: track campaign planning and offer targeting intake volume, validation failure rate, policy rejection rate, automation rate, manual override rate, queue aging, retry count, cancellation/rollback/compensation count, reconciliation mismatch, and completion quality by tenant, market, channel, product, partner, and owning team.
- Queues: provide work queues for draft, pending validation, pending approval, blocked dependency, exception, retrying, customer-impacting, revenue-impacting, compliance-impacting, compensated, corrected, completed, and archived campaign planning and offer targeting records.
- Alerts: alert marketing operations, customer journey operations, consent governance, and campaign analytics when campaign planning and offer targeting queue aging, downstream failure, event publication failure, reconciliation mismatch, abnormal policy override, or SLA/OLA breach risk exceeds threshold.
- Runbooks: document triage, retry, replay, rollback, compensation, manual approval, customer/partner communication, evidence export, and reconciliation steps for Campaign Planning And Offer Targeting.
- Replay and reconciliation: support idempotent replay for events, files, callbacks, and workflow tasks so Campaign Planning And Offer Targeting can recover without duplicate segment/campaign/journey/contact-policy context state or lost audit history.
- Ownership: marketing operations, customer journey operations, consent governance, and campaign analytics owns first-line operational health; architecture, data, security, and compliance teams own policy and conformance review for the campaign planning and offer targeting lifecycle.

## Test Approach

| Test layer | Required coverage |
| --- | --- |
| Unit tests | Field rules, lifecycle transitions, policy decisions, duplicate detection, effective dating, masking, and segment/campaign/journey/contact-policy context state calculations for campaign planning and offer targeting. |
| API contract tests | Commands, queries, errors, idempotency, pagination, filtering, version compatibility, and TMF-aligned payloads for TMF620, TMF671, TMF679, TMF680, TMF681 plus documented extension APIs. |
| Event contract tests | campaign planning and offer targeting event names, payload shape, changed fields, correlation ID, idempotency key, ordering metadata, replay behavior, and subscriber compatibility. |
| Workflow tests | Happy path, assisted path, automated path, partner/channel path, approval, exception, timeout, retry, cancellation, rollback, compensation, correction, and closure for segmentation to campaign to journey orchestration to lead, retention, winback, loyalty, and care handoff. |
| Integration tests | Handoffs with customer, product, sales, billing, usage, care, notification, analytics, and partner channels owners, external provider unavailability, eventual consistency, reconciliation, and no direct database access. |
| Security and privacy tests | Tenant isolation, role permissions, consent/purpose checks, sensitive-data masking, malicious payloads, audit logging, legal hold, retention, and export controls for consent, do-not-contact, purpose limitation, contact frequency cap, vulnerable-customer suppression, outage/collections suppression, data minimization, retention, accessibility, localization, and tenant isolation. |
| Data tests | Source authority, referential integrity, historical correction, projection refresh, DWH/lakehouse extract, reporting metrics, and data-quality stewardship for segment/campaign/journey/contact-policy context. |
| Performance and resilience tests | Search, list, bulk import/export, queue throughput, API throughput, event replay, retry storm, downstream outage, and batch recovery under realistic telecom volumes. |
| Operational acceptance tests | Dashboards, alerts, runbooks, queue ownership, SLA/OLA reporting, reconciliation reports, and evidence export for marketing operations, customer journey operations, consent governance, and campaign analytics. |

## Out Of Scope And Dependencies

- Campaign Planning And Offer Targeting does not master entities assigned to another app in the data mastery document; it stores only its app-owned campaign planning and offer targeting state, transaction snapshots, references, projections, and evidence.
- Direct writes to another app database, reference database, external engine, payment gateway, tax engine, credit bureau, fraud provider, clearinghouse, ERP, network controller, or partner platform remain out of scope.
- Downstream execution by customer, product, sales, billing, usage, care, notification, analytics, and partner channels owners remains with those apps; Campaign Planning And Offer Targeting must track dependency state, retry status, and reconciliation evidence.
- Platform identity, authorization, policy, audit, notification, eventing, API gateway, workflow, reporting, data retention, and data residency capabilities must be available before production rollout.
- Any non-TMF extension API must be documented, reviewed by architecture, and tested alongside TMF Open API contracts before external exposure.

## Feature Detail Review Implementation Alignment (2026-06-14)

Source: [App Feature Detail Review Alignment](README.md#feature-detail-review-alignment-2026-06-14) and [Suite Feature Detail Review](../../feature-detail-review.md).

Apply this app review scope to this feature: audience governance, campaign targeting, consent enforcement, journey orchestration, treatment eligibility, retention, and loyalty controls.

Implementation updates required for this feature:

- Re-check the core workflows and add or adjust happy paths, approval paths, exception queues, rollback or compensation behavior, and handoffs so the review scope is directly represented in build stories.
- Add or refine UI workbench expectations, including operator queues, evidence panels, policy decision traces, preview/simulation views, and status dashboards where this feature owns the behavior.
- Add or refine command APIs, query APIs, events, app-owned data fields, DDL gap notes, and integration handoffs needed to support the review scope without crossing app data ownership boundaries.
- Add acceptance criteria for source authority, tenant and residency controls, lifecycle state, approval evidence, idempotency, correlation IDs, SLA/OLA timers, and downstream acknowledgement where applicable.
- Add negative scenarios for stale data, duplicate events, policy denial, missing evidence, downstream outage, unauthorized access, bulk/replay risk, and manual override misuse.
- Extend tests to include happy path, negative path, edge case, API contract, event replay, data reconciliation, security, accessibility, observability, runbook, and release-gate evidence for the review scope.

## Build-Ready Refinement (2026-06-14)

This refinement converts the feature review material for Campaign Planning And Offer Targeting into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat Marketing, Campaign, And Customer Journey App as the owning application for this feature within Suite BSS Commercial and schema `marketing_journey`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Campaign Planning And Offer Targeting workbench for Marketing manager, Campaign manager, Retention manager, Customer experience owner, Compliance user. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose create, validate, approve, correct, close, and audit campaign planning and offer targeting state and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around campaign-planning-and-offer-targeting using TMF620, TMF671, TMF679, TMF680, TMF681. Command APIs for campaign planning and offer targeting must cover create/initiate, validate, update, approve/reject, hold/release, cancel, rollback or compensate where applicable, retry, correct, and close. Query APIs for campaign planning and offer targeting must cover search, detail, timeline, related segment/campaign/journey/contact-policy context references, dependency graph, work queue, metrics, and audit/evidence... Domain events for campaign planning and offer targeting must include created, validated, blocked, approved, rejected, updated, handoff requested, exception raised, exception resolved, cancelled, compensated, completed... Extension APIs are allowed only for journey state machine, frequency-cap ledger, suppression decision evidence, experimentation allocation, lead scoring, campaign budget attribution, and real-time event-trigger... Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist campaign planning and offer targeting record inside `marketing_journey` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. Marketing, Campaign, And Customer Journey owns campaign intent, audience snapshots, contact-policy decisions, journey state, treatment assignment, and lead/opportunity handoff state while consuming customer, product, usage, billing, and... Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange not yet specified with the upstream and downstream owners named in the app README, modules-and-features, suite data model, TMF review, and DDL traceability files only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Campaign Planning And Offer Targeting. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Campaign Planning And Offer Targeting. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - audience governance, campaign targeting, consent enforcement, journey orchestration, treatment eligibility, retention, and loyalty controls. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat Marketing, Campaign, And Customer Journey App as the lifecycle owner for campaign planning and offer targeting record; referenced data such as not yet specified must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

1. Product owner has approved Campaign Planning And Offer Targeting scope for lead-to-order demand creation, trouble-to-resolve suppression, usage-to-cash retention treatment, and govern-to-comply consent enforcement with personas, decision rights, happy path, assisted path, automated path, partner/channel path, and back-office path covered.
2. Architecture owner has approved ODA boundaries, TMF620, TMF671, TMF679, TMF680, TMF681 usage, extension API notes, event contracts, integration handoffs, and private app database assumptions for campaign planning and offer targeting.
3. QA owner has automated or explicitly documented acceptance, negative, edge, API, event, workflow, integration, security, privacy, data, performance, resilience, and regression tests for campaign planning and offer targeting.
4. Operations owner has dashboards, queues, alerts, runbooks, replay/reconciliation procedures, SLA/OLA measures, and ownership model ready for marketing operations, customer journey operations, consent governance, and campaign analytics.
5. Data owner has confirmed source authority, app-owned fields, related entity references, projection/data-product behavior, lineage, retention, legal hold, and reporting measures for segment/campaign/journey/contact-policy context.
6. Compliance and security owners have approved consent, do-not-contact, purpose limitation, contact frequency cap, vulnerable-customer suppression, outage/collections suppression, data minimization, retention, accessibility, localization, and tenant isolation controls, evidence retention, masking, tenant/data-residency enforcement, and privileged-action review.


## Build-Ready Refinement (2026-06-15)

Header added at the top of this file. The 8 build-ready sections below synthesise content from the existing 19-section narrative and are the contract `tmf-dev-task-planner` reads. Source citations are inline.

## Persona & decision

- Not applicable — feature has no separate persona (single shared workflow).

## Lifecycle ownership

- This app owns the lifecycle state of the planning record listed in the source `## Telecom Objects And Decision Rights`. The state machine is recorded in the suite's `## Core Workflows` (Trigger, Validation, Orchestration, Exception, Completion). The app references — never masters — customer, product, order, billing, usage, sales, serviceability, inventory, resource, build, and ERP data.
- Source: [features/<this>.md §Telecom Objects And Decision Rights | anchor: lifecycle-owner] | [features/<this>.md §Core Workflows | anchor: lifecycle-states]

## TMF fit

- TMF API baseline for this app: (none captured in tmf-api-ddl-reviews).
- Conforms to TMF-style id/href/relatedParty/event envelope; extension APIs declared explicitly when TMF does not cover the planning lifecycle.

## Data fit

- Owns schema `marketing_campaign_customer_journey`; the V001 migration lists the owned tables: (none captured).
- Source: [database/postgres/suites/ts_bss_commercial/V001__create_app_schemas_and_starter_tables.sql §schema | anchor: schema-list]

## Path coverage

- Happy path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Assisted path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Automated path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Exception path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Bulk path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Historical path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Multi-tenant path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Regulatory path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Source: [features/<this>.md §Edge Cases | anchor: paths] | [features/<this>.md §Missing Use Cases And Scenarios | anchor: paths]

## UI implications

- Pages / workbenches (per the app's `Required app screens / workbenches` block in `dev-tasks/development-task-tracker.md`):
  - (No workbench list captured in the app tracker; reuse the app's primary workbench route under `/strategy-investment-capacity/<app>/`.)
- States (inline): empty, loading, error, no-permission, stale, masked, legal-hold.
- Accessibility, keyboard, density, and light/dark theme follow the suite `telcosuite-ui-design-system` plus `ts-shared-ui-design-system`.
- Source: [development-task-tracker.md §Required app screens/workbenches | anchor: screens] | [telcosuite-ui-design-system.md | anchor: ux-baseline]

## Acceptance & tests

- AC1 (AC-campaign-planning-and-offer-targeting-01-01): Given a permitted Marketing manager has valid segment/campaign/journey/contact-policy context, when they complete record and lifecycle management for campaign planning and offer targeting, then the app validates customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC2 (AC-campaign-planning-and-offer-targeting-01-02): Given campaign planning and offer targeting needs manual review, when a persona resolves missing data, approval, or policy conflict in record and lifecycle management, then the app shows the blocking customer, product, sales, billing, usage, care, notification, analytics, and partner channels dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC3 (AC-campaign-planning-and-offer-targeting-01-03): Given an API consumer or event submits campaign planning and offer targeting data for record and lifecycle management, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC4 (AC-campaign-planning-and-offer-targeting-01-04): Given validation, downstream response, or compliance control fails during record and lifecycle management, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC5 (AC-campaign-planning-and-offer-targeting-01-05): Given record and lifecycle management is ready to close for campaign planning and offer targeting, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- AC6 (AC-campaign-planning-and-offer-targeting-02-01): Given a permitted Marketing manager has valid segment/campaign/journey/contact-policy context, when they complete validation, policy, and eligibility for campaign planning and offer targeting, then the app validates customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC7 (AC-campaign-planning-and-offer-targeting-02-02): Given campaign planning and offer targeting needs manual review, when a persona resolves missing data, approval, or policy conflict in validation, policy, and eligibility, then the app shows the blocking customer, product, sales, billing, usage, care, notification, analytics, and partner channels dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC8 (AC-campaign-planning-and-offer-targeting-02-03): Given an API consumer or event submits campaign planning and offer targeting data for validation, policy, and eligibility, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC9 (AC-campaign-planning-and-offer-targeting-02-04): Given validation, downstream response, or compliance control fails during validation, policy, and eligibility, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC10 (AC-campaign-planning-and-offer-targeting-02-05): Given validation, policy, and eligibility is ready to close for campaign planning and offer targeting, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- AC11 (AC-campaign-planning-and-offer-targeting-03-01): Given a permitted Marketing manager has valid segment/campaign/journey/contact-policy context, when they complete work queues and approvals for campaign planning and offer targeting, then the app validates customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC12 (AC-campaign-planning-and-offer-targeting-03-02): Given campaign planning and offer targeting needs manual review, when a persona resolves missing data, approval, or policy conflict in work queues and approvals, then the app shows the blocking customer, product, sales, billing, usage, care, notification, analytics, and partner channels dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC13 (AC-campaign-planning-and-offer-targeting-03-03): Given an API consumer or event submits campaign planning and offer targeting data for work queues and approvals, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC14 (AC-campaign-planning-and-offer-targeting-03-04): Given validation, downstream response, or compliance control fails during work queues and approvals, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC15 (AC-campaign-planning-and-offer-targeting-03-05): Given work queues and approvals is ready to close for campaign planning and offer targeting, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- AC16 (AC-campaign-planning-and-offer-targeting-04-01): Given a permitted Marketing manager has valid segment/campaign/journey/contact-policy context, when they complete search, timeline, and operational views for campaign planning and offer targeting, then the app validates customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC17 (AC-campaign-planning-and-offer-targeting-04-02): Given campaign planning and offer targeting needs manual review, when a persona resolves missing data, approval, or policy conflict in search, timeline, and operational views, then the app shows the blocking customer, product, sales, billing, usage, care, notification, analytics, and partner channels dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC18 (AC-campaign-planning-and-offer-targeting-04-03): Given an API consumer or event submits campaign planning and offer targeting data for search, timeline, and operational views, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC19 (AC-campaign-planning-and-offer-targeting-04-04): Given validation, downstream response, or compliance control fails during search, timeline, and operational views, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC20 (AC-campaign-planning-and-offer-targeting-04-05): Given search, timeline, and operational views is ready to close for campaign planning and offer targeting, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- AC21 (AC-campaign-planning-and-offer-targeting-05-01): Given a permitted Marketing manager has valid segment/campaign/journey/contact-policy context, when they complete API and event behavior for campaign planning and offer targeting, then the app validates customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC22 (AC-campaign-planning-and-offer-targeting-05-02): Given campaign planning and offer targeting needs manual review, when a persona resolves missing data, approval, or policy conflict in API and event behavior, then the app shows the blocking customer, product, sales, billing, usage, care, notification, analytics, and partner channels dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC23 (AC-campaign-planning-and-offer-targeting-05-03): Given an API consumer or event submits campaign planning and offer targeting data for API and event behavior, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC24 (AC-campaign-planning-and-offer-targeting-05-04): Given validation, downstream response, or compliance control fails during API and event behavior, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC25 (AC-campaign-planning-and-offer-targeting-05-05): Given API and event behavior is ready to close for campaign planning and offer targeting, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- AC26 (AC-campaign-planning-and-offer-targeting-06-01): Given a permitted Marketing manager has valid segment/campaign/journey/contact-policy context, when they complete audit, evidence, and reporting for campaign planning and offer targeting, then the app validates customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality and stores the accepted lifecycle state with owner, timestamp, source channel, and correlation ID.
- AC27 (AC-campaign-planning-and-offer-targeting-06-02): Given campaign planning and offer targeting needs manual review, when a persona resolves missing data, approval, or policy conflict in audit, evidence, and reporting, then the app shows the blocking customer, product, sales, billing, usage, care, notification, analytics, and partner channels dependency, captures comments/evidence, and resumes the same lifecycle instance without duplicate work.
- AC28 (AC-campaign-planning-and-offer-targeting-06-03): Given an API consumer or event submits campaign planning and offer targeting data for audit, evidence, and reporting, when the payload is valid and idempotent, then the app returns a contract-compliant state, emits the required event, and keeps read projections separate from app-owned writes.
- AC29 (AC-campaign-planning-and-offer-targeting-06-04): Given validation, downstream response, or compliance control fails during audit, evidence, and reporting, when the exception is raised, then the app assigns an accountable queue with severity, due date, retry/rollback/compensation option, customer or revenue impact, and evidence requirements.
- AC30 (AC-campaign-planning-and-offer-targeting-06-05): Given audit, evidence, and reporting is ready to close for campaign planning and offer targeting, when downstream handoffs and reconciliation are complete, then the app records before/after values, approval or policy decision, related entity references, metrics, and evidence links for audit and reporting.
- Proved by: unit, contract, integration, E2E, accessibility, security, performance, event-replay, and migration tests, with the suite gap-review closure addendum scenarios as mandatory cases when present.
- Source: [features/<this>.md §Acceptance Criteria | anchor: ac-list]

## Dependencies & release gate

- Depends on: dev-tasks tracker `Required app screens/workbenches` block; the suite's P01 foundation tasks; cross-app TMF and event contracts listed under `## API, Event, And Data Requirements`.
- Out of scope:
  - Cross-app reconciliation
  - Detailed engineering design
  - Detailed build execution
- Release gate: MVP requires header table + 8 build-ready sections + ≥ 3 ACs; Beta requires at least one source-cited path-coverage bullet per path keyword; GA requires that the negative scenarios and edge cases above are covered by automated tests in `validate_dev_tasks.py`.
- Source: [development-task-tracker.md | anchor: release-gate]
