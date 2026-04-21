# Entra ID Governance Access Package Naming Standard

## Purpose

Define a simple and practical naming standard for **Entra ID Governance Access Packages** and related components, with the main focus on:

- a clear **end-user experience in My Access**
- simple **policy selection** where multiple policies exist
- consistent **administration and governance**
- easier **SailPoint aggregation and entitlement search**

This is intended to be a short working document for discussion and agreement.

* * *

## Scope

This standard covers:

- Catalogs
- Access Packages
- Access Package Policies
- Connected Organisations

### Phase 1 assumptions

- Primary resource type is **Entra ID Security Groups**
- Access Packages mainly represent **Azure RBAC / privileged access bundles**
- PIM-eligible access is in scope
- Access Packages will be **aggregated into SailPoint as entitlements**

* * *

## Design Principles

1. **User-friendly first**  
Access Package names must be understandable to requestors in **My Access**.
2. **Operationally usable**  
Names must also support administration, governance, and integration with **SailPoint**.
3. **Clear trust boundary**  
Internal, external, and shared scenarios should be distinguishable through catalog and policy design.
4. **Avoid unnecessary technical detail**  
Users should not need to understand backend Entra group names.
5. **Support growth**  
The naming model should scale across workloads, environments, partners, and future access scenarios.

* * *

## What End Users See

In the **My Access** portal, end users mainly see:

- **Access Package Name**
- **Description**
- sometimes underlying **resource names**
- when relevant, **policy choices**

Users can search by package name, description, and resources.  
Because of this, the most important end-user-facing naming decision is the **Access Package name**.

### Good examples

- AP-Azure Reader - Non-Prod
- AP-Defender for Endpoint Administrator
- AP-DevOps Pipeline Engineer
- AP-Backend Developer - Generic

### Avoid

- AP-AZZ-RBAC-AATest
- AP-INT-WLD-PLT-NWA
- names that only mirror backend group names

* * *

## Recommended Naming by Component

## 1) Catalogs

Catalogs are primarily **admin-facing**, so a more structured convention is appropriate.

### Recommended pattern

- `CAT-INT-<Workload>`
- `CAT-EXT-<Partner>`
- `CAT-SHR-<Workload>`

### Examples

- CAT-INT-AzurePlatform
- CAT-EXT-Globant
- CAT-SHR-DevOps

### Notes

- **INT** = internal users only
- **EXT** = partner / external users only
- **SHR** = shared access model for both internal and external users
- Catalog naming can carry more structure because it is less user-facing than Access Packages

* * *

## 2) Access Packages

This is the most important naming area.

### Core recommendation

All Access Packages should use the prefix:

`AP-`

This is recommended because Access Packages will be aggregated into **SailPoint** as entitlements, and the `AP-` prefix will make them easier to identify and search for in SailPoint.

### Why `AP-` is recommended

- distinguishes Access Packages from other entitlement types in SailPoint
- improves searchability and reporting
- creates a simple and consistent convention
- still allows the rest of the name to remain user-friendly in My Access

### Recommended pattern

`AP-<Friendly Package Name>`

### Recommended style

After `AP-`, use a **business-readable name** that makes sense to end users.

### Good examples

- AP-Azure Reader - Non-Prod
- AP-Azure Network Admin - Prod
- AP-Defender for Endpoint Administrator
- AP-Backend Developer - Generic
- AP-Tech Lead Cards - SQL
- AP-EDB Lead
- AP-Pre-Prod Generic

### Guidance

- Keep `AP-` as the only mandatory prefix
- Keep the rest of the name readable and searchable
- Do not expose backend group names in the title
- Include partner names only where the package is genuinely partner-specific
- Include environment in the package name where it materially helps the user distinguish the access being requested

* * *

## Access Package Naming Options

### Option A - Friendly names with `AP-` prefix

**Pattern**

- `AP-<Role / Access Purpose> - <Environment>`
- `AP-<Workload> - <Role> - <Environment>`

**Examples**

- AP-Azure Reader - Non-Prod
- AP-Azure Network Admin - Prod
- AP-Defender for Endpoint Administrator
- AP-DevOps - Pipeline Engineer

**Pros**

- best end-user experience
- still searchable in SailPoint because of `AP-`
- easy to read in My Access

**Cons**

- less structurally rich for admins unless supported by documentation

* * *

### Option B - Friendly names with audience or partner included only where needed

**Pattern**

- `AP-<Persona> - <Scope>`
- `AP-Partner Access - <Partner> - <Role>`

**Examples**

- AP-Backend Developer - Generic
- AP-Tech Lead Payments - SQL
- AP-Partner Access - Globant - Azure Reader

**Pros**

- simple for users
- flexible for mixed internal and external scenarios
- partner name only used when it adds meaning

**Cons**

- requires discipline to avoid inconsistent wording

