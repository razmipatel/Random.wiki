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