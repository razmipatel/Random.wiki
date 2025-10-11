<head></head>
# AIB Identity & Access Management — High-Level Design (Refactored)

> 
> **Purpose:** This version consolidates duplicate content, streamlines narrative flow, and separates reference material into appendices. Sensitive tenant information is masked or moved to Appendix A.

* * *

## Front Matter

**Document Properties**

- **IDEA/PRJ:** PRJ0022625
- **Project / Workstream:** Identity
- **Business Owner:** Frank Boylan
- **Lead Solution Architect:** Razmi Patel
- **QC Solution Architect:** *TBC*
- **ARB Step 1 Submission:** *TBC*
- **ARB Step 2 Submission:** *TBC*
- **TDA Submission:** *TBC*
- **CFDF Submission:** *TBC*

**Confidentiality**

- Internal: AIB Confidential — Do not distribute. Tenant identifiers, domains, and internal URLs are restricted to Appendix A.

**Approvals** (managed by in-document workflow)

- **ARB Approval:** *01 Jan 2025*
- **TDA Approval:** *01 Jan 2025*
- **CFDF Approval:** *01 Jan 2025*

> 
> *Do not edit approvals while status is **In-Review**; update only when status is **Approved**.*

**Version & Change Log**

| Version | Date | Author | Summary |
| --- | --- | --- | --- |
| 0.1 | 2025-01-01 | Razmi Patel | Initial Draft |
| 0.2 | 2025-10-12 | Razmi Patel | Refactored structure; consolidated identity, RBAC, B2B; moved references to appendices |

**Contributors**

- Frank Boylan — Identity Architect
- Additional reviewers: Security, Operations, Enterprise Architecture (TBC)

* * *

## 1. Executive Summary

**Context.** In the Enterprise Landing Zone (ELZ), identity is foundational to securing workloads, data, and services. This HLD integrates enterprise platforms (Ping, CyberArk, SailPoint) with Microsoft Entra ID, Azure-native controls, and standardized RBAC with PIM.

**Target State (at a glance).**

- Two Entra tenants (Prod/Lab); federation via ADFS/PingFederate; PingID for MFA.
- Standard (staff) vs Privileged (AZZ) accounts with CyberArk PAM and PIM JIT.
- Non-human identities (Service Principals, Managed Identities) governed with least privilege; Workload ID Conditional Access for selected SPNs.
- B2B collaboration limited to least privilege; no Tier-0 / Prod Tier-1 roles for guests.
- Organization model: CAF-aligned Management Groups and Subscriptions; consistent baseline via IaC.
- Observability: Entra/Azure logs → Log Analytics → Event Hub → QRadar; defined retention and owners.

**Key Decisions.**

- No custom RBAC roles (compliance & simplicity).
- Group-based role assignments; no direct user-to-role bindings.
- PIM mandatory for privileged roles; CyberArk for credential governance and session control.
- Break-glass accounts: cloud-only, excluded from CA, vaulted in CyberArk.
- Service Principal access reviews to be automated via SailPoint (roadmap).

**Material Risks & Mitigations.**

- Federation dependency (ADFS): capture deprecation/modernization plan (mitigation: staged migration runbook).
- Manual SPN/MI reviews: automate via SailPoint (target within 6 months).
- B2B sprawl: quarterly reviews + CA templates and scoped groups per partner.

* * *

## 2. Solution Overview

**Reference Architecture (identity plane).**

1. **Identity Providers:** On-prem AD → Entra ID (sync via Entra Connect); Federation via ADFS/PingFederate; PingID for MFA.
2. **Privileged Access:** AZZ accounts through CyberArk PSM; PIM JIT activation; session monitoring and audit.
3. **Non-Human Identities:** SPNs and Managed Identities; secrets in Key Vault/CyberArk; Workload ID CA for selected SPNs.
4. **Collaboration:** B2B via Cross-Tenant Access + Conditional Access; device compliance required; no privileged roles.
5. **Observability:** Centralized diagnostics; export to Log Analytics and QRadar.

