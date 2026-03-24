Below is the **paste-ready redline pack** in the **same IAM HLD section order**.

I have reflected your latest direction that:

- **Platform subscriptions remain single/stretched** for Connectivity, Identity and Management.
- **Sweden-specific platform resources** are deployed into **SDC resource groups inside those same subscriptions**.
- **New dedicated SDC workload subscriptions** are created for the in-scope workloads.
- **Deployment SPs** for SDC workloads also need controlled access to shared platform services through the agreed RBAC groups.

* * *

## Solution Overview

**Add/replace with:**

In AIB’s Enterprise Landing Zone (ELZ) design, identity is the foundation for securing access to workloads, data, and services. This IAM design is extended to support the Multi-Region architecture in Sweden Central (SDC), while continuing to use AIB’s existing central Microsoft Entra ID tenant and enterprise identity tooling. The Multi-Region pattern aligns to the agreed hybrid model, where shared platform services remain within the existing Connectivity, Identity and Management subscriptions, while in-scope Mobile 4 workload environments are provisioned in new dedicated regional subscriptions in SDC.

For stretched platform services, Sweden Central resources will be deployed into dedicated Sweden-specific resource groups within the existing platform subscriptions, rather than into separate platform subscriptions. This preserves the existing subscription model while introducing clear regional separation for deployed resources, operations and naming. Resource groups for regional platform resources will follow the agreed convention `rg-xxx-yyy-zzz-<region>001`, where `xxx` identifies resource type, `yyy` identifies service, `zzz` identifies environment such as PRE or PRD, and `<region>` identifies the Azure region using `SDC` or `NEU`.

* * *

## Business Requirements Analysis

**Add the following points:**

- The IAM design must support Sweden Central (SDC) as the secondary Azure region for the Multi-Region solution.
- Platform services for Connectivity, Identity and Management must continue to use the existing single subscription model across both NEU and SDC.
- Sweden-specific platform resources deployed into those stretched subscriptions must be segregated into region-specific resource groups using the agreed naming convention.
- New dedicated regional subscriptions must be provisioned for in-scope Mobile 4 workload environments in SDC.
- Existing platform RBAC groups must continue to be used for platform subscriptions, while new RBAC groups are created for new SDC workload subscriptions and workload resources where required.
- SP-Identity will continue to manage Entra groups and subscription creation.
- New deployment Service Principals will be created for SDC regional workload subscriptions and must be able to integrate with shared Hub networking, Private DNS and monitoring services using approved RBAC groups.

* * *

## Scope and Assumptions

**Add the following assumptions:**

- Microsoft Entra ID remains a single global identity platform for both North Europe and Sweden Central hosted services.
- The existing platform subscriptions for Connectivity, Identity and Management remain in place and are stretched across both NEU and SDC.
- New SDC platform resources deployed into stretched platform subscriptions are separated using dedicated Sweden-specific resource groups rather than new platform subscriptions.
- Resource groups for regional platform resources follow the naming convention `rg-xxx-yyy-zzz-<region>001`, where the region identifier is `SDC` for Sweden Central and `NEU` for North Europe.
- New dedicated subscriptions are created for the in-scope Mobile 4 workload environments in the second region.
- SP-Identity continues to manage Entra groups and subscription creation as part of the existing operating model.
- New deployment Service Principals are required for Sweden Central workload subscriptions and will also require controlled access to selected shared platform services hosted in stretched platform subscriptions.

* * *

## Subscription Model

### Management Group Hierarchy

**Add/replace with:**

The management group hierarchy remains unchanged at the top level. Platform services continue to be governed through the existing platform structure under `mg-platform`, with `sub-connectivity`, `sub-identity`, and `sub-management` retained as the single shared subscriptions for both regions. In-scope Mobile 4 workloads in Sweden Central will be provisioned in new dedicated subscriptions under the existing landing zone and value stream management group structure.

* * *

## Subscription Model

### Platform Subscriptions

**Replace with:**

The existing platform subscription model is retained for Multi-Region. AIB will maintain single platform subscriptions for Connectivity, Identity and Management, and these subscriptions will be stretched across both North Europe (NEU) and Sweden Central (SDC). This aligns to the agreed hybrid design for Multi-Region, where shared Hub services remain centrally governed while workload environments in the second region are isolated into dedicated subscriptions.

New platform resources required in Sweden Central will not be deployed into separate platform subscriptions. Instead, they will be deployed into dedicated Sweden-specific resource groups within the existing stretched platform subscriptions. This enables reuse of the existing platform subscription model, existing RBAC constructs and existing automation patterns, while still providing clear regional separation and operational traceability.

