Here is the cleanest way to approach the IAM HLD update while keeping the **existing IAM HLD structure intact**:

1. The **biggest changes** belong in **Solution Overview**, **Scope and Assumptions**, **Subscription Model**, **IAM and RBAC Model**, **Workload Identities**, and **Monitoring & Logging**.
2. The IAM HLD should be aligned to the **hybrid multi-region model** already described in the Multi-Region HLD: **platform subscriptions remain stretched/single across NEU and SDC**, while **M4 workload subscriptions are new dedicated subscriptions in SDC**.
3. Your specific IAM updates should explicitly reflect: **existing platform RBAC retained**, **new SDC workload RBAC groups created**, **SP-Identity continues managing Entra groups/subscription creation**, and **new deployment SPs are introduced for SDC workload subscriptions**.
4. One point needs reconciling before final issue: the Multi-Region HLD says **Lab, PRE and PRD** in SDC, but your latest direction only mentions **PRE and PRD** workload subscriptions. I would reflect your latest instruction in the IAM HLD draft, but flag this for consistency before sign-off.

I only had the **IAM HLD** and **Multi-Region HLD** in this chat. I did not have the **Network HLD**, so I have not copied its exact formatting approach. I have written the updates below as **paste-ready green-font insertions/replacements** you can apply section by section.

* * *

## 1) Document Summary / Links / Version

### What to update

Add the Multi-Region HLD as a related document and update version history to reflect the multi-region IAM amendment. The IAM HLD already references related platform documents, so this is a straightforward alignment change. 

### Suggested update

**Add under “Links - provide links to relevant documents”**

- AIB Cloud Multi-Region - HLD
- AIB Multi Region - RAID Log
- HLD - Azure Enterprise Landing Zone

**Add to Version table**

- *Reason for change:* Updated to reflect Multi-Region design for Sweden Central (SDC), including subscription model, RBAC model and workload identity updates.

* * *

## 2) Solution Overview

### What to update

This section should now explain that IAM supports the **second region (Sweden Central / SDC)**, while still using the **same central Entra tenant** and the same core enterprise tooling. The Multi-Region HLD is clear that the target pattern is **warm standby DR**, with an always-on hub and a hybrid subscription model. The IAM HLD already positions identity as foundational, so you only need to extend that narrative to multi-region.  

### Suggested green text

> 
> This design is extended to support AIB’s Multi-Region architecture, with Sweden Central (SDC) introduced as the secondary Azure region for Mobile 4 disaster recovery and resilience. Identity continues to be delivered from AIB’s existing central Microsoft Entra ID tenant and existing enterprise identity tooling, ensuring a consistent authentication, authorisation and governance model across both North Europe (NEU) and Sweden Central (SDC).
> 
> The IAM design aligns to the agreed hybrid subscription approach for Multi-Region: platform services for Identity, Connectivity and Management continue to operate using the existing platform subscriptions, while new region-specific workload subscriptions are introduced in SDC for in-scope Mobile 4 workloads. This approach preserves centralised control for platform services while providing stronger isolation for regional workload deployments.
> 
> Existing identity controls including federation, MFA, CyberArk, SailPoint and Entra PIM remain in place and apply consistently across both regions.

* * *

## 3) Business Requirements Analysis

### What to update

Add explicit multi-region identity requirements. Your current IAM HLD business requirements are high level; this is the right place to introduce the new design drivers without going too deep into implementation. 

### Suggested green bullets

Add the following requirements:

1. The IAM design must support the introduction of Sweden Central (SDC) as a secondary Azure region for Mobile 4 workloads.
2. Platform services for Identity, Connectivity and Management must continue to use the existing platform subscription model.
3. Region-specific Mobile 4 workload subscriptions must support independent RBAC and workload deployment controls in SDC.
4. Existing platform RBAC groups must continue to govern platform subscriptions, while new RBAC groups must be created for SDC-specific workload subscriptions and services.
5. SP-Identity must continue to manage Entra groups and subscription creation, with additional service principals introduced for region-specific workload deployments where required.

* * *

## 4) Scope and Assumptions

### What to update

This is where you lock in the identity assumptions that underpin the multi-region model. The Multi-Region HLD already states that Entra remains central/global and that the platform subscriptions are stretched. 

