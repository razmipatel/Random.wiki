# Entra ID Access Packages & PIM Integration - High-Level Design (HLD)

## 1. Executive Summary
This document outlines the High-Level Design for implementing an Identity Governance solution using Microsoft Entra ID Access Packages and Privileged Identity Management (PIM). The primary objective is to secure and govern access to privileged RBAC roles through a request-based, time-bound, and approved workflow mechanism, catering to both internal employees and external B2B guests.

| **Component** | **Description** |
| :--- | :--- |
| **Solution Name** | Entra ID Governance - Access Packages & PIM Integration |
| **Primary Goal** | Automated, governed access to privileged roles via RBAC groups. |
| **Key Technologies** | Entra ID Entitlement Management, PIM for Groups, Conditional Access. |
| **Target Audience** | Internal Admins, DevOps, B2B Guest Partners. |

---

## 2. Goals, Scope & Non-Goals

### 2.1 Goals
- **Least Privilege**: Ensure users have zero standing access to privileged roles.
- **Automated Lifecycle**: Automate the joiner, mover, and leaver processes for privileged access.
- **External Collaboration**: Securely onboard and govern guest users without manual provisioning.
- **Compliance**: Enforce regular access reviews and audit trails for all privileged grants.

### 2.2 Scope
- **In-Scope**:
    - Entra ID Security Groups used for Azure and Entra role assignments.
    - PIM activations for group membership/ownership.
    - Access Packages for requesting group membership.
    - Internal and B2B Guest user flows.
    - Conditional Access policies for request and activation portals.
- **Out-of-Scope**:
    - Governance of on-premises Active Directory groups (unless synced and cloud-managed).
    - Application-specific role management outside of Azure/Entra RBAC.
    - Non-privileged "productivity" access (e.g., Teams/SharePoint access packages) – *This design focuses on Privileged Access*.

---

## 3. Architecture Overview

 The solution leverages **Entitlement Management** as the front-door for requesting access, and **Privileged Identity Management (PIM)** as the enforcer of temporary, elevated permissions.

### 3.1 Logical Architecture

```mermaid
graph TD
    subgraph "Request Layer (Ent entitlement Management)"
        User[Requester (Internal/Guest)] -->|Requests Access| AP[Access Package]
        AP -->|Triggers| Approval[Approval Workflow]
        Approval -->|Approve| Assignment[Assignment to Group]
    end

    subgraph "Enforcement Layer (PIM for Groups)"
        Assignment -->|Adds User as Eligible| PIMGroup[PIM-Enabled Security Group]
        PIMGroup -->|User Activates| ActiveMember[Active Membership]
        ActiveMember -->|Grants Role| Role[Azure/Entra RBAC Role]
    end

    subgraph "Security Controls"
        MFA[MFA & Conditional Access]
        Review[Access Reviews]
    end

    User -.->|MFA Check| MFA
    ActiveMember -.->|MFA for Activation| MFA
    PIMGroup -.->|Quarterly Review| Review
```

### 3.2 Key Components
1.  **Catalogs**: Containers for logical grouping of resources and packages (e.g., "Azure Platform Ops", "External Vendor Access").
2.  **Access Packages**: Bundles of resources (PIM groups) that users request.
3.  **Connected Organizations**: Defined external partners to allow specific B2B collaboration paths.
4.  **PIM for Groups**: The mechanism to turn static group membership into "Eligible" membership, requiring activation.

---

## 4. End-to-End Workflows

### 4.1 Request & Approval Workflow
This flow covers the initial request for access.

```mermaid
sequenceDiagram
    participant User as Requester
    participant MyAccess as MyAccess Portal
    participant Approver as Manager/Sponsor
    participant Entra as Entra ID Core
    participant PIM as PIM Service

    User->>MyAccess: Request Access to "Azure DevOps Admin" Package
    MyAccess->>MyAccess: Evaluate Policy (MFA, CA)
    MyAccess->>Approver: Send Approval Request via Email/Teams
    Approver->>MyAccess: Approve Request
    
    MyAccess->>Entra: Provision User to PIM Group (Eligible Member)
    Entra->>User: Notify Access Granted
    
    Note right of User: User now has 'Eligible' standing access.<br/>No privileges are active yet.
```

### 4.2 Activation Workflow (Just-in-Time)
Once a member of the Access Package, the user activates their role.

```mermaid
sequenceDiagram
    participant User
    participant PIM as PIM Service
    participant MFA
    participant Resource as Azure Resource

    User->>PIM: Request Activation (Duration: 4 Hours)
    PIM->>MFA: Enforce Strong Auth
    MFA-->>PIM: Success
    PIM->>User: Prompt for Justification/Ticket #
    User->>PIM: "Fixing Incident #1234"
    PIM->>Resource: Add User to Active Role (Temporary)
    
    Note right of Resource: User performs tasks...
    
    PIM->>Resource: Remove User from Active Role (After 4 Hours)
```

---

## 5. Identity Lifecycle

### 5.1 Internal Users
- **Onboarding**: Users can request packages based on their department/role.
- **Moves**: Access Packages can check specific user attributes; if attributes change, assignments can be re-evaluated (if using dynamic policies) or manually expired.
- **Leavers**: When a user account is disabled/deleted in HR/Entra ID, assignments are automatically stripped, and PIM eligibility ceases.

### 5.2 External (B2B) Users
- **Invitation**: Access Packages will be configured to allow users from **Connected Organizations**. If a user does not exist, an invite is sent, and the account is created as a Guest upon redemption.
- **Sponsorship**: External requests must be approved by an internal Sponsor or specific external contact.
- **Expiration**: Strict expiration policies (e.g., 90 days) will be enforced for all guest packages, requiring renewal verification.

---

## 6. Governance & Security Model

### 6.1 Roles & Responsibilities
| Role | Responsibility |
| :--- | :--- |
| **Catalog Owner** | Manages the resources and policies within a specific domain (e.g., Cloud Platform Team). |
| **Access Package Manager** | Creates and maintains packages, ensures policies are up to date. |
| **Approver** | Vets requests for access. Typically a line manager or resource owner. |
| **Reviewer** | Conducts periodic access reviews. |
| **Global Admin** | Break-glass management and tenant-level configurations. |

### 6.2 Security Controls
- **MFA Enforcement**: Required at both Request time (via Conditional Access on MyAccess) and Activation time (via PIM context).
- **Justification**: Mandatory for both Request and Activation.
- **Risk-Based CA**: Block requests from High User Risk or Non-Compliant devices.

---

## 7. Logging & Auditing Plan
All actions are logged to Azure Monitor / Sentinel.
- **Audit Logs**:
    - Who requested access and when.
    - Who approved the request.
    - When PIM activation occurred.
- **Compliance Evidence**: Monthly reports generated showing "Who has access to what" and "Review completion status".

---

## 8. Risks, Assumptions & Dependencies
- **Assumption**: All target resources support Entra ID Group-based RBAC.
- **Assumption**: Use of P2 / Governance licenses for all in-scope users.
- **Risk**: "Approval Fatigue" – mitigated by multi-stage approvals and batched reviews.
- **Dependency**: Define "Connected Organizations" list before external roll-out.
