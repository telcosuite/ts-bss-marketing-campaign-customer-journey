# Marketing, Campaign, And Customer Journey App Feature Specifications

Reviewed: 2026-06-07

This folder contains the build-ready feature specifications for the Marketing, Campaign, And Customer Journey app in Suite 02 BSS Commercial. Each specification defines concrete segment/campaign/journey/contact-policy context lifecycle behavior, personas and decision rights, use cases, workflow controls, Given/When/Then acceptance criteria, TMF API fit, extension notes, integrations, NFRs, compliance controls, observability, and definition of done.

Parent app: [Marketing, Campaign, And Customer Journey App](../README.md)

## Suite 02 Domain Lenses

- Primary journey coverage: segmentation to campaign to journey orchestration to lead, retention, winback, loyalty, and care handoff.
- BSS lens: lead-to-order demand creation, trouble-to-resolve suppression, usage-to-cash retention treatment, and govern-to-comply consent enforcement.
- Data boundary: Marketing, Campaign, And Customer Journey owns campaign intent, audience snapshots, contact-policy decisions, journey state, treatment assignment, and lead/opportunity handoff state while consuming customer, product, usage, billing, and consent masters.
- Integration handoffs: Customer And Party 360 for consent and customer state, Product And Offer Studio for offers and promotions, Sales CPQ for lead/opportunity and cart handoff, Billing and Usage for value/churn signals, Care for complaints and retention cases, notification platforms, data lakehouse, and partner channels.
- Compliance focus: consent, do-not-contact, purpose limitation, contact frequency cap, vulnerable-customer suppression, outage/collections suppression, data minimization, retention, accessibility, localization, and tenant isolation.

## Feature Specification Index

| Feature specification | Commercial outcome | API basis | Evidence and control focus |
| --- | --- | --- | --- |
| [Campaign Planning And Offer Targeting](campaign-planning-and-offer-targeting.md) | Plan acquisition, upsell, cross-sell, retention, win-back, migration, device, loyalty, and enterprise campaigns. Connect campaigns to offers, promotions, eligibility, channels, dates, approvals, A/B tests, holdouts, and metrics. | TMF620, TMF671, TMF679, TMF680, TMF681 | Campaign Planning And Offer Targeting must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order demand creation, trouble-to-resolve suppression, usage-to-cash retention treatment, and govern-to-comply consent enforcement. |
| [Contact Policy And Consent Enforcement](contact-policy-and-consent-enforcement.md) | Enforce consent, communication preferences, quiet hours, frequency caps, suppression lists, regulatory rules, customer-protection policies, and auditable contact decisions. | TMF644, TMF681, TMF629, TMF683 | Contact Policy And Consent Enforcement must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order demand creation, trouble-to-resolve suppression, usage-to-cash retention treatment, and govern-to-comply consent enforcement. |
| [Journey Orchestration](journey-orchestration.md) | Design onboarding, buying, renewal, upgrade, relocation, complaint, care, payment recovery, and retention journeys. Track state, next-best action, abandonment, conversion, fallout, and customer experience signals. | TMF680, TMF683, TMF681, TMF663, TMF622, TMF621 | Journey Orchestration must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order demand creation, trouble-to-resolve suppression, usage-to-cash retention treatment, and govern-to-comply consent enforcement. |
| [Retention And Loyalty Treatment](retention-and-loyalty-treatment.md) | Define churn-risk treatments, save offers, renewal treatments, loyalty benefits, service recovery gestures, eligibility, approval, acceptance, cost, and outcome. | TMF658, TMF680, TMF671, TMF678, TMF621 | Retention And Loyalty Treatment must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order demand creation, trouble-to-resolve suppression, usage-to-cash retention treatment, and govern-to-comply consent enforcement. |
| [Segment And Audience](segment-and-audience.md) | Define customer, prospect, household, enterprise, partner, and account segments. Use product holding, usage, serviceability, billing, assurance, churn, loyalty, and channel signals. Govern refresh, consent eligibility, suppression, and exports. | TMF629, TMF632, TMF637, TMF677, TMF644 | Segment And Audience must preserve lifecycle state, decision owner, correlation ID, exception queue, and reconciliation evidence for lead-to-order demand creation, trouble-to-resolve suppression, usage-to-cash retention treatment, and govern-to-comply consent enforcement. |

## Implementation Guardrails

- Keep app-owned writes inside the app boundary; other apps use APIs, events, governed projections, workflow tasks, or certified data products.
- Preserve the TMF API references already identified in each feature file and label any non-TMF extension API explicitly.
- Validate customer consent, contact frequency cap, channel preference, suppression list, vulnerable-customer rule, product eligibility, credit/collections status, complaint/outage exclusion, and audience data quality before accepting work that affects segment/campaign/journey/contact-policy context state.
- Record source channel, actor, tenant/market, related entity references, policy decision, before/after values, correlation ID, and evidence links for every material segment/campaign/journey/contact-policy context change.
- Route unresolved customer, product, sales, billing, usage, care, notification, analytics, and partner channels dependencies to visible queues with owner, severity, due date, retry/rollback/compensation path, and customer/revenue/compliance impact.
- Enforce consent, do-not-contact, purpose limitation, contact frequency cap, vulnerable-customer suppression, outage/collections suppression, data minimization, retention, accessibility, localization, and tenant isolation in UI, API, event, dashboard, export, and evidence-retrieval paths.

## Definition Of Feature Completion

A feature specification in this folder is implementation-ready only when product, architecture, QA, operations, data, security, and compliance owners can trace the feature from persona decision rights through API/event contracts, negative scenarios, NFRs, observability, evidence retention, and cross-app handoff closure.

## Feature Detail Review Alignment (2026-06-14)

Source: [Suite Feature Detail Review](../../feature-detail-review.md) and [Critical Feature Review Enhancements](../modules-and-features.md#critical-feature-review-enhancements-2026-06-14).

The 2026-06-14 review upgrades this app feature set with required scope: audience governance, campaign targeting, consent enforcement, journey orchestration, treatment eligibility, retention, and loyalty controls.

Apply this scope when refining the feature specifications in this folder:

- Add or update epics, stories, UI workbenches, APIs, events, app-owned data fields, DDL gaps, test cases, observability, runbooks, and definition-of-done evidence for the review scope.
- Preserve the app data ownership boundary. Cross-app access must use APIs, events, workflow tasks, governed projections, or certified data products rather than direct database sharing.
- If this scope needs technology beyond Angular, Spring Boot, PostgreSQL, and PrimeNG, offer open-source options with pros, cons, and a recommendation before implementation.