### Suggested green bullets

Add:  
7. Microsoft Entra ID remains a single global identity platform for both NEU and SDC regions.  
8. Existing platform subscriptions for Identity, Connectivity and Management remain in place and are used across both regions.  
9. New dedicated subscriptions will be provisioned in SDC for in-scope Mobile 4 workloads under the existing in-scope management group structure.  
10. Existing IAM tooling and automation patterns will be extended to support SDC rather than replaced.  
11. The Azure region code for Sweden Central in IAM naming standards is **SDC**.  
12. Updated diagrams will be added in a later revision; this revision updates textual design content only.

### Suggested note

You may also want to add a brief note:

> 
> *Note: The Multi-Region HLD references Lab, Pre-Prod and Prod in SDC. This IAM update currently reflects the agreed scope provided for Pre-Prod and Prod regional workload subscriptions and should be reconciled before final approval.* 

* * *

## 5) Identity Synchronisation

### What to update

Only a light-touch update is needed here. The identity sync model does **not** materially change because of multi-region. The Multi-Region HLD explicitly says Entra is still the central tenant. 

### Suggested green text

> 
> The introduction of the Sweden Central region does not change AIB’s core identity synchronisation model. AIB-owned identities continue to be synchronised from on-premises Active Directory into the existing Microsoft Entra ID tenant, which remains the authoritative cloud identity platform for both North Europe and Sweden Central hosted services.
> 
> No additional Entra tenant or regional identity store is introduced as part of the Multi-Region design.

You do **not** need to restructure the Standard User Accounts / Privileged User Accounts subsections unless you want to add one line under each saying the same identities are used across NEU and SDC.

* * *

## 6) Subscription Model

This is the **main section** to update. The existing IAM HLD currently describes the original ELZ model with platform subscriptions and value stream subscriptions in NEU. This now needs to reflect the hybrid NEU/SDC design.  

### 6a) Management Group Hierarchy

### Suggested green text

> 
> The management group hierarchy remains unchanged at the top level, with platform and landing zone segregation retained under the existing AIB tenant root structure. For Multi-Region, platform subscriptions remain under the existing platform hierarchy, while new region-specific workload subscriptions are introduced beneath the existing in-scope Mobile 4 workload management groups.
> 
> For in-scope Mobile 4 workloads, Sweden Central subscriptions are added as dedicated regional subscriptions for Pre-Production and Production environments, using the SDC region code in subscription naming.

### Suggested update to bullets

Keep the existing bullets, then add something like:

- For in-scope Mobile 4 workload management groups, additional Sweden Central subscriptions will be introduced, for example:
    - Pre-Production: `sub-xxx-pre-sdc-001`
    - Production: `sub-xxx-prd-sdc-001`

If you decide to align fully to the Multi-Region HLD later, add:

- Lab: `sub-xxx-lab-sdc-001`

* * *

### 6b) Platform Subscriptions

### Suggested replacement / extension

> 
> The existing platform subscription model remains in place for Multi-Region. AIB will maintain single platform subscriptions for Identity, Connectivity and Management, with those subscriptions supporting resources deployed in both NEU and SDC. This aligns with the agreed hybrid model in the Multi-Region HLD, where shared platform services are stretched across both regions to simplify management, reuse existing automation, and maintain centralised governance. 

Then update the three bullets:

- **Connectivity Subscription - sub-connectivity**  
Central hub networking services supporting both NEU and SDC regions.
- **Identity Subscription - sub-identity**  
Core identity-related platform services supporting both regions, including identity platform resources and global/shared identity dependencies.
- **Management Subscription - sub-management**  
Centralised monitoring, logging and automation services extended to support both NEU and SDC.

* * *

### 6c) Landing Zone Subscriptions

### Suggested replacement / extension

> 
> For Multi-Region, new dedicated workload subscriptions will be introduced in Sweden Central for in-scope Mobile 4 workloads. Unlike the platform subscriptions, these workload subscriptions are region-specific in order to provide improved isolation, clearer access control boundaries, and distinct operational governance for the secondary region. 

Then add bullets:

