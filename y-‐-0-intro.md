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