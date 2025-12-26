Subject: Recommendation: Storing Tier 0/1 Classification on Entra ID Groups & Ingesting into SailPoint

Hi [SailPoint SME Name] and [Entra Engineer Name],

Summary (TL;DR)

Recommended: Use a Microsoft Graph schema extension on Entra ID groups to store the Tier 0/1 classification and have SailPoint ingest the extension attribute via connector customization/mapping.

Not recommended long-term: Using the group Description field for Tier data (quick but brittle, poor governance, higher risk of drift).

Next steps: Small POC to validate connector mapping, performance, and governance controls (details below).

Why schema extensions

Fit for purpose: Schema extensions allow us to add typed metadata to group objects (e.g., tierClassification = Tier0|Tier1|NonPriv).

Governance & control: We can lock down who can write the attribute via app permissions/RBAC and audit changes cleanly.

Scalability: Cleanly queryable by Graph for downstream systems (SailPoint, reporting), without overloading user-facing fields.

References: Microsoft Graph schema extensions for groups; Entra Custom security attributes are not supported on groups (attributes are for users/service principals).
Docs: Custom security attributes (Microsoft Learn) and “Add custom data to groups using schema extensions” (Microsoft Graph).

Why not the Description field

Ambiguity & collisions: Description has mixed business uses today (CRQ notes, free text). Adding Tier data invites drift.

Validation & consistency: No enforced values/format; harder to guarantee accurate sync and policy decisions.

Operational risk: End-user updates (UI, scripting) can unintentionally change/remove Tier data; audit is noisy.

SailPoint feasibility

Yes—supported with mapping: SailPoint (IdentityNow or IdentityIQ) can ingest Graph extension attributes with connector schema extension/mapping (OOB for standard attributes; custom mapping for extensions).

Approach: Extend the Azure AD/Entra connector (or use a REST/Graph call where needed) to retrieve the extension property and map it to a managed attribute in SailPoint for certifications, reporting, and policies.

Proposal: 1–2 sprint POC

Scope

Design the extension:

Namespace: ext_{AppId}_TierMetadata

Properties: tierClassification (enum: Tier0, Tier1, NonPriv), dataOwner (string, optional).

Provision & backfill:

Register app; create schema extension; set values on a pilot set of groups (e.g., 50–100).

Connector mapping in SailPoint:

IdentityNow: extend the Azure AD source schema and attribute mappings.

IdentityIQ: extend application schema and aggregation task or use a secondary REST call if required.

Controls & operations:

RBAC: restrict write to the extension to a service principal used by approved automation only.

Change path: iRequest → workflow → automation writes to extension → audit in Entra & SailPoint.

Validation & tests:

Aggregation latencies, error handling, and re-tries.

Certification/reporting views using the mapped attribute.

Negative tests (invalid values blocked).

Acceptance criteria

Extension values visible on target groups via Graph.

Attribute appears and stays consistent in SailPoint after full/Delta aggregations.

Performance impact negligible on nightly jobs.

Update path is controlled, auditable, and reversible.

Decision call

Unless there are connector limitations we’ve missed, I recommend we standardize on the schema extension approach and retire Description-based Tier tagging.

Could you both confirm any constraints on:

Connector extension/mapping effort and release path (SailPoint), and

App registration, permissions, and deployment of the schema extension in our tenants (Entra)?

If you’re both aligned, I’ll draft the POC tasks and spin up a small pilot.

Thanks,
Razmi

References (for convenience)

Microsoft Learn — Custom security attributes in Microsoft Entra ID (note: not supported on groups)

Microsoft Graph — Add custom data to groups using schema extensions