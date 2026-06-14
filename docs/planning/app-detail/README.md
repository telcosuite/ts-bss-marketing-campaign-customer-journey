# Marketing, Campaign, And Customer Journey App Detail Pack

Reviewed: 2026-06-06

This folder expands the concise app overview into build-ready module, feature, persona, and user journey planning. The concise source overview remains at [marketing-campaign-customer-journey.md](../marketing-campaign-customer-journey.md).

Suite: BSS Commercial

## Build Intent

Plan and orchestrate telecom-specific campaigns, customer journeys, retention treatments, audience segments, and contact-policy decisions.

## Detail Documents

- [Modules And Features](modules-and-features.md)
- [Feature Specifications](features/README.md)
- [Personas And User Journeys](personas-and-user-journeys.md)

## Primary Personas

- Marketing manager: plans campaigns and audience strategies.
- Campaign manager: configures launch windows, offers, channels, budgets, and performance tracking.
- Retention manager: manages save offers, churn actions, and loyalty treatments.
- Customer experience owner: designs assisted and digital journeys.
- Compliance user: verifies consent, suppression, frequency caps, and contact rules.

## Core Operating Flow

1. Build segments and audiences from customer, product, usage, billing, assurance, serviceability, loyalty, and channel behavior.
2. Plan campaign objectives, eligible offers, promotions, channels, launch windows, budgets, and success metrics.
3. Orchestrate journeys across communication, recommendation, cart, order, ticket, appointment, billing, and care actions.
4. Enforce consent, contact policy, suppression, regulatory rules, and vulnerable-customer protections.
5. Measure conversion, churn reduction, save rate, channel effectiveness, and customer experience outcomes.

## Module Map

| Module | Feature focus | Related APIs |
| --- | --- | --- |
| Segment And Audience | Define customer, prospect, household, enterprise, partner, and account segments | [TMF629](../../../../references/tmforum-open-apis/openapi-specs/TMF629_CustomerManagement), [TMF632](../../../../references/tmforum-open-apis/openapi-specs/TMF632_PartyManagement), [TMF637](../../../../references/tmforum-open-apis/openapi-specs/TMF637_ProductInventory), [TMF677](../../../../references/tmforum-open-apis/openapi-specs/TMF677_UsageConsumption), [TMF644](../../../../references/tmforum-open-apis/openapi-specs/TMF644_Privacy) |
| Campaign Planning And Offer Targeting | Plan acquisition, upsell, cross-sell, retention, win-back, migration, device, loyalty, and enterprise campaigns | [TMF620](../../../../references/tmforum-open-apis/openapi-specs/TMF620_ProductCatalog), [TMF671](../../../../references/tmforum-open-apis/openapi-specs/TMF671_Promotion), [TMF679](../../../../references/tmforum-open-apis/openapi-specs/TMF679_ProductOfferingQualification), [TMF680](../../../../references/tmforum-open-apis/openapi-specs/TMF680_Recommendation), [TMF681](../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication) |
| Journey Orchestration | Design onboarding, buying, renewal, upgrade, relocation, complaint, care, payment recovery, and retention journeys | [TMF680](../../../../references/tmforum-open-apis/openapi-specs/TMF680_Recommendation), [TMF683](../../../../references/tmforum-open-apis/openapi-specs/TMF683_PartyInteraction), [TMF681](../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication), [TMF663](../../../../references/tmforum-open-apis/openapi-specs/TMF663_ShoppingCart), [TMF622](../../../../references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder), [TMF621](../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket) |
| Retention And Loyalty Treatment | Define churn-risk treatments, save offers, renewal treatments, loyalty benefits, service recovery gestures, eligibility, approval, acceptance, cost, and outcome. | [TMF658](../../../../references/tmforum-open-apis/openapi-specs/TMF658_LoyaltyManagement), [TMF680](../../../../references/tmforum-open-apis/openapi-specs/TMF680_Recommendation), [TMF671](../../../../references/tmforum-open-apis/openapi-specs/TMF671_Promotion), [TMF678](../../../../references/tmforum-open-apis/openapi-specs/TMF678_CustomerBill), [TMF621](../../../../references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket) |
| Contact Policy And Consent Enforcement | Enforce consent, communication preferences, quiet hours, frequency caps, suppression lists, regulatory rules, customer-protection policies, and auditable contact decisions. | [TMF644](../../../../references/tmforum-open-apis/openapi-specs/TMF644_Privacy), [TMF681](../../../../references/tmforum-open-apis/openapi-specs/TMF681_Communication), [TMF629](../../../../references/tmforum-open-apis/openapi-specs/TMF629_CustomerManagement), [TMF683](../../../../references/tmforum-open-apis/openapi-specs/TMF683_PartyInteraction) |

## Data Ownership

Owns segments, audience snapshots, campaign definitions, journey definitions, treatment rules, contact-policy decisions, and journey state. Consent remains mastered by Customer And Party 360.

## First Release Scope

Deliver audience segmentation, campaign-offer linkage, contact-policy check, and journey state tracking. Integrate with external martech only where needed, while keeping telecom eligibility and contact policy in our suite.

## Build Notes

- Treat this app as an API-first product surface. UI screens, automations, partner access, and internal integrations should use the same app-owned APIs.
- Keep the app database private to this app or its module owners. Other apps should consume APIs, events, governed read models, or data products.
- Create backlog items at feature level, but preserve module ownership so roadmap, permissions, observability, and data stewardship remain clear.

## Implementation Guidance

- [Implementation File Usage](implementation-file-usage.md)