- Existing NEU workload subscriptions remain unchanged.
- New SDC workload subscriptions are created only for approved in-scope Mobile 4 environments.
- For this IAM design update, the new SDC workload subscriptions are:
    - Pre-Production
    - Production

* * *

## 7) IAM and RBAC Model

This is the second major section to update. The current HLD already separates **Administrative RBAC**, **Subscription-Level Groups**, and **Service-Level Groups**, which works well for the multi-region changes. 

### 7a) Administrative RBAC

### Suggested green text

> 
> The overall RBAC operating model remains unchanged for Multi-Region. ELZ Admins, Platform Admins and Service Admins continue to operate under the existing least-privilege model.
> 
> Platform administrative access for the single Identity, Connectivity and Management subscriptions will continue to use the existing RBAC groups and operating model.
> 
> Administrative access to new Sweden Central workload subscriptions will be governed using dedicated new RBAC groups aligned to the relevant regional subscription and service scope.

* * *

### 7b) Subscription-Level Groups (Automated)

### What to update

The existing IAM HLD says these are created automatically during subscription deployment and uses `AZZ-RBAC-<subscription>-Owner/Contributor/Reader`. Keep that, but distinguish between platform subscriptions and new SDC workload subscriptions. 

### Suggested green text

> 
> For platform subscriptions, the existing automated subscription-level RBAC groups remain in place and continue to be used. No new parallel platform subscription RBAC model is introduced for SDC.
> 
> For each new SDC regional workload subscription, new automated subscription-level RBAC groups will be created as part of the subscription deployment process and assigned to Azure built-in roles at subscription scope.

### Suggested bullet addition

- Existing platform subscription groups remain unchanged for:
    - `sub-connectivity`
    - `sub-identity`
    - `sub-management`
- New groups will be created for each dedicated SDC workload subscription:
    - `AZZ-RBAC-<subscription>-Owner`
    - `AZZ-RBAC-<subscription>-Contributor`
    - `AZZ-RBAC-<subscription>-Reader`

* * *

### 7c) Service-Level Groups (Manual Process)

### What to update

This is where you bring in the new region code explicitly. The IAM HLD already defines the naming pattern with `<REGION>`, so SDC slots naturally into the existing structure. 

### Suggested green text

> 
> Service-level RBAC group design is extended for Multi-Region by using the Sweden Central region code **SDC** within the existing naming convention. Existing service-level groups for NEU platform and workload resources remain unchanged. New service-level RBAC groups will be created for resources hosted in dedicated SDC workload subscriptions.

### Suggested examples

- `AZZ-RBAC-PES-PRE-SDC-AKS-Admin`
- `AZZ-RBAC-PES-PRD-SDC-AKS-Reader`
- `AZZ-RBAC-PES-PRD-SDC-KV-SecretsOfficer`

That keeps your current pattern intact and simply extends it.

* * *

## 8) Privileged Access Management

### What to update

Minimal change. The PAM/PIM control model does not change; it just applies to the new SDC scopes too. 

### Suggested green text

> 
> The privileged access model remains unchanged for Multi-Region. CyberArk, PingID and Entra PIM continue to govern privileged access across Azure, including access to new Sweden Central regional subscriptions and resources.
> 
> Any privileged access to SDC production workload subscriptions will be assigned via the appropriate AZZ-RBAC groups and activated through the same PIM and CyberArk controls already defined for production access.

You do not need to rewrite the whole Tier 0 / Tier 1 model.

* * *

## 9) Workload Identities

This is another section that needs a meaningful update because your new points on **SP-Identity** and **new regional deployment SPs** belong here. The current IAM HLD already describes deployment SPs and managed identities, but it does not yet reflect region-specific deployment separation.  

### 9a) Service Principals

### Suggested green text

> 
> The existing workload identity model is extended for Multi-Region to support Sweden Central workload deployment and operations. SP-Identity will continue to manage Microsoft Entra groups and subscription creation as part of the established platform operating model.
> 
> In addition, new service principals will be created for region-specific workload deployments into the new Sweden Central workload subscriptions. These service principals will be scoped only to the relevant SDC subscriptions and workloads, supporting stronger separation of duties and clearer regional access boundaries.

### Suggested refinement under “Deployment Service Principals”

Replace or extend:

> 
> For NEU, the existing deployment service principal model remains in place. For new dedicated Sweden Central workload subscriptions, new deployment service principals will be introduced for region-specific deployments.

### Suggested naming approach

Your current HLD uses `AIB-SP-Deployment-XXX`.  
For SDC, I would update the naming convention text to:

- `AIB-SP-Deployment-<VALUESTREAM>-<ENV>-<REGION>`

Examples:

- `AIB-SP-Deployment-PES-PRE-SDC`
- `AIB-SP-Deployment-PES-PRD-SDC`

That is more explicit and avoids ambiguity between NEU and SDC.

* * *

### 9b) Managed Identities

### Suggested green text

> 
> Managed Identity design remains consistent across both regions. Where User-Assigned Managed Identities are created for services hosted in Sweden Central, the identity naming convention must include the SDC region code to preserve regional traceability.

Example:

- `manid-aks-pes-prd-sdc-001`

* * *

### 9c) Workload Identities & Conditional Access / Security & Governance Controls

### Suggested green text

> 
> Security and governance controls for workload identities remain unchanged in principle and will apply equally to Sweden Central service principals and managed identities. New regional deployment service principals must be reviewed, permissioned and monitored in line with the same least-privilege and manual governance controls already defined for non-human identities.

* * *

## 10) Identity Governance

### What to update

Only moderate changes are needed. The lifecycle model itself does not change, but governance scope expands to include new SDC RBAC groups and SDC deployment service principals.  

### 10a) Account Lifecycle Management

### Suggested green text

> 
> The introduction of SDC does not change the lifecycle source systems for staff, privileged or B2B identities. However, governance scope is extended to include additional region-specific RBAC groups and service principals created for Sweden Central subscriptions and workloads.

### 10b) Privileged Access Governance

### Suggested green text

> 
> Privileged access governance for Sweden Central follows the same CyberArk and Entra PIM control model already defined for NEU. New SDC production RBAC groups will be treated in line with existing production privileged access controls.

### 10c) Access Reviews & Certification

### Suggested green bullets

Add:

- New SDC subscription-level and service-level AZZ-RBAC groups are included in the same quarterly review process.
- New SDC deployment service principals are included in manual workload identity reviews.
- Review scope is extended to cover regional access separation between NEU and SDC resources.

* * *

## 11) Monitoring & Logging

### What to update

This section should be updated, because the current IAM HLD is still written as a purely NEU-centric logging pattern, including `logana-mgmt-neu-001`. The Multi-Region HLD says the monitoring pattern is being recreated in Sweden Central with dedicated workspace and event hub capability.  

### Suggested green text

> 
> Monitoring and logging for IAM-related activities must be extended to support the Sweden Central region. While Microsoft Entra ID remains a global service, the supporting Azure management, monitoring and alerting pattern is being extended for Multi-Region in line with the broader platform design.
> 
> Existing NEU logging integrations remain in place. Additional regional monitoring components in SDC will support observability for Sweden Central resources and ensure regional operational visibility during a North Europe failure scenario.

### Suggested bullet addition

- Existing Entra ID logging and audit requirements remain unchanged.
- SDC platform monitoring and alerting components will be aligned to the wider Multi-Region management and governance design.
- New SDC subscriptions and resources must be onboarded to the agreed monitoring, alerting and log forwarding pattern as part of deployment.

### Suggested note

Because the precise IAM diagnostic destination pattern for SDC is not fully described in the IAM HLD yet, I would avoid hardcoding final setting names here until confirmed.

* * *

## 12) Glossary + Appendix

### What to update

Add the region code.

### Suggested addition

- **SDC** – Sweden Central Azure region code used in resource, subscription and RBAC naming.

* * *

## My recommendation on update order

I would update the IAM HLD in this order:

1. **Solution Overview**
2. **Scope and Assumptions**
3. **Subscription Model**
4. **IAM and RBAC Model**
5. **Workload Identities**
6. **Identity Governance**
7. **Monitoring & Logging**
8. **Document Summary / Version / Glossary**

That sequence gets the architecture narrative right first, then the RBAC and identity-operating detail.

If you want, next I’ll turn this into a **redline-ready draft with exact replacement text under each existing IAM HLD heading**, so you can paste it straight into the document in green.