# Marketing, Campaign, And Customer Journey TMF API To DDL Review

Reviewed: 2026-06-14

Status: Complete for baseline app implementation. Endpoint-specific contract tests and final story-level field promotion still happen during build.

## Scope

This review covers `marketing_journey` in suite database `ts_bss_commercial`. It uses the local TMF Open API reference set, the suite data model, the API-to-DDL traceability matrix, and the V001 starter DDL.

The review confirms that the app can move into implementation with a V002 typed DDL baseline while preserving full TMF payload compatibility through validated `tmf_payload`, typed common TMF columns, and normalized support tables.

## TMF API Baseline Selection

| TMF API | Local baseline spec | Resources/path roots reviewed | V001 table groups |
| --- | --- | --- | --- |
| TMF629 | `references/tmforum-open-apis/openapi-specs/TMF629_CustomerManagement/TMF629-Customer_Management-v5.0.1.oas.yaml` | `customer` | customer; segment and customer-impact snapshots |
| TMF632 | `references/tmforum-open-apis/openapi-specs/TMF632_PartyManagement/TMF632-Party_Management-v5.0.0.oas.yaml` | `individual`, `organization` | party; partner_profile_extension references |
| TMF637 | `references/tmforum-open-apis/openapi-specs/TMF637_ProductInventory/TMF637-ProductInventory-v5.0.0.oas.yaml` | `product` | installed_product_inventory; migration_decommissioning_state |
| TMF677 | `references/tmforum-open-apis/openapi-specs/TMF677_UsageConsumption/TMF677-Usage_Consumption-v5.1.0.oas.yaml` | `queryUsageConsumption`, `usageConsumptionReport` | consumption_summary; demand_signal_snapshot references |
| TMF644 | `references/tmforum-open-apis/openapi-specs/TMF644_Privacy/TMF644-Privacy-v5.0.0.oas.yaml` | `partyPrivacyAgreement`, `partyPrivacyProfile`, `partyPrivacyProfileSpecification` | consent; privacy_preference; retention_policy references in platform |
| TMF620 | `references/tmforum-open-apis/openapi-specs/TMF620_ProductCatalog/TMF620-Product_Catalog_Management-v5.0.0.oas.yaml` | `category`, `exportJob`, `importJob`, `productCatalog`, `productOffering`, `productOfferingPrice`, `productSpecification` | product_specification; product_offering; product_bundle; marketplace_listing; partner_catalog_submission |
| TMF671 | `references/tmforum-open-apis/openapi-specs/TMF671_Promotion/TMF671_Promotion_Management_API_v4.1.0_swagger.json` | `promotion` | promotion; campaign references |
| TMF679 | `references/tmforum-open-apis/openapi-specs/TMF679_ProductOfferingQualification/TMF679-Product_Offering_Qualification-v5.0.0.oas.yaml` | `checkProductOfferingQualification`, `queryProductOfferingQualification` | offering_qualification; serviceability_decision references |
| TMF680 | `references/tmforum-open-apis/openapi-specs/TMF680_Recommendation/TMF680_Recommendation_Management_API_v4.0.0_swagger.json` | `queryProductRecommendation` | journey_definition; journey_state; treatment_decision; recommendation_usage; ai_model_governance references |
| TMF681 | `references/tmforum-open-apis/openapi-specs/TMF681_Communication/TMF681_Communication_Management_API_v4.0.0_swagger.json` | `communicationMessage` | communication_record; notification_template; notification_delivery_attempt references |
| TMF683 | `references/tmforum-open-apis/openapi-specs/TMF683_PartyInteraction/TMF683-Party_Interaction-v5.0.0.oas.yaml` | `partyInteraction` | interaction |
| TMF663 | `references/tmforum-open-apis/openapi-specs/TMF663_ShoppingCart/TMF663-Shopping_Cart-v5.0.0.oas.yaml` | `shoppingCart` | shopping_cart; cart_item_snapshot; customer_draft_action references |
| TMF622 | `references/tmforum-open-apis/openapi-specs/TMF622_ProductOrder/TMF622-ProductOrdering-v5.0.0.oas.yaml` | `cancelProductOrder`, `productOrder` | product_order; product_order_item; order_decomposition_plan; customer_draft_action references |
| TMF621 | `references/tmforum-open-apis/openapi-specs/TMF621_TroubleTicket/TMF621-Trouble_Ticket-v5.0.1.oas.yaml` | `troubleTicket`, `troubleTicketSpecification` | trouble_ticket; service_problem; operational_incident; care_case references in BSS |
| TMF658 | `references/tmforum-open-apis/openapi-specs/TMF658_LoyaltyManagement/Loyalty_Management.admin.swagger.json` | `loyaltyAccount`, `loyaltyAction`, `loyaltyCondition`, `loyaltyEvent`, `loyaltyEventType`, `loyaltyProgramMember`, `loyaltyProgramProductSpec` | loyalty_membership |
| TMF678 | `references/tmforum-open-apis/openapi-specs/TMF678_CustomerBill/TMF678-CustomerBill-v5.0.0.oas.yaml` | `appliedCustomerBillingRate`, `billCycle`, `customerBill`, `customerBillOnDemand` | customer_bill; bill_item; billing_adjustment; revenue_margin_scenario references |