Resource groups for these platform resources will use the naming convention `rg-xxx-yyy-zzz-<region>001`, with `SDC` used for Sweden Central and `NEU` used for North Europe. This convention will be used consistently across the Connectivity, Identity and Management subscriptions for regional resource placement. 

**Update the bullets to:**

- **Connectivity Subscription – sub-connectivity**  
Central hub networking services supporting both NEU and SDC. Sweden Central platform network resources are deployed into SDC-specific resource groups within the existing subscription.
- **Identity Subscription – sub-identity**  
Core identity platform services supporting both NEU and SDC. Sweden Central identity resources such as regional Key Vault, Private Endpoints and related components are deployed into SDC-specific resource groups within the existing subscription.
- **Management Subscription – sub-management**  
Centralised monitoring, logging and automation services supporting both NEU and SDC. Sweden Central management resources are deployed into SDC-specific resource groups within the existing subscription. A dedicated SDC Log Analytics Workspace and Event Hub are deployed as part of the second region monitoring pattern.

* * *

## Subscription Model

### Landing Zone Subscriptions

**Replace with:**

In contrast to the stretched platform subscription model, in-scope Mobile 4 workload environments in Sweden Central will be provisioned in new dedicated regional subscriptions. These new subscriptions sit under the existing in-scope management group hierarchy and use new regional RBAC groups and deployment identities aligned to the Sweden Central region code `SDC`.

* * *

## IAM and RBAC Model

### Administrative RBAC

**Add the following paragraph:**

The overall RBAC operating model remains unchanged for Multi-Region. ELZ Admins, Platform Admins and Service Admins continue to operate under the same least-privilege principles. For the stretched platform subscriptions, existing RBAC groups remain in place and continue to govern access at subscription scope. Regional separation for platform resources in Sweden Central is achieved through the use of dedicated SDC resource groups, supported by clear naming standards and scoped access where required.

For Multi-Region, administrative access for deployment automation is split between dedicated workload permissions and controlled shared-platform permissions. New Sweden Central deployment Service Principals are used for deployment into the new SDC regional workload subscriptions. Where those deployments need to interact with shared platform services hosted in the stretched Connectivity, Identity and Management subscriptions, access is granted through approved platform RBAC groups rather than through broad direct role assignment. This supports least privilege while allowing deployment pipelines to integrate with shared Hub networking, Private DNS and monitoring services across both NEU and SDC.

* * *

## IAM and RBAC Model

### Subscription-Level Groups (Automated)

**Add/replace with:**

Subscription-level RBAC groups remain unchanged for the existing platform subscriptions. The existing automated groups for `sub-connectivity`, `sub-identity`, and `sub-management` continue to be used, as no new platform subscriptions are being created for Sweden Central.

New automated subscription-level RBAC groups will be created only for the new dedicated Sweden Central workload subscriptions, using the existing subscription deployment automation pattern.

* * *

## IAM and RBAC Model

### Service-Level Groups (Manual Process)

**Add/replace with:**

Service-level RBAC group design is extended for Multi-Region by continuing to use the existing naming convention with the addition of the Sweden Central region identifier `SDC`. Existing NEU service-level RBAC groups remain unchanged. New service-level RBAC groups will be created for services hosted in the new SDC workload subscriptions and, where required, for region-specific administration of services deployed within SDC resource groups in the stretched platform subscriptions.

This is particularly relevant for regional platform services such as Hub connectivity dependencies, Private DNS integration and monitoring components that are hosted in the single shared platform subscriptions but operationally belong to the SDC deployment. The region element in the RBAC naming standard provides the required distinction between NEU and SDC administrative scope.

* * *

## Workload Identities

### Service Principals

### Deployment Service Principals

**Replace the current bullets with:**

- **Purpose:** Each value stream has dedicated Service Principals to run deployment pipelines. For Multi-Region, additional deployment Service Principals will be created for Sweden Central regional workload deployments into the new SDC subscriptions.
- **Naming:** Deployment Service Principals follow a consistent naming convention. For regional workload deployment, the naming should distinguish the value stream and region, for example `AIB-SP-Deployment-<VALUESTREAM>-<REGION>` or equivalent agreed standard. This extends the existing IAM HLD convention for deployment Service Principals.
- **Permissions:** Deployment Service Principals are scoped to the relevant workload subscription and assigned only the permissions required for deployment. For SDC regional workload subscriptions, this includes workload deployment permissions within the target subscription together with controlled access to shared platform resources in the stretched platform subscriptions where integration is required.
- **Shared Platform Access:**Deployment Service Principals are added to approved platform RBAC groups to support required integration with stretched platform resources:
    - `AZZ-RBAC-MG-CONNECTIVITY-NetContributor` to allow creation of VNet links to the Hub VNet.
    - `AZZ-RBAC-MG-IDENTITY-PrivateDNSContributor` to allow management activities required for Private DNS integration used by private endpoints.
    - `AZZ-RBAC-MG-MANAGEMENT-LogContributor` to allow creation of diagnostic settings to send logs to the central Log Analytics Workspace(s).