> 
> See **Appendix F** for diagrams (Org Model, Identity Flows, Log Routing).

* * *

## 3. Requirements, Scope, Assumptions & Constraints

**Business Requirements**

- Retain enterprise platforms: Ping, CyberArk, SailPoint.
- Cloud controls meet/exceed on-prem baseline.
- Govern human & non-human identities.
- Secure external collaboration; prevent privileged access by B2B.
- Single-pane observability across Entra and Azure.

**Scope & Assumptions**

- SailPoint extended to cloud scenarios (JML, certifications).
- CyberArk for PAM; PIM for JIT elevation.
- ADFS + PingFederate remain (transition roadmap tracked separately).
- PingID remains MFA provider.
- No current workloads require Entra Domain Services.
- Secrets in Key Vault or CyberArk per sensitivity.

* * *

## 4. Identity Architecture

### 4.1 Identity Sources & Tenants

- **Tenants:** Production and Lab (details masked; see Appendix A).
- **Synchronization:** On-prem AD → Entra ID via Entra Connect.
- **Federation & MFA:** ADFS/PingFederate; PingID MFA.
- **Break-Glass:** Cloud-only GA accounts; excluded from CA; vaulted (CyberArk).

### 4.2 Human Identities

- **Standard accounts:** Synchronized; UPN domain `aib.ie` (Lab: `aibtest.ie`); federation via ADFS; PingID MFA; JML via SAP/AD → Entra.
- **Privileged (AZZ) accounts:** Synchronized; domain `aibms.ie` (Lab: `testaib.ie`); PingFederate + PingID; CyberArk-controlled sessions; PIM JIT for admin roles.

### 4.3 Non-Human Identities

- **Service Principals (SPNs):** Deployment, pipeline/integration, cloud service SPs; least-privilege scopes; change-requested provisioning; secrets lifecycle in Key Vault/CyberArk.
- **Managed Identities (MIs):** System-assigned (resource-bound) and user-assigned (`manid-<workload>-<service>-<env>-<region>-###`); provisioned via IaC.

### 4.4 Workload ID Conditional Access (selected SPNs)

- **Policies:** `SPN_Risk_Block` (risk ≥ Medium → Block), `SPN_NonTLoc_Block` (non-trusted locations → Block).
- **Scope:** Explicit allowlist of SPNs; target = All cloud apps.

### 4.5 Identity Governance (cross-cutting)

- **JML:** Staff in SAP/AD; privileged linked to staff; exceptions documented and reviewed.
- **Certifications:** Quarterly reviews for AZZ, B2B, RBAC groups; SPN/MI reviews currently manual; automation via SailPoint (roadmap).

#### 4.6 Identity Type Control Matrix

| Identity Type | Source of Truth | Provisioning | AuthN | MFA | RBAC Path | PIM | Review Cadence | Owner |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Staff (Standard) | SAP → AD | Sync via Entra Connect | ADFS | PingID | Group-based | No | Quarterly | Identity Mgmt |
| Privileged (AZZ) | SAP → AD | Sync via Entra Connect | PingFederate | PingID | Group-based | Yes | Quarterly | PAM + SecOps |
| Break-glass | Entra ID | Manual (exception) | Entra | N/A | GA only | N/A | Quarterly | SecOps |
| SPN | Change Request | Manual + IaC refs | N/A | N/A | Least-privilege | N/A | Quarterly | Identity Mgmt |
| Managed Identity | IaC | Terraform | N/A | N/A | Least-privilege | N/A | Quarterly | Platform Eng |

> 
> Detailed naming standards and examples: **Appendix B**.

* * *

## 5. Access & Governance Model

### 5.1 RBAC Principles

- **No direct user assignments**; roles granted via `AZZ-RBAC-*` groups.
- **Least privilege**; no custom roles.
- **Management Group inheritance** for baseline; service-level groups for specific resources.

### 5.2 PIM (Privileged Identity Management)

- **JIT activation**; PingID enforced.
- **Tiering:** Tier 0 (e.g., GA/Owner), Tier 1 Prod, Tier 1 Non-Prod/Read-only with distinct durations and approvals.
- **Audit:** All activations logged; integrated with SIEM.

> 
> Configuration snapshot and durations: **Appendix D**.

### 5.3 RBAC Scope Table

| Scope | Allowed Roles | Assignment Method | PIM Policy | Notes |
| --- | --- | --- | --- | --- |
| Mgmt Group (root/landingzones) | Reader, Policy Reader | Group-based | Required for elevated roles | No Owner at MG root |
| Subscription | Owner/Contributor/Reader (baseline) | `AZZ-RBAC--{Owner | Contributor | Reader}` |
| Resource Group / Service | Built-in roles (e.g., Key Vault Secrets Officer) | `AZZ-RBAC-<VALUESTREAM>-<ENV>-<REGION>-<SERVICE>-<ROLE>` | As per role criticality | Created via change request |

> 
> Naming & examples moved to **Appendix B**.

### 5.4 External Collaboration (B2B)

- **Cross-Tenant Access + CA** per partner (e.g., Globant).
- **Policies:** Require MFA + device compliance; target = All cloud apps.
- **Restrictions:** No Entra roles or Tier-0 / Prod Tier-1 RBAC.
- **Reviews:** Quarterly; deprovision via partner JML + AIB access reviews.

> 
> Policy templates and group conventions: **Appendix E**.

* * *

## 6. Azure Organization Model

### 6.1 Management Group Hierarchy (CAF-aligned)

- `mg-aib` (ELZ root)

    - `mg-platform`

        - `mg-connectivity` → `sub-connectivity`
        - `mg-identity` → `sub-identity`
        - `mg-management` → `sub-management`
    - `mg-landingzones` (per value stream: `mg-crd`, `mg-dna`, `mg-edb`, …)

        - Subscriptions: `sbx`, `dev`, `tst`, `qat`, `pre`, `prd`

### 6.2 Subscriptions

- **Platform:** Connectivity, Identity, Management.
- **Landing Zones:** Up to six per value stream; provisioned via standard process (see Appendix A: References).

* * *

## 7. Security Controls & Policies (Summary)

- **Conditional Access:** Standard baseline for users; workload ID policies for selected SPNs.
- **Secrets:** Azure Key Vault default; CyberArk for high-sensitivity.
- **Baseline Policies:** Regulatory compliance controls for Azure RBAC; no custom roles.
- **PAM/PIM:** CyberArk PSM for sessions; PIM for role activation.

* * *

## 8. Observability (Monitoring & Logging)

### 8.1 Log Routing Overview

- **Sources:** Entra Sign-in, Audit, SPN/Manged Identity sign-ins; Azure Resource logs.
- **Pipeline:** Diagnostics → Log Analytics Workspace (`logana-mgmt-neu-001`) → Event Hub → QRadar SIEM.
- **Alerting:** Azure Monitor + QRadar correlation rules.

### 8.2 Log Routing Table

| Signal | Destination | Retention | Alerting Owner |
| --- | --- | --- | --- |
| AuditLogs / SignInLogs | Log Analytics | Per policy | SecOps |
| ServicePrincipalSignInLogs / ManagedIdentitySignInLogs | Log Analytics + Event Hub | Per policy | SecOps |
| Resource Logs (per service) | Log Analytics | Per policy | Platform Eng |

> 
> Diagnostic setting details and resource mappings: **Appendix C**.

* * *

## 9. Decision Options & Rationale (Summary)

- **RBAC:** Built-in only vs custom → Built-in for compliance simplicity.
- **Privileged Sessions:** Native + PIM vs PAM+PIM → CyberArk PSM + PIM for session control & audit.
- **Federation:** Maintain ADFS/PingFederate vs consolidate → Maintain (short term); evaluate roadmap to Entra ID native (Appendix A reference).

* * *

## 10. NFR Assessment (7 NFRs of Cloud)

