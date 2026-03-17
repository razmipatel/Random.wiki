## 6. Identity Model

### 6.1 Overview

The solution supports multiple identity types to enable controlled governance of both internal and external access across SailPoint IdentityIQ and Microsoft Entra ID.

### 6.2 Identity Types

| Identity Type | Description | Source | System of Record |
| --- | --- | --- | --- |
| Standard Staff | Internal AIB employees | SAP HR / AD | SailPoint |
| B2B User | External partner users | SailPoint QuickLinks | SailPoint |
| AZZ / Privileged | Elevated/admin identities | AD / Entra ID | SailPoint |

* * *

### 6.3 Identity Attributes (B2B)

| Attribute | Source | Target (Entra ID) | Mandatory |
| --- | --- | --- | --- |
| First Name | QuickLinks | givenName | Yes |
| Last Name | QuickLinks | surname | Yes |
| Email | QuickLinks | userPrincipalName | Yes |
| Partner Company | QuickLinks | group mapping | Yes |
| Manager | QuickLinks | manager reference | Yes |
| Start Date | QuickLinks | lifecycle control | Yes |
| End Date | QuickLinks | lifecycle control | Yes |

* * *

### 6.4 Identity Correlation

- Primary correlation: **email address**
- Secondary: **staff ID (where available)**
- Supports multiple identities per user
- Relationships maintained within SailPoint identity graph

* * *

## 7. B2B User Lifecycle Design

### 7.1 Lifecycle Stages

| Stage | Description |
| --- | --- |
| Request | Submitted via QuickLinks |
| Approval | Sponsor / Manager approval |
| Provisioning | Identity created + invite sent |
| Invitation | User accepts via email |
| Active | User accesses tenant |
| Review | Attestation or expiry |
| Deprovision | Access removed + account deleted |

* * *

### 7.2 Provisioning Flow

- SailPoint creates identity
- Custom API triggers Graph invite
- User receives Entra invitation
- User consents and joins tenant

* * *

### 7.3 Deprovisioning Flow

- Trigger:

    - End date reached OR
    - Attestation revoke
- Actions:

    - Remove group membership
    - Disable account
    - Delete after retention

* * *

## 8. QuickLinks Form Design

### 8.1 Form Fields

| Field | Type | Mandatory |
| --- | --- | --- |
| First Name | Text | Yes |
| Last Name | Text | Yes |
| Email | Text | Yes |
| Partner Company | Dropdown | Yes |
| Manager | Lookup | Yes |
| Start Date | Date | Yes |
| End Date | Date | Yes |

* * *

### 8.2 Validation Rules

- Email must be external
- End date &gt; start date
- Partner must exist

* * *

### 8.3 Workflow Behaviour

- Submit → approval workflow
- Approve → API provisioning
- Reject → notify requester

* * *

## 9. Custom Plugin / API Design

### 9.1 Overview

Custom SailPoint module enabling integration with Entra ID.

* * *

### 9.2 Functions

| Function | Description |
| --- | --- |
| Create B2B | Send invite |
| Update B2B | Modify attributes |
| Delete B2B | Remove user |
| Assign Group | Baseline access |
| Manage PIM | Eligible membership |

* * *

### 9.3 Authentication

- Service Principal
- Microsoft Graph API

* * *

### 9.4 Error Handling

- Retry logic
- Logging
- Failure reporting

* * *

## 10. Entra ID Connector Configuration

### 10.1 Overview

New Entra ID Connector replaces legacy Azure AD connector.

* * *

### 10.2 Capabilities

| Capability | Method |
| --- | --- |
| Users | Native |
| Groups | Native |
| Access Packages | Native |
| Built-in roles | Native |
| M365 roles | PowerShell |
| PIM groups | PowerShell |

* * *

## 11. Access Package Design

### 11.1 Naming Convention

`AP-<Partner>-AZZ-RBAC-<Role>`

* * *

### 11.2 Components

- Catalog
- Access Package
- Policy
- Resources

* * *

### 11.3 Policy Model

| Type | Description |
| --- | --- |
| Internal | Manager approval |
| External | Connected Organisation |

* * *

### 11.4 Assignment Model

- PIM eligible membership
- No direct assignment

* * *

## 12. Attestation Design

### 12.1 Frequency

Quarterly

* * *

### 12.2 Scope

- B2B users
- Access Packages
- AZZ-RBAC groups

* * *

### 12.3 Process

- Campaign created
- Reviewers approve/revoke
- Revocation removes access

* * *

## 13. Logging, Audit and Monitoring

### 13.1 Log Sources

| Source | Logs |
| --- | --- |
| Entra ID | Audit |
| Entra Governance | Entitlement |
| Sign-in | Auth |
| SailPoint | Workflow |

* * *

### 13.2 Flow

Entra → Log Analytics → Event Hub → QRadar

* * *

### 13.3 Monitoring

- provisioning failures
- API errors
- PIM issues

* * *

# 2. Design Tables (Ready for Appendix)

## Access Package Matrix

| Package Name | Groups | Approval | Users |
| --- | --- | --- | --- |
| AP-Globant-AZZ-RBAC-Reader | Reader group | Manager | B2B |
| AP-Internal-AZZ-RBAC-Admin | Admin group | Multi-stage | Internal |

* * *

## PIM Model

| Group | Assignment | Activation |
| --- | --- | --- |
| AZZ-RBAC-Reader | Eligible | No approval |
| AZZ-RBAC-Admin | Eligible | Approval required |

* * *

## Naming Standards

| Object | Format |
| --- | --- |
| Group | AZZ-RBAC-&lt;Env&gt;-&lt;Role&gt; |
| Access Package | AP-&lt;Partner&gt;-AZZ-RBAC-&lt;Role&gt; |
| B2B Group | AZZ-RBAC-B2B-&lt;Partner&gt; |