- **SDC Logging Update:** The existing `AZZ-RBAC-MG-MANAGEMENT-LogContributor` group will also be assigned over the Resource Group containing the SDC Log Analytics Workspace, so SDC deployment Service Principals can send diagnostics to the Sweden Central workspace. A separate SDC-specific Log Contributor group is not required at this stage.

* * *

## Workload Identities

### Security & Governance Controls

**Add the following bullets:**

- RBAC: All non-human identities are mapped into the RBAC model following least-privilege principles. This includes new Sweden Central deployment Service Principals.
- Access to stretched platform subscriptions must be granted through approved platform RBAC groups only, with permissions limited to the specific shared services required for deployment integration.
- Where deployment Service Principals need to configure diagnostics for regional resources, this is done using the approved Management Log Contributor group scoped to the relevant Log Analytics Workspace Resource Group.
- Access Reviews: Reviews of Service Principals must include both workload subscription permissions and shared platform group memberships.

* * *

## Workload Identities

### Workload Identity Management

**Replace the “Deployment Service Principal” row with:**

| Identity Type | Naming Convention | Example | Provisioning Method | Responsible Team | Exceptions |
| --- | --- | --- | --- | --- | --- |
| Deployment Service Principal | `AIB-SP-Deployment-<VALUESTREAM>-<REGION>` | `AIB-SP-Deployment-PES-SDC` | Manual via Change Request (CR) | Identity Management Team | Used for workload deployment into regional subscriptions. May also be assigned membership of approved platform RBAC groups for Hub VNet linking, Private DNS integration and diagnostic settings to Log Analytics Workspaces in shared platform subscriptions. |

This extends the current IAM HLD pattern where deployment SPs are manually provisioned and managed by the Identity Management Team.

* * *

## Identity Governance

### Access Reviews & Certification

**Add the following bullets:**

- New SDC subscription-level and service-level AZZ-RBAC groups are included in the same quarterly review process.
- New SDC deployment Service Principals are included in manual workload identity reviews.
- Review scope is extended to cover both workload subscription permissions and platform RBAC group memberships used for shared service integration.

* * *

## Monitoring & Logging

### Log Collection & Storage

**Replace the “Storage and Access” bullets with:**

- All resource level logs are consolidated into Log Analytics Workspaces.
- Existing NEU logging remains in place using `logana-mgmt-neu-001`.
- A dedicated Sweden Central Log Analytics Workspace will be deployed to support SDC regional resources.
- Logs from SDC resources will be sent to the SDC workspace, with onward integration to the established security monitoring pattern.
- Logs continue to be ingested into the AIB SIEM tool QRadar via Event Hub for long-term storage.
- Deployment Service Principals require the ability to create diagnostic settings on deployed resources so that logs are sent to the correct regional workspace.

* * *

## Monitoring & Logging

### Entra ID Diagnostic Settings

**Add the following note under this section:**

For Multi-Region, the Management subscription remains stretched across NEU and SDC, with dedicated monitoring resources also deployed in Sweden Central. Where deployment automation configures diagnostic settings for SDC resources, the deployment Service Principals will use the existing approved Management Log Contributor group, which is additionally assigned to the Resource Group containing the SDC Log Analytics Workspace. This keeps the access model consistent across both regions and avoids creating an unnecessary duplicate RBAC group.

* * *

## Glossary + Appendix

**Add the following entries:**

- **SDC** – Sweden Central Azure region code used in resource, subscription and RBAC naming.
- **NEU** – North Europe Azure region code used in resource and RBAC naming.
- **Platform Resource Group Naming Standard** – `rg-xxx-yyy-zzz-<region>001`
    - `xxx` = resource type
    - `yyy` = service
    - `zzz` = environment (`PRD`, `PRE`)
    - `<region>` = `NEU` or `SDC`
    - `001` = incremental number

One point to keep in mind before final sign-off: the Multi-Region HLD says the second region design delivers **Lab, PRE and PRD**, whereas your current IAM update instruction is to reflect **PRE and PRD** for the new workload subscriptions.