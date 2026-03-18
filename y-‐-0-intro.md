> 
> “This document provides the detailed technical design and configuration required to implement the solution defined in the HLD…”

* * *

### Assumptions

Keep — but:

- Only include **technical assumptions**
- Remove business/general ones already in HLD

* * *

### Dependencies and Risks

Keep — but:

- Focus on **implementation dependencies**
- e.g. connector readiness, Graph permissions, environments, CyberArk, etc.

* * *

### Solution Design

Keep — this becomes your **entry point into the detailed design**

- Add a **diagram**
- Then point to detailed sections below

* * *

### Application / Data / Technology Architecture

👉 My recommendation for YOUR design:

**Collapse these into one section or repurpose them**

Because:

- You’re not designing a traditional app stack
- This is an **IAM / integration solution**

### Better structure:

Replace with:

- **Solution Components Overview**
- **Integration Architecture**
- **Data / Identity Flow (optional)**

* * *

### Security Architecture

✅ Keep — but make it **technical and implementation-focused**

- Service principals
- permissions
- secret storage
- Graph scopes
- PIM model

* * *

### Decision Options and Rationale

⚠️ Optional in LLD

- Keep only if:

    - There are **technical trade-offs still relevant**
- Otherwise:

    - Keep very short or move to HLD reference

* * *

### Glossary + Appendix

✅ Keep — very useful for:

- naming conventions
- attribute mappings
- API payloads
- scripts

* * *

## ✔️ Final recommendation

Do this:

- Keep all sections
- Strip them down to **LLD-relevant detail**
- Add a line like:

> 
> “Refer to HLD Section X for high-level context”

* * *

# 2. Now let’s start the core LLD sections

I’ll give you **clean, implementation-ready content** for each.

* * *

# Identity Model

## Purpose

Defines how identities are structured, correlated, and managed across SailPoint and Entra ID.

## Content

The solution supports multiple identity types to enable controlled governance of both internal and external access.

### Identity Types

| Identity Type | Description | Source | System of Record |
| --- | --- | --- | --- |
| Standard Staff | Internal AIB employees | SAP HR / AD | SailPoint |
| B2B User | External partner users | SailPoint (QuickLinks) | SailPoint |
| AZZ / Privileged | Elevated/admin identities | AD / Entra ID | SailPoint |

* * *

### Identity Attributes (B2B)

| Attribute | Source | Target (Entra ID) | Mandatory |
| --- | --- | --- | --- |
| First Name | Form | givenName | Yes |
| Last Name | Form | surname | Yes |
| Email | Form | mail / userPrincipalName | Yes |
| Partner Company | Form | extension attribute / group mapping | Yes |
| Manager | Form | manager reference | Yes |
| Start Date | Form | lifecycle control | Yes |
| End Date | Form | lifecycle control | Yes |

* * *

### Identity Correlation

- Correlation is based on:

    - Email (primary)
    - Staff ID (where available)
- Multiple identities per person supported
- Relationships maintained within SailPoint identity model

* * *

# B2B User Lifecycle Design

## Lifecycle Stages

### 1. Request

- Initiated via **QuickLinks form**
- Captures identity + governance attributes

### 2. Approval

- Routed to:

    - Sponsor / Relationship Manager
- Supports:

    - approve / reject
    - audit logging

### 3. Provisioning

- SailPoint:

    - creates identity
- API:

    - triggers Entra B2B invite

### 4. Invitation

- Entra sends invite email
- User accepts + consents

### 5. Active State

- User exists as **B2B guest**
- baseline group assigned

### 6. Expiry / Review

- based on end date OR attestation

### 7. Deprovisioning

- remove group access
- disable account
- delete after retention

* * *

# QuickLinks Form Design

## Form Fields

