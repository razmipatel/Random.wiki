# Entra ID Access Packages & PIM Integration - Low-Level Design (LLD)

## 1. Naming Conventions
A consistent naming strategy is critical for automation and discovery.

| Object Type | Naming Pattern | Example |
| :--- | :--- | :--- |
| **Catalog** | `CAT-[Department/Scope]-[Env]` | `CAT-CloudPlatform-PROD` |
| **Access Package** | `AP-[RoleName]-[Scope]-[ReqType]` | `AP-AzureDevOpsAdmin-Global-Standard` |
| **Security Group (PIM)** | `SEC-PIM-[RoleName]-[Scope]` | `SEC-PIM-AzureDevOpsAdmin-Global` |
| **Policy** | `POL-[Audience]-[ApprovalType]` | `POL-Internal-AutoApprove` |

---

## 2. Detailed Configuration

### 2.1 Catalogs
*   **External Sharing**: Enabled for "Connected Organizations" only.
*   **Sponsors**: Required for external user packages.

### 2.2 Access Packages
Each package typically contains ONE PIM-enabled security group.

| Setting | Standard Config | High Privilege Config |
| :--- | :--- | :--- |
| **Description** | Required. | Required + Warning Banner. |
| **Requests** | Users can request. | Users can request. |
| **Approval Stages** | 1 (Manager). | 2 (Manager + Security Team). |
| **Approver Decision** | 14 Days. | 7 Days. |
| **Enable New Requests**| Yes. | Yes. |

### 2.3 Access Package Policies
#### Policy A: Internal Employees
*   **Subject**: All Member Users (or specific attributes).
*   **Approval**: Single Stage (Manager).
*   **Expiration**: 365 Days.
*   **Access Review**: Self-Review, every 6 months.

#### Policy B: External Partners (B2B)
*   **Subject**: Specific Connected Organizations.
*   **Approval**: Two Stage (Internal Sponsor -> External Sponsor).
*   **Expiration**: 90 Days.
*   **Access Review**: Sponsor Review, Quarterly.

### 2.4 PIM for Groups Configuration (Enforcement)
The Security Group assigned by the Access Package is PIM-Enabled.

| Setting | Value | Rationale |
| :--- | :--- | :--- |
| **Activation Max Duration** | 8 Hours | Limits blast radius of compromised sessions. |
| **Require MFA** | **Yes** | Mandatory for all privileged actions. |
| **Require Justification** | Yes | For audit trails. |
| **Require Ticket Info** | Optional | Integration with ITSM (ServiceNow) if available. |
| **Require Approval** | No | Approval happened at *Package Request* time. Activation is auto-approved but logged. |

---

## 3. Workflows

### 3.1 PIM Activation Logic
This details the user experience *after* they have the Access Package.

```mermaid
flowchart TD
    start(User Needs Elevated Access) --> check[Check Eligibility in PIM]
    check -->|Eligible| activate[Click Activate]
    activate --> mfa{MFA Satisfied?}
    mfa -- No --> challenge[Perform MFA]
    challenge --> mfa
    mfa -- Yes --> context[Enter Justification & Duration]
    context --> submit[Submit Activation]
    submit --> validate[Entra ID Validation]
    validate -->|Success| active[User Active in Group]
    active --> role[User has Azure/Entra Role]
    role --> work[Perform Tasks]
    work --> timeout{Time Epired?}
    timeout -- Yes --> remove[Access Removed]
```

### 3.2 External Guest Invite Flow
This details how a new external partner gets onboarded.

```mermaid
sequenceDiagram
    participant ExtUser as External Partner
    participant Portal as MyAccess Portal
    participant Sponsor as Internal Sponsor
    participant Entra as Entra ID

    ExtUser->>Portal: Access Link Provided via Email
    Portal->>ExtUser: "Sign in" (or Create Account)
    ExtUser->>Portal: Request "Vendor Access Package"
    Portal->>Sponsor: Notify Sponsor
    Sponsor->>Portal: Approve Request
    
    Portal->>Entra: Create Guest Object (if new)
    Entra->>ExtUser: B2B Invitation Redemption
    ExtUser->>Entra: Accept Terms & MFA Setup
    Entra->>Portal: Grant Access to Package
    Portal->>Entra: Add Guest to PIM Group (Eligible)
```

---

## 4. Conditional Access Design
Two specific CA policies are required:

1.  **"Secure Governance Interfaces"**:
    *   **Target**: App "User Access Verification", "Azure AD Privileged Identity Management".
    *   **Conditions**: All Users.
    *   **Grant**: Require Phishing-Resistant MFA (e.g., FIDO2) or Strength 2 (Authenticator App).

2.  **"Block Risky Access to PIM"**:
    *   **Target**: PIM Actions.
    *   **Conditions**: High User Risk OR High Sign-in Risk.
    *   **Grant**: Block.

---

## 5. Operational Runbooks

### 5.1 Joiners
*   **Trigger**: New employee added to HR system.
*   **Action**: Attribute-based automations can auto-assign "Birthright" Access Packages (non-privileged). for Privileged access, user goes to `myaccess.microsoft.com` and requests relevant role packages.

### 5.2 Leavers (Revocation)
*   **Trigger**: Account disabled in Entra ID.
*   **Action**:
    *   Access Packages: Assignments automatically removed implies PIM Group membership removed.
    *   PIM: Eligibility removed implies no ability to activate.
    *   Guest Users: If Access Package was the *last* assignment, Block Guest Account (Lifecycle Workflow).

### 5.3 Break-Glass Mechanism
*   **Scenario**: PIM service is down or MyAccess is unavailable.
*   **Exception**: 2 x Global Admin Accounts are *permanently* assigned (Active) to the `Global Administrator` role, excluded from CA policies requiring MFA (secured via FIDO2 keys only).
*   **Monitoring**: Alert triggered immediately if BG accounts verify.

---

## 6. Test Plan

| ID | Scenario | Expected Result |
| :--- | :--- | :--- |
| **TC-01** | Internal User Request | Approval email sent to Manager. After approval, user is in PIM Group. |
| **TC-02** | PIM Activation | User prompted for MFA. Role active for 8 hours. |
| **TC-03** | Guest User Invite | Guest account created. Terms of Use presented. Access granted. |
| **TC-04** | Access Review - Deny | User removed from Access Package and PIM Group. |
| **TC-05** | Expiry | Access automatically removed 24h after end date. |

---

## 7. Monitoring & KPIs
*   **Dashboards**: Workbook "Entra ID Governance Dashboard".
*   **KPIs**:
    *   % of Roles Managed by PIM (Target: 100%)
    *   % of Guests with Expired Review (Target: 0%)
    *   Average Approval Time (Target: < 24 Hours)
    *   Failed Activation Attempts (Security Alert)