* * *

### Option C - Heavier admin-coded names

**Pattern**

- `AP-INT-<Friendly Name>`
- `AP-EXT-<Partner>-<Friendly Name>`
- `AP-SHR-<Friendly Name>`

**Examples**

- AP-INT-AzureReader-NonProd
- AP-EXT-Globant-AzureReader
- AP-SHR-DevOps-PipelineEngineer

**Pros**

- more structured for administration and exports

**Cons**

- worse user experience in My Access
- more technical than needed
- less natural in SailPoint and My Access search results

### Recommendation

Use **Option A or B**.  
Avoid Option C unless there is a strong operational reason.

* * *

## Example Persona-Based Packages

Some grouped access packages may be used by:

- external users
- internal users
- or both through separate policies

Because of this, the package name should usually be **audience-neutral** unless the package is genuinely partner-specific.

### Recommended examples

- AP-Backend Developer - Generic
- AP-Tech Lead Cards - SQL
- AP-Tech Lead Payments - SQL
- AP-Tech Lead Everyday Banking - SQL
- AP-EDB Lead
- AP-Pre-Prod Generic

### Why this is preferred

- keeps package names clean for My Access
- works whether the package is used by internal users, external users, or both
- avoids forcing “Globant” into the title where the package may be reused

### Only use partner naming where truly required

Examples:

- AP-Partner Access - Globant - Azure Reader
- AP-Globant - Specific Support Access

* * *

## Example Mapping to Backend Groups

A single Access Package can contain multiple backend groups while keeping the package name simple.

### Example: AP-Backend Developer - Generic

Contains:

- AZZ-RBAC-PES-DEV-NEU-AKS-READER
- AZZ-RBAC-PES-TST-NEU-AKS-READER
- AZZ-RBAC-pes-tst-neu-reader
- AZZ-RBAC-pes-dev-neu-reader

### Example: AP-Tech Lead Cards - SQL

Contains:

- AZZ-RBAC-CRD-DEV-NEU-SQL-DBOwner
- AZZ-RBAC-CRD-TST-NEU-SQL-DBOwner

### Example: AP-Tech Lead Payments - SQL

Contains:

- AZZ-RBAC-PAY-DEV-NEU-SQL-DBOwner
- AZZ-RBAC-PAY-TST-NEU-SQL-DBOwner

### Example: AP-Tech Lead Everyday Banking - SQL

Contains:

- AZZ-RBAC-EDB-DEV-NEU-SQL-DBOwner
- AZZ-RBAC-EDB-TST-NEU-SQL-DBOwner

### Example: AP-EDB Lead

Contains:

- AZZ-RBAC-EDB-DEV-NEU-AKS-READER
- AZZ-RBAC-edb-dev-neu-reader
- AZZ-RBAC-EDB-PPE-NEU-AKS-READER
- AZZ-RBAC-EDB-TST-NEU-AKS-ADMIN
- AZZ-RBAC-EDB-TST-NEU-AKS-READER
- AZZ-RBAC-edb-tst-neu-reader

### Example: AP-Pre-Prod Generic

Contains:

- AZZ-RBAC-EDB-PRE-NEU-AKS-READER
- AZZ-RBAC-PES-PRE-NEU-AKS-READER
- AZZ-RBAC-pes-pre-neu-reader

* * *

## Access Package Descriptions

Descriptions are important because users can also search on them in My Access.

Descriptions should:

- explain the access purpose in plain language
- mention environment where relevant
- help distinguish similar packages

### Example descriptions

**AP-Backend Developer - Generic**  
Access to PES development and test reader groups for backend developers across value streams.

**AP-Tech Lead Cards - SQL**  
SQL DB Owner access for Cards development and test environments.

**AP-Tech Lead Payments - SQL**  
SQL DB Owner access for Payments development and test environments.

**AP-Tech Lead Everyday Banking - SQL**  
SQL DB Owner access for Everyday Banking development and test environments.

**AP-EDB Lead**  
Access to Everyday Banking development and test AKS reader roles, with additional test admin access where approved.

**AP-Pre-Prod Generic**  
Pre-production AKS reader access on an exception basis across selected value streams.

* * *

## 3) Access Package Policy Naming

Policy names should be kept **simple and meaningful** because they may be visible to end users when multiple policies are assigned to the same Access Package and the user is asked to choose one.

The name should help the user understand:

- who the policy is for
- what approval path applies

### Naming principle

Use plain business-readable names rather than coded names where possible.

### Recommended pattern

`<Audience> - <Approval Path>`

Optional:  
`<Audience> - <Approval Path> - <Qualifier>`

### Examples

- Internal Users - Auto
- Internal Users - Approval + Question
- Internal Users - 2 Stage
- External Users - Two Stage
- External Users - Two Stage + Reviews
- Finance Users - Approval + Question
- Engineering Users - Two Stage
- Partner Users - Two Stage + Reviews

