Key Topics
Agreement to use OAuth for all SailPoint API access, pending iRequest team confirmation. MFA with justification will be enforced.

Confirmed that SailPoint cannot add/read Entra ID “eligible” group members — requires custom scripts for membership assignment and attestation.

Discussed SailPoint limitations and need for a custom attestation approach aligned with quarterly access reviews.

Reviewed two design documents (attestation and tagging) shared by Sean; follow-up review required.

Discussed project timelines, resource allocations, and delivery phases — Connector → iRequest → Attestation.

PMO requested task/resource breakdown; concerns raised about excessive granularity.

Noted delivery leadership changes and need to align with AIB’s standard governance framework.

Next steps agreed for aligning tasks to AIB terminology and simplifying resourcing estimates.

1. Infosys SoW & Resourcing
Sean’s SoW: Confirm with @Karolina Pach on project IDs for chargeable time.

Resource breakdown: Estimated 25 days across 3 Infosys resources + 5 days SailPoint PS.

Action: Kamal to simplify Excel breakdown and reshare per project expectations.

2. Access Management & Identity Requirements
Custom Scripts:

Script 1: Manages eligible group assignments via iRequest.

Script 2: Supports attestation and stale assignment cleanup.

Attestation: Can proceed in parallel with iRequest integration, following quarterly review cycles.

Connector Testing: Initial deployment to use Postman/API for testing prior to integration.

3. Project Delivery & Governance
Delivery to follow AIB's standard lifecycle:

High-Level Design (HLD)

QA/Test Plans

Pre-Production validation

Production readiness

Action: Razmi to map tasks to AIB lifecycle terminology.

Noted delivery leadership transitions (Aaron → Carolina → Kamal); recommendation to engage AIB’s internal delivery oversight.

4. Design Documentation & Testing
Azure Attestation: Sean to share documentation covering tagging and attestation logic.

Connector Testing: New Entra connector to support both attestation and iRequest use cases.