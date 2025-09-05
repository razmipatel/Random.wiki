Hi Brian,

Apologies for the delayed response, and thank you for your patience. Please see below:

Role Assignment Documentation & Approvals

Documentation on role assignments is being developed as part of Service Transition (due for completion in December).

Currently, the Identity Management team handles both approvals and assignments of roles, supported by Remedy CRQs.

For new subscriptions, base roles are created via Terraform, and Security-based roles reference Remedy group IT Security_Arch (example CRQ000002712268).

RBAC Documentation

In addition to the PAM Controls Wiki, please refer to [ELZ HLD – Governance Section](HLD - Azure Enterprise LandingZone 2024 - Cloud Foundations - AIB IT WIKI), which covers RBAC role naming standards and conventions.

Let me know if further detail is required, and I’ll ensure this is incorporated in the Service Transition documentation.

Current Role Assignments

Attached are extracts covering Production (aibonline.onmicrosoft.com) and Test/Lab (aibontinedev.onmicrosoft.com) tenants.

Production, Non-Production, and Dev assignments follow controlled processes; the Lab tenant is a playground environment with relaxed governance, provided here for completeness.

Some issues remain with extracting data from Test, but I’ll share this once resolved.

Entitlements

We are extending the Entra ID Group Schema to support entitlement information, similar to how this is done on-premise.

Attributes will include:
• Owner (STAFFID)
• Deputy (STAFFID)
• Requestable (Y/N)
• Tier (0/1/2)

These will integrate with SailPoint and iRequest for entitlement governance.

Attestation

We are moving from a manual attestation process to an automated one (Infosys supporting this).

For now, I’ve re-attached the current quarterly manual attestation process for reference.

Approvals

Identity Management currently owns approvals (except Security roles). Once the iRequest integration is delivered, SailPoint will drive this workflow.

Custom Roles

Aside from AKSFullReader, all assignments use built-in roles.

The AKSFullReader role is being retired in the coming weeks (tracked under [CLD-2430]) and will no longer be used.

Please let me know if you’d like further detail on any of these items.

Regards,
Razmi


================================
Hi Brian,

Thanks for your note. Please find below a summary addressing your points, along with extracts from both the Lab and Production tenants (attached).

1. Role Assignment Documentation & Approvals

Roles are proposed by application owners and facilitated through our team using Entra PIM-enabled groups.

Approval workflows follow the PAM controls defined by Security, ensuring segregation of duties.

2. Current Role Assignments

Extracts have been generated for Production, Non-Production, Dev, and Lab.

The Lab tenant is provided for completeness but should be considered a playground environment, not reflective of Production governance.

3. Integration with Entitlements & Attestation

We use a manual attestation process (previously shared) to confirm ownership and usage.

Entitlement workflows are being aligned with this process, including approval and recertification steps.

4. Custom Roles

Only one custom role is currently in use (AB Health). The owners are in the process of retiring this role, expected next week. No new custom roles are being created.

5. Attribute Extensions (Ownership & Tiering)

We are extending attributes (ownership, requestable status, tiering) to strengthen entitlement management. This supports visibility of role ownership and ensures alignment with attestation.

Please let me know if further detail is required on any of these points.