### Real-world examples from the test tenant

- External Users - Two Stage + Reviews
- External Users - Two Stage
- Internal Users - 2 Stage
- Internal Users - Auto
- Internal Users - Approval + Question

### Guidance

- keep names short and easy to understand
- start with the audience
- describe the approval route in plain English
- only add a qualifier where it helps users distinguish between policies
- avoid technical or coded naming if the policy may be user-facing

### Avoid

- POL-INT-AzureReaderNonProd-A1
- POL-EXT-GlobantAzureReader-A2
- names that require users to understand internal governance codes

### Recommendation

Use **real-world policy names without codes** as the default standard.

If approval codes are needed for internal governance or reporting, keep them in documentation rather than in the visible policy name.

* * *

## Approval Code Reference

Where internal shorthand is needed in design discussions or documentation, use:

- **A0** = Auto-approved
- **A1** = Single-stage approval
- **A2** = Two-stage approval

This avoids confusion with tiered privileged access terminology.

These codes should normally stay in:

- design documents
- governance notes
- admin documentation

They should not normally be part of the visible end-user policy name.

* * *

## 4) Connected Organisations

### Recommended pattern

Use the partner name directly where possible.

### Examples

- Globant
- Avanade
- Microsoft

### Associated baseline group pattern

- `AZZ-B2B-<PartnerName>`

### Examples

- AZZ-B2B-Globant
- AZZ-B2B-Avanade

* * *

## Environment Handling

### Option 1 - Environment in the Access Package name

Examples:

- AP-Azure Reader - Prod
- AP-Azure Reader - Non-Prod

**Pros**

- clear to end users
- useful where Prod and Non-Prod approval paths differ

**Cons**

- more packages to manage

### Option 2 - Environment only in catalog/admin structure

Examples:

- Catalog: CAT-INT-AZZ-RBAC-PRD
- Package: AP-Azure Reader

**Pros**

- cleaner package names

**Cons**

- users may not know what environment they are requesting
- greater risk of confusion in My Access

### Recommendation

Include **Prod / Non-Prod / Pre-Prod / Test** in the Access Package name where it materially helps the user understand what access is being requested.

* * *

## Privileged vs Standard Access

### Option 1 - Keep privileged packages within normal internal/shared catalog model

Examples:

- CAT-INT-AzurePlatform
- AP-Azure User Access Administrator - Prod

### Option 2 - Separate privileged catalog model

Examples:

- CAT-PRV-AzurePlatform
- AP-Privileged Access - Azure User Access Administrator - Prod

### Recommendation

If privileged access has materially different governance, approvals, or reviews, a separate privileged catalog may help.

If the distinction is already clear through package naming, policy design, and descriptions, keeping privileged access within the standard internal/shared catalog model may be sufficient.

This should be agreed during workshop discussion.

* * *

## Proposed Minimum Standard

### Catalogs

- `CAT-INT-<Workload>`
- `CAT-EXT-<Partner>`
- `CAT-SHR-<Workload>`

### Access Packages

- mandatory prefix: `AP-`
- use friendly business-readable names after the prefix
- examples:
    - AP-Azure Reader - Non-Prod
    - AP-Backend Developer - Generic
    - AP-Tech Lead Cards - SQL
    - AP-EDB Lead

### Policies

- use simple real-world names without codes
- examples:
    - Internal Users - Auto
    - Internal Users - Approval + Question
    - External Users - Two Stage + Reviews

### Connected Organisations

- use partner name directly
- example:
    - Globant

* * *

## Discussion Points for Workshop

1. Should privileged access have its own catalog type, or stay under internal/shared catalogs?
2. Should Prod / Non-Prod always appear in Access Package names?
3. Should any audience code beyond `AP-` be visible in package names?
4. Should package names reflect business role, Azure role, or both?
5. When is a partner name genuinely needed in the package title?
6. Do we want one shared package with separate internal/external policies, or duplicate packages by audience?

* * *

## Final Recommendation

Adopt a **simple two-part model**:

### For Access Packages

Use:

- **`AP-` prefix**
- followed by a **friendly business-readable name**

This supports:

- better **SailPoint searchability**
- better **My Access usability**
- easier mapping between governance and entitlement management

### For Policies

Use:

- **plain English policy names**
- focused on **audience + approval path**

This supports:

- better user understanding where multiple policies are shown
- simpler administration
- less confusion than coded names

### Overall

The best balance is:

- **structured names for catalogs**
- **`AP-` + friendly names for Access Packages**
- **plain-English names for policies**
- **technical detail kept in backend groups, descriptions, and supporting documentation rather than visible titles**

This gives the cleanest model for:

- end users in **My Access**
- administrators in **Entra ID Governance**
- entitlement aggregation and search in **SailPoint**