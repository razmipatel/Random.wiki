SailPoint to Entra ID PoT Summary
Purpose
To validate the integration of SailPoint with Microsoft Entra ID for B2B identity provisioning, Azure RBAC (cloud-only group management), privileged identity management (PIM) for eligible and static access control, and role-based access for Entra ID and Microsoft 365 compliance roles.

PoT Activities Performed
Connector Setup

Successfully created a new Entra ID Connector App registration.

Integration was tested using a Lab Entra ID tenant and the SailPoint development environment.

B2B Identity Lifecycle Testing

Successfully created Identity Cubes in SailPoint for B2B users.

Guest invitations were issued via SailPoint, confirming B2B onboarding workflows.

Identity Cube creation is a confirmed prerequisite for issuing guest invitations.

Group & Entitlement Management

Validated SailPoint's ability to manage cloud-only Entra ID groups.

Static group membership assignments were tested successfully.

Connector exhibited inconsistent behavior, occasionally requiring multiple approval retries before completing group membership changes in Entra ID.

Privileged Access Management

PIM-enabled group assignments (eligible roles) were not tested.

PIM assignment for Entra ID built-in roles and Microsoft 365 compliance roles was not tested.

Current SailPoint connector lacks visible capabilities for managing PIM entitlements via the UI or workflow engine.

PoT Closure Statement
This Proof of Technology is now closed.
Core integration scenarios — including identity provisioning and basic group assignment — were successfully validated. B2B invite workflows are proven functional. The connector requires further development and configuration to support advanced use cases such as PIM eligibility and role assignments.

PoT Outcome & Next Steps
✅ Confirmed:

B2B and member user provisioning

Cloud-only group management using Microsoft Graph API

⚠️ Pending Further Testing:

Assigning and removing B2B/member users to:

PIM-enabled groups (eligible)

Entra ID built-in roles

Microsoft 365 compliance roles

Next Steps:

Enhance connector configuration to support API-based role and PIM assignments.

Investigate SailPoint's support for PIM entitlement management (both Entra ID and M365 roles).

Define production-grade architecture, entitlement model, and governance controls before moving to full deployment.