## Current DDL Coverage

Current starter DDL is in `database/postgres/suites/ts_bss_commercial/V001__create_app_schemas_and_starter_tables.sql` under schema `marketing_journey`.

| Current table | TMF purpose | V002 decision |
| --- | --- | --- |
| `marketing_journey.segment` | Starter table for Marketing, Campaign, And Customer Journey; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V007__refine_marketing_journey_tmf_core.sql` |
| `marketing_journey.audience_snapshot` | Starter table for Marketing, Campaign, And Customer Journey; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V007__refine_marketing_journey_tmf_core.sql` |
| `marketing_journey.campaign` | Starter table for Marketing, Campaign, And Customer Journey; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V007__refine_marketing_journey_tmf_core.sql` |
| `marketing_journey.journey_definition` | Starter table for Marketing, Campaign, And Customer Journey; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V007__refine_marketing_journey_tmf_core.sql` |
| `marketing_journey.journey_state` | Starter table for Marketing, Campaign, And Customer Journey; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V007__refine_marketing_journey_tmf_core.sql` |
| `marketing_journey.treatment_decision` | Starter table for Marketing, Campaign, And Customer Journey; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V007__refine_marketing_journey_tmf_core.sql` |
| `marketing_journey.contact_policy_decision` | Governance/control table for app data handling. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V007__refine_marketing_journey_tmf_core.sql` |
| `marketing_journey.campaign_performance_snapshot` | Starter table for Marketing, Campaign, And Customer Journey; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V007__refine_marketing_journey_tmf_core.sql` |
| `marketing_journey.event_outbox` | App outbox for domain and TMF notification events. | Keep and refine through `database/postgres/suites/ts_bss_commercial/V007__refine_marketing_journey_tmf_core.sql` |

## Resource To Table Decisions

