# Access Packages Operating Model and Governance Workflow

The Access Packages operating model establishes a structured lifecycle for managing access to enterprise resources within Entra ID. The model separates **entitlement definition, access provisioning, and ongoing governance**, ensuring that access is granted based on clearly defined roles and reviewed periodically for compliance.

The process begins with **Workload Owners**, who are responsible for defining the required roles, resource entitlements, and workflow approvers for their applications or platforms. These entitlements typically represent Azure RBAC groups, Entra ID groups, or Microsoft 365 roles that grant access to specific services or workloads.

Once the entitlement structure is defined, the **Identity Management Team** implements this design within Entra ID Governance by creating **Access Packages and associated policies**. These packages group the required resources together and define the request and approval rules for both internal users and external B2B users. Policies also control factors such as eligibility, approval workflows, and request visibility.

Access is requested by **internal or external users** through the **MyAccess portal**, which provides a self-service interface for requesting entitlements. The request process triggers automated email notifications to the relevant approvers and stakeholders.

Following approval, **Entra ID Governance automation** provisions the access by assigning the appropriate entitlements contained within the Access Package. This typically includes assigning the user as a **PIM-eligible member of AZZ RBAC groups or other Entra ID groups**, enabling secure and controlled access to enterprise resources.

To maintain governance and regulatory compliance, access granted through Access Packages is subject to **periodic certification campaigns managed through SailPoint**. The **Identity Access Governance function** creates quarterly certification campaigns that review current access assignments across both internal and external identities.

During the certification process, **Workload Owners review the assigned entitlements and either approve, revoke, or modify access as required**. Any access that is revoked through the attestation process results in the removal of the corresponding Access Package assignment from the user account.

This operating model ensures that access management remains **automated, auditable, and aligned with least privilege principles**, while maintaining clear accountability between workload owners, identity teams, and governance functions.