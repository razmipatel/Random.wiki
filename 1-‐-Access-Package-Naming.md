# Entra ID Governance Access Package Naming Standard

## Purpose

Define a simple and practical naming standard for **Entra ID Governance** components, with the main focus on:

- clear **end-user experience in My Access**
- simple **policy selection** where multiple policies exist
- consistent **administration, auditability, and traceability**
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

1. **User-friendly where user-facing**  
Access Package names and any visible policy names must make sense to requestors in **My Access**.
2. **Structured where admin-facing**  
Names should support administration, governance, **audit logs**, exports, and troubleshooting.
3. **Operationally usable**  
Names should support governance workflows and **SailPoint** integration.
4. **Clear trust boundary**  
Internal, external, and shared scenarios should be distinguishable.
5. **Avoid unnecessary technical detail**  
Users should not need to understand backend Entra group names.
6. **Support growth**  
The naming model should scale across workloads, environments, partners, and future access scenarios.

* * *

## Prefix Strategy

To support traceability and easier identification in **Entra audit logs**, the following prefixes are recommended:

- **CAT-** for Catalogs
- **AP-** for Access Packages
- **POL-** for Policies

### Why this is recommended

- easier to identify object type in audit logs
- clearer filtering in exports and admin views
- better operational traceability
- improves consistency across governance components

* * *

# Recommended Naming by Component

## 1) Catalogs

Catalogs are primarily **admin-facing**, so structured naming is recommended.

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
- **EXT** = external / partner users only
- **SHR** = shared internal + external use

* * *

## 2) Access Packages

Access Packages are the most important **user-facing** objects, but they also need to work operationally in **SailPoint** and audit logs.

### Recommendation

All Access Packages should use the prefix:

`AP-`

### Why `AP-` is recommended

- makes Access Packages easy to identify in **SailPoint**
- distinguishes them from other entitlement types
- supports consistent search and reporting
- improves traceability in **Entra logs**
- still allows the rest of the name to remain business-readable

### Naming approach

Access Packages should be **role-based** where appropriate, especially where access maps naturally to a job function or delivery role.

This fits well with your examples such as:

- Tech Lead
- Backend Developer
- EDB Lead

### Recommended pattern

`AP-<Role / Persona> - <Scope or Environment>`

### Examples

- AP-Backend Developer - Generic
- AP-Tech Lead Cards - SQL
- AP-Tech Lead Payments - SQL
- AP-Tech Lead Everyday Banking - SQL
- AP-EDB Lead
- AP-Azure Reader - Non-Prod
- AP-Defender for Endpoint Administrator

### Guidance

- keep `AP-` as the only mandatory prefix
- use role-based names where possible
- include workload, environment, or scope where it helps users distinguish the access
- avoid exposing backend group names in the title
- only include partner names when the package is genuinely partner-specific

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

### Only use partner naming where required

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

Policies may be **admin-facing** but can also become **end-user visible** when multiple policies are assigned to one Access Package and the user is asked to choose one.

Because of this, there are **two valid naming options**.

* * *

### Option A - Structured policy names with codes

This option is better for:

- Entra audit logs
- admin clarity
- exports and reporting
- operational traceability

#### Recommended pattern

`POL-<Audience>-<Package or Scope>-<Approval>`

#### Approval code reference

- **A0** = Auto-approved
- **A1** = Single-stage approval
- **A2** = Two-stage approval

#### Examples

- POL-INT-AzureReaderNonProd-A1
- POL-EXT-PartnerAccess-A2
- POL-SHR-BackendDeveloperGeneric-A1
- POL-INT-TechLeadCardsSQL-A1

#### Pros

- strong admin consistency
- easier to interpret in audit logs
- better for reporting and exports
- clear structure for governance teams

#### Cons

- less friendly if visible to end users
- requires users/admins to understand the code format
- can feel too technical in My Access choice screens

* * *

### Option B - Simple real-world policy names

This option is better for:

- end-user clarity
- policy selection in My Access
- mixed audience / department-specific packages

#### Recommended pattern

`<Audience> - <Approval Path>`

Optional:  
`<Audience> - <Approval Path> - <Qualifier>`

#### Examples

- Internal Users - Auto
- Internal Users - Approval + Question
- Internal Users - 2 Stage
- External Users - Two Stage
- External Users - Two Stage + Reviews
- Finance Users - Approval + Question
- Engineering Users - Two Stage

#### Real-world examples from the test tenant

- External Users - Two Stage + Reviews
- External Users - Two Stage
- Internal Users - 2 Stage
- Internal Users - Auto
- Internal Users - Approval + Question

#### Pros

- clearer for end users
- easier to understand in policy selection screens
- works well where one Access Package has multiple audience-specific policies

#### Cons

- less structured for logs and exports
- similar names may drift over time without governance
- object type is not obvious from the visible name alone

* * *

## Policy Naming Recommendation

Both options are valid, and the choice depends on whether the policy is primarily:

- **admin/audit-facing**, or
- **end-user-facing**

### Recommended approach

- Use **Option A (coded POL- names)** where auditability, reporting, and traceability are the priority.
- Use **Option B (simple names)** where policies are likely to be presented to end users in **My Access**.

### Practical compromise

A good working position is:

- **Catalogs:** always coded
- **Access Packages:** always `AP-` plus friendly role-based name
- **Policies:** choose coded or simple naming based on whether the policy is likely to be user-facing