| Field | Type | Mandatory | Notes |
| --- | --- | --- | --- |
| First Name | Text | Yes |  |
| Last Name | Text | Yes |  |
| Email | Text | Yes | must be external |
| Partner Company | Dropdown | Yes | linked to group |
| Manager | Lookup | Yes |  |
| Start Date | Date | Yes |  |
| End Date | Date | Yes |  |

* * *

## Validation Rules

- Email must be external domain
- End date &gt; start date
- Partner must exist

* * *

## Behaviour

- Submit → triggers workflow
- Approve → API call
- Reject → notify requester

* * *

# Custom Plugin / API Design

## Purpose

Extends SailPoint to support Entra operations not available natively.

* * *

## Functions

| Function | Description |
| --- | --- |
| Create B2B User | Sends invite via Graph |
| Update B2B User | Updates attributes |
| Delete B2B User | Removes user |
| Assign Group | baseline access |
| Manage PIM | eligible membership |

* * *

## Authentication

- Service Principal
- Graph API

* * *

## Error Handling

- retries
- logging
- status return to SailPoint

* * *

# Entra ID Connector Configuration

## Connector Type

- Entra ID Connector (new)

* * *

## Functions

| Capability | Method |
| --- | --- |
| User aggregation | Native |
| Group aggregation | Native |
| Access Packages | Native |
| Built-in roles | Native |
| M365 roles | PowerShell |
| PIM eligible groups | PowerShell |

* * *

## Key Config

- Graph permissions
- aggregation schedule
- provisioning rules

* * *

# Access Package Design

## Structure

### Naming

AP-&lt;Partner&gt;-AZZ-RBAC-&lt;Role&gt;

* * *

### Components

- Catalog
- Access Package
- Policies
- Resources (groups)

* * *

## Policies

### Internal

- manager approval

### External

- Connected Organisation
- sponsor approval

* * *

## Assignment Model

- assigns **PIM eligible membership**
- no direct privilege

* * *

# Attestation Design

## Frequency

- Quarterly

* * *

## Scope

- B2B users
- Access Packages
- AZZ-RBAC groups

* * *

## Process

- campaign created
- reviewers:

    - workload owners
- outcomes:

    - approve / revoke

* * *

## Enforcement

- revoke → remove assignment

* * *

# Logging / Audit / Monitoring

## Log Sources

| Source | Logs |
| --- | --- |
| Entra ID | Audit logs |
| Entra ID Governance | Entitlement logs |
| Entra Sign-in | Auth logs |
| SailPoint | workflow logs |

* * *

## Flow

- Entra → Log Analytics
- Log Analytics → Event Hub
- Event Hub → QRadar

* * *

## Monitoring

- failed provisioning
- failed approvals
- API errors
- PIM assignment failures

# External Collaboration and Connected Organisation Configuration

## 14.1 Overview

This section defines the configuration of **Connected Organisations in Microsoft Entra ID Governance** and the associated **external collaboration controls** used to securely onboard and govern B2B users.

The design ensures that:

- Only approved partner organisations can request access via **Access Packages**
- External identities are governed through **policy-driven access control**
- Access is restricted using **RBAC, PIM, Conditional Access, and Cross-Tenant Access policies**

* * *

## 14.2 Connected Organisation Configuration (Entra ID Governance)

### 14.2.1 Purpose

Connected Organisations are used to:

- Represent **trusted external partner tenants**
- Restrict Access Package visibility to specific partners
- Enable controlled B2B onboarding via Entitlement Management

* * *

### 14.2.2 Configuration Steps

The following configuration must be implemented in Entra ID:

1. Navigate to:  
**Entra ID → Identity Governance → Entitlement Management → Connected Organisations**
2. Create a new Connected Organisation:

    - **Name:** `<PartnerName>` (e.g. Globant)
    - **Description:** External partner organisation for B2B access
3. Add external directory:

    - Provide **Tenant ID** or domain (e.g. globant.com)
    - Validate domain ownership
4. Configure external users:

    - Allow users from this organisation to request access
    - Restrict to specific domains if required

