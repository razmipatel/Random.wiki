# Entra ID Access Packages – Architecture and Governance Model

## Overview

Entra ID Identity Governance Access Packages provide a centralized mechanism for managing access to enterprise resources through **policy-driven request workflows and automated entitlement assignment**. Access Packages group together resources such as Azure RBAC groups, Entra ID groups, or Microsoft 365 roles and expose them through a controlled self-service request process.

This model enables both **internal users and external B2B partner users** to request access to resources through the **MyAccess portal**, while ensuring that access provisioning, approval workflows, and lifecycle governance are managed through Entra ID Governance and SailPoint certification campaigns.

The solution supports **least privilege access**, **automated provisioning**, and **periodic attestation**, ensuring that access to enterprise resources remains controlled and auditable.

* * *

# 1. Access Package Operating Model

(Insert your **Operating Model Diagram** here — the one you created)

Purpose of this diagram:

Illustrates the **roles and responsibilities** across the access lifecycle.

| Role | Responsibility |
| --- | --- |
| **Workload Owners** | Define entitlements and approval workflows |
| **Identity Management Team** | Create and manage Access Packages and policies |
| **Internal & External Users** | Request access through MyAccess |
| **Approvers** | Review and approve access requests |
| **Identity Access Governance** | Run SailPoint certification campaigns |

* * *

# 2. Access Package Architecture

(Insert a small architecture diagram here)

Typical architecture elements:

    Users │MyAccess Portal │Entra ID Governance │Access Packages │AZZ RBAC Groups (PIM Eligible) │Azure / M365 Resources

Key components:

| Component | Function |
| --- | --- |
| **MyAccess Portal** | User self-service request interface |
| **Access Packages** | Bundle of entitlements |
| **Access Policies** | Define request rules and approvals |
| **PIM Eligible Groups** | Provide privileged access activation |
| **SailPoint Connector** | Synchronizes entitlements for certification |

* * *

# 3. Access Request Experience (MyAccess)

(Insert **1 screenshot of MyAccess catalog**)

Users request access through the **Entra ID MyAccess portal**, which provides a self-service interface for browsing and requesting Access Packages.

Access Packages represent bundles of resources such as:

- AZZ RBAC groups
- Entra ID security groups
- Microsoft 365 roles
- application access

Users select the required Access Package and submit a request, which triggers a policy-based approval workflow.

(Insert **1 screenshot of request form**)

Once submitted:

1. Request notifications are sent to approvers
2. Approvers review and approve the request
3. Entra ID Governance automation provisions the access

* * *

# 4. Access Provisioning

Once approval is granted, Entra ID Governance automatically assigns the entitlements defined within the Access Package.

Provisioning actions typically include:

- Assigning **PIM eligible membership to AZZ RBAC groups**
- Adding users to Entra ID security groups
- Granting access to Azure or Microsoft 365 resources
- Sending **email notifications to users confirming access**

This automation ensures that access provisioning occurs **consistently and without manual intervention**.

* * *

# 5. Access Lifecycle Governance

(Insert **SailPoint lifecycle diagram**)

Access granted through Access Packages is governed through **SailPoint certification campaigns**.

The SailPoint connector for Entra ID synchronizes entitlements such as:

- Entra ID roles
- Entra ID groups
- B2B users
- Access Package assignments

Certification campaigns are executed periodically to review access assignments.

During certification:

- Workload owners review user entitlements
- Access may be **approved, revoked, or modified**
- Revoked access removes the corresponding **Access Package assignment**

This ensures access remains aligned with **least privilege and compliance requirements**.

* * *

# 6. Key Design Principles

| Principle | Description |
| --- | --- |
| **Least Privilege Access** | Access granted through PIM eligible groups |
| **Self-Service Access** | Users request access through MyAccess |
| **Automated Provisioning** | Entra ID Governance assigns entitlements |
| **Separation of Duties** | Workload owners approve access |
| **Periodic Certification** | SailPoint campaigns validate access |
| **External Identity Governance** | B2B users governed through the same process |

* * *

# Optional (very useful for architecture review boards)

Add a small box:

### Supported Identity Types

- Internal workforce identities
- External B2B partner identities
- Privileged administrative identities via PIM

* * *

# Diagram Set for the Section (Ideal)

You already have most of these:

1️⃣ **Operating Model Workflow**  
2️⃣ **Access Package Architecture**  
3️⃣ **MyAccess Request Screenshots**  
4️⃣ **Provisioning / PIM entitlement flow**  
5️⃣ **SailPoint lifecycle governance**

This is **exactly the right set** for an HLD.

* * *

✅ If you'd like, I can also show you **one diagram that almost every enterprise includes but most people forget**:

**Access Package Logical Model**

    Catalog │Access Package │Resources │Groups / Apps / Sites │Policies

That diagram makes **architects and auditors very happy**.