| TMF API/resource | Master or anchor table | Path coverage | Promoted field candidates | Field handling strategy |
| --- | --- | --- | --- | --- |
| TMF629 `customer` | `marketing_journey.segment` | `/customer`, `/customer/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF632 `individual` | `marketing_journey.segment` | `/individual`, `/individual/{id}` | `title`, `aristocraticTitle`, `generation`, `givenName`, `preferredGivenName`, `familyNamePrefix`, `familyName`, `legalName` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF632 `organization` | `marketing_journey.segment` | `/organization`, `/organization/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF637 `product` | `marketing_journey.segment` | `/product`, `/product/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF677 `queryUsageConsumption` | `marketing_journey.segment` | `/queryUsageConsumption`, `/queryUsageConsumption/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF677 `usageConsumptionReport` | `marketing_journey.segment` | `/usageConsumptionReport`, `/usageConsumptionReport/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF644 `partyPrivacyAgreement` | `marketing_journey.segment` | `/partyPrivacyAgreement`, `/partyPrivacyAgreement/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF644 `partyPrivacyProfile` | `marketing_journey.segment` | `/partyPrivacyProfile`, `/partyPrivacyProfile/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF644 `partyPrivacyProfileSpecification` | `marketing_journey.segment` | `/partyPrivacyProfileSpecification`, `/partyPrivacyProfileSpecification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF620 `category` | `marketing_journey.segment` | `/category`, `/category/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF620 `exportJob` | `marketing_journey.segment` | `/exportJob`, `/exportJob/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF620 `importJob` | `marketing_journey.segment` | `/importJob`, `/importJob/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF620 `productCatalog` | `marketing_journey.segment` | `/productCatalog`, `/productCatalog/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF620 `productOffering` | `marketing_journey.segment` | `/productOffering`, `/productOffering/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF620 `productOfferingPrice` | `marketing_journey.segment` | `/productOfferingPrice`, `/productOfferingPrice/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF620 `productSpecification` | `marketing_journey.segment` | `/productSpecification`, `/productSpecification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF671 `promotion` | `marketing_journey.campaign` | `/promotion`, `/promotion/{id}` | `id`, `href`, `description`, `lastUpdate`, `lifecycleStatus`, `name`, `promotionType`, `attachment` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF679 `checkProductOfferingQualification` | `marketing_journey.segment` | `/checkProductOfferingQualification`, `/checkProductOfferingQualification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF679 `queryProductOfferingQualification` | `marketing_journey.segment` | `/queryProductOfferingQualification`, `/queryProductOfferingQualification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF680 `queryProductRecommendation` | `marketing_journey.journey_definition` | `/queryProductRecommendation`, `/queryProductRecommendation/{id}` | `id`, `href`, `description`, `instantSyncRecommendation`, `name`, `recommendationType`, `category`, `channel` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF681 `communicationMessage` | `marketing_journey.segment` | `/communicationMessage`, `/communicationMessage/{id}` | `id`, `href`, `content`, `description`, `logFlag`, `messageType`, `priority`, `scheduledSendTime` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF683 `partyInteraction` | `marketing_journey.segment` | `/partyInteraction`, `/partyInteraction/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF663 `shoppingCart` | `marketing_journey.segment` | `/shoppingCart`, `/shoppingCart/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF622 `cancelProductOrder` | `marketing_journey.segment` | `/cancelProductOrder`, `/cancelProductOrder/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF622 `productOrder` | `marketing_journey.segment` | `/productOrder`, `/productOrder/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF621 `troubleTicket` | `marketing_journey.segment` | `/troubleTicket`, `/troubleTicket/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF621 `troubleTicketSpecification` | `marketing_journey.segment` | `/troubleTicketSpecification`, `/troubleTicketSpecification/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF658 `loyaltyAccount` | `marketing_journey.segment` | `/loyaltyAccount/{accountId}/loyaltyBalance`, `/loyaltyAccount/{accountId}/loyaltyBalance/{balanceId}`, `/loyaltyAccount/{accountId}/loyaltyBalance/{balanceId}/loyaltyBurn` | `id`, `href`, `loyaltyProgramProduct` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF658 `loyaltyAction` | `marketing_journey.segment` | `/loyaltyAction`, `/loyaltyAction/{actionId}` | `id`, `type`, `actionAttributes`, `body`, `headers`, `commonName`, `description`, `action` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF658 `loyaltyCondition` | `marketing_journey.segment` | `/loyaltyCondition`, `/loyaltyCondition/{conditionId}` | `id`, `attribute`, `operator`, `value` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF658 `loyaltyEvent` | `marketing_journey.event_outbox` | `/loyaltyEvent` | `eventId`, `eventTime`, `eventType`, `memberId`, `event` | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF658 `loyaltyEventType` | `marketing_journey.event_outbox` | `/loyaltyEventType`, `/loyaltyEventType/{eventTypeId}` | `id`, `eventType` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF658 `loyaltyProgramMember` | `marketing_journey.segment` | `/loyaltyProgramMember`, `/loyaltyProgramMember/{memberId}`, `/loyaltyProgramMember/{memberId}/loyaltyAccount` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF658 `loyaltyProgramProductSpec` | `marketing_journey.segment` | `/loyaltyProgramProductSpec`, `/loyaltyProgramProductSpec/{productSpecId}`, `/loyaltyProgramProductSpec/{productSpecId}/loyaltyRule` | `id`, `name`, `productNumber`, `description`, `needsLoyaltyAccount`, `lifeCycleStatus`, `brand`, `validFor` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF678 `appliedCustomerBillingRate` | `marketing_journey.segment` | `/appliedCustomerBillingRate`, `/appliedCustomerBillingRate/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF678 `billCycle` | `marketing_journey.segment` | `/billCycle`, `/billCycle/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF678 `customerBill` | `marketing_journey.segment` | `/customerBill`, `/customerBill/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |
| TMF678 `customerBillOnDemand` | `marketing_journey.segment` | `/customerBillOnDemand`, `/customerBillOnDemand/{id}` | Common TMF metadata plus payload validation | Promote common TMF metadata; store resource-specific fields in tmf_payload until query patterns justify additional typed columns. |