* * *

### 14.2.3 Design Standard

| Setting | Value |
| --- | --- |
| Connected Organisation Name | `<PartnerName>` |
| Domain | Partner domain |
| Scope | B2B users only |
| Usage | Access Package policy scoping |

* * *

### 14.2.4 Integration with Access Packages

- Connected Organisations are referenced in:

    - **External Access Package policies**
- Only users from the configured partner tenant:

    - Can see the Access Package
    - Can submit access requests

* * *

## 14.3 Cross-Tenant Access Configuration

### 14.3.1 Overview

Cross-Tenant Access settings define how authentication and trust are established between AIB and partner tenants.

* * *

### 14.3.2 Configuration

Configured under:  
**Entra ID → External Identities → Cross-Tenant Access Settings**

For each partner:

| Setting | Configuration |
| --- | --- |
| Inbound Access | Allow B2B collaboration |
| Outbound Access | Restrict to required apps |
| Trust Settings | Trust MFA and device claims (if applicable) |

* * *

### 14.3.3 Design Principles

- Authentication occurs in **partner tenant**
- Authorisation occurs in **AIB tenant**
- Trust is selectively enabled per partner

* * *

## 14.4 B2B Group Model

### 14.4.1 Overview

All B2B users are assigned to **partner-specific Entra ID security groups**.

* * *

### 14.4.2 Naming Convention

| Object | Format |
| --- | --- |
| B2B Group | AZZ-RBAC-B2B-&lt;Partner&gt; |

Example:

- AZZ-RBAC-B2B-Globant

* * *

### 14.4.3 Usage

These groups are used for:

- Conditional Access targeting
- Access scoping
- Partner segmentation

* * *

## 14.5 Conditional Access Configuration

### 14.5.1 Overview

Conditional Access policies enforce security controls for all B2B users.

* * *

### 14.5.2 Policy Naming

| Policy | Format |
| --- | --- |
| Conditional Access | B2B-&lt;Partner&gt;-Controls |

* * *

### 14.5.3 Configuration

| Setting | Value |
| --- | --- |
| Users | B2B Group (AZZ-RBAC-B2B-&lt;Partner&gt;) |
| Target Resources | All cloud apps |
| Grant Controls | Require MFA |
| Additional Controls | Require compliant device |

* * *

### 14.5.4 Enforcement

- MFA must be satisfied via:

    - Partner tenant OR AIB policy
- Device compliance validated via:

    - Partner tenant (if trusted)

* * *

## 14.6 Access Model for B2B Users

### 14.6.1 Authentication

- User authenticates against **home tenant**
- Token validated by AIB tenant

* * *

### 14.6.2 Authorisation

- Access is granted via:

    - **Azure RBAC groups**
    - **Access Packages**
- Privileged access controlled via:

    - **PIM (eligible assignments only)**

* * *

### 14.6.3 Restrictions

- B2B users:

    - Cannot be assigned **Entra ID built-in roles**
    - Cannot be assigned **Tier-0 / Tier-1 production RBAC roles**

* * *

## 14.7 Governance and Compliance Controls

### 14.7.1 Access Reviews

- Quarterly certification campaigns:

    - B2B users
    - Access Packages
    - RBAC groups

* * *

### 14.7.2 Ownership Model

| Role | Responsibility |
| --- | --- |
| Partner | JML lifecycle, MFA, device compliance |
| AIB | Access control, RBAC, PIM, certification |

* * *

### 14.7.3 Enforcement Controls

- No direct RBAC assignment
- PIM eligible access only
- Access via Access Packages only

* * *

## 14.8 Responsibilities

### Partner Responsibilities

- Manage Joiner/Mover/Leaver lifecycle
- Enforce MFA and device compliance

* * *

### AIB Responsibilities

- Manage RBAC groups and PIM
- Manage Access Packages
- Perform quarterly access reviews
- Ensure least privilege enforcement