| NFR | Design Element | Evidence / Reference |
| --- | --- | --- |
| Cost | Standardized RBAC & IaC-provisioned subscriptions | Subscription pipeline refs |
| Performance | N/A (control plane focus) | — |
| Resilience | Break-glass, CA exclusions, PAM | PAM controls; Appendix D |
| Security | PIM JIT, CA baselines, least privilege | Sections 4–7 |
| Observability | Centralized diagnostics & SIEM | Section 8; Appendix C |
| Automation | IaC for subs/MIs; PIM group-based | Pipelines; Appendix A |
| Workforce | Clear admin tiers; JML and reviews | Sections 4.5, 5.2 |

* * *

## 11. Risk Register (Initial)

| Risk | Impact | Likelihood | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| ADFS dependency | Auth outage risk | M | Migration plan; staged cutover | Identity Arch |
| Manual SPN/MI reviews | Excess privilege drift | M | Automate via SailPoint | Identity Mgmt |
| B2B sprawl | External access creep | M | Quarterly reviews; CA templates | SecOps |
| Break-glass misuse | Security incident | L | Vaulting + quarterly checks | SecOps |

* * *

## Glossary

*Acronyms and terms retained; see original glossary. Abbreviate on first use, rely on this section thereafter.*

* * *

## Appendices

### Appendix A — References & URLs (Internal)

- HLD — Azure Enterprise Landing Zone (AIB IT WIKI)
- Azure Security Logging Requirements — CISO (AIB IT WIKI)
- Ping Workforce MFA — HLD (AIB IT WIKI)
- AIB — Identity Strategy (PDF)
- Terraform subscription deployment code — Stash
- Jenkins pipeline — Azure subscription deployment
- Requesting a New Value Stream — Cloud Platform Engineering
- PAM Controls — Azure Landing Zone — CISO
- HLD — SailPoint & Entra ID Integration via iRequest — Cloud Foundations

> 
> **Tenant IDs and primary domains:** stored here for controlled access. *[REDACTED in main body].*

### Appendix B — Naming Standards & Examples

- **Group Naming:** `AZZ-RBAC-<VALUESTREAM>-<ENV>-<REGION>-<SERVICE>-<ROLE>`
- **Subscription Baseline Groups:** `AZZ-RBAC-<subscription>-{Owner|Contributor|Reader}`
- **Service Principals:** `AIB-SP-<function>-<workload>-<env>`
- **User-Assigned Managed Identities:** `manid-<workload>-<service>-<env>-<region>-###`
- **Examples:** (SQL Admin, SQL DB Contributor/Reader, AKS Admin, KV Roles, etc.)

### Appendix C — Diagnostic Settings & Log Mappings

- **Workspace:** `logana-mgmt-neu-001`
- **Event Hub:** `eventhubnsneu001 / eventhubneu001`
- **Settings:** `SB-MANAGEMENT-LOG` (AuditLogs, SignInLogs, ServicePrincipalSignInLogs),  
`SB-MANAGEMENT-EVENTHUB` (AuditLogs, SignInLogs, ServicePrincipalSignInLogs, ManagedIdentitySignInLogs)

### Appendix D — PIM Configuration Snapshot

- **Tiers:** Tier 0 (GA/Owner, 2h, approval required), Tier 1 Prod (10h, approval), Tier 1 Non-Prod/Read (10h, no approval).
- **Controls:** MFA required (PingID); ticket/justification mandatory; logging to SIEM.

### Appendix E — B2B Policy Templates

- **Groups:** `AZZ-RBAC-B2B-<Partner>`
- **CA Policy:** `B2B_<Partner>_Controls` → Assign to partner group; target all cloud apps; require MFA + compliant device; exclude break-glass.

### Appendix F — Diagrams (Placeholders)

1. **Identity Reference Architecture** (Federation, MFA, PIM/PAM, SPNs/MIs).
2. **Organization Model** (MG hierarchy; subscriptions per value stream).
3. **Log Routing** (Entra/Azure → LA → EH → QRadar).

* * *

**Custom Footer**

> 
> © Allied Irish Banks, p.l.c. — Internal Use Only. This document contains confidential information. Unauthorized use or disclosure is prohibited.