## V002 DDL Refinement

Migration: `database/postgres/suites/ts_bss_commercial/V007__refine_marketing_journey_tmf_core.sql`

The migration adds this implementation baseline for the app:

| Area | Decision |
| --- | --- |
| Common TMF fields | Add reusable typed columns such as `tmf_id`, `tmf_href`, `tmf_type`, `tmf_base_type`, `tmf_schema_location`, `tmf_referred_type`, `tmf_name`, `tmf_description`, `tmf_lifecycle_status`, `tmf_state`, dates, priority, and external ID to every V001 app table. |
| Full TMF compatibility | Keep the V001 `tmf_payload` column as the complete validated TMF resource snapshot for fields that are not yet promoted to typed columns. |
| Characteristics and references | Add normalized `tmf_characteristic`, `tmf_resource_reference`, `tmf_external_identifier`, `tmf_related_party`, `tmf_note`, `tmf_attachment`, and `tmf_relationship` support tables. |
| API/resource map | Add `tmf_api_resource_map` rows for the selected local TMF APIs and resource roots. |
| Event contracts | Add baseline event contract rows for create, update, state-change, and delete events per reviewed API resource. |
| Privacy and audit | Add table-level privacy, retention, legal-hold, residency, masking, and audit policy rows. |
| High-volume candidates | `marketing_journey.event_outbox` |

## Event Contract Baseline

Events are registered in `marketing_journey.event_contract` using `marketing_journey.event_outbox` as the publication basis. Consumers must be added when integrations are designed; no app should directly write another app schema.

## Privacy, Retention, And Audit Baseline

| Table | Data classification | Retention class | Audit level |
| --- | --- | --- | --- |
| `marketing_journey.segment` | restricted | regulated_lifecycle | high |
| `marketing_journey.audience_snapshot` | restricted | regulated_lifecycle | high |
| `marketing_journey.campaign` | restricted | regulated_lifecycle | high |
| `marketing_journey.journey_definition` | restricted | regulated_lifecycle | high |
| `marketing_journey.journey_state` | restricted | regulated_lifecycle | high |
| `marketing_journey.treatment_decision` | restricted | regulated_lifecycle | high |
| `marketing_journey.contact_policy_decision` | restricted | regulated_lifecycle | high |
| `marketing_journey.campaign_performance_snapshot` | restricted | regulated_lifecycle | high |
| `marketing_journey.event_outbox` | restricted | regulated_lifecycle | high |

## Build Gate Result

| Gate item | Result |
| --- | --- |
| API/resource review | Complete for baseline implementation |
| V002 typed DDL | Complete: `database/postgres/suites/ts_bss_commercial/V007__refine_marketing_journey_tmf_core.sql` |
| Event contract register | Baseline complete |
| Privacy/retention/audit classification | Baseline complete |
| Remaining implementation control | Validate exact endpoint operations and contract tests as Angular/Spring Boot features are built |
