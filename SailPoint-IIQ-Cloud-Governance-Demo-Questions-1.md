## Demo use cases for **IdentityIQ Cloud Governance** (Azure-first, group-based RBAC, managed identities)

Below is a vendor-ready list you can send. I’ve written these as “show me” scenarios with clear success criteria, aligned to your constraints: **RBAC via Entra ID groups only (no direct assignments)** and **managed identities in use**.

* * *

## A. Group-based RBAC governance (human identities)

### 1) **Access request → Entra group membership → Azure RBAC granted (no direct assignment)**

- **Goal:** Prove end-to-end access request and provisioning using **group-based RBAC**.
- **Demo:** User requests “Contributor” to a **subscription/resource group** → approvals → user added to `AZ-<scope>-CONTRIBUTOR` group → role assignment already exists to group at scope.
- **Success criteria:** No direct role assignment is created for the user; access is granted purely via group membership.

### 2) **Time-bound access (JIT) using expiring group membership**

- **Goal:** Demonstrate least privilege with automatic expiry.
- **Demo:** Request “Reader” for 8 hours → user added to RBAC group with an **expiry** → auto-removal at end of window.
- **Success criteria:** Access is revoked automatically without manual cleanup.

### 3) **Multi-approver workflow + segregation of duties**

- **Goal:** Show approvals that reflect enterprise controls.
- **Demo:** “Contributor (Prod)” requires: manager approval + resource owner approval + security approval; “Dev” requires fewer approvers.
- **Success criteria:** Approval policy changes by environment/scope; audit trail shows who approved and why.

### 4) **Detect and remediate direct RBAC assignments (policy enforcement)**

- **Goal:** Prove you can enforce “groups only” at scale.
- **Demo:** System discovers a direct user RBAC assignment → flags as policy violation → recommends remediation (move user into correct group) → optionally auto-remediates.
- **Success criteria:** Direct assignments are reported and reduced; remediation is trackable and repeatable.

### 5) **Baseline RBAC model for Landing Zone (standard groups per scope)**

- **Goal:** Show standardisation for subscriptions and management groups.
- **Demo:** For a new subscription, automatically create:

    - `AZ-<sub>-OWNER`, `AZ-<sub>-CONTRIBUTOR`, `AZ-<sub>-READER`
    - plus workload/resource-specific groups (e.g., Key Vault Admin, Storage Blob Data Reader)
- **Success criteria:** “New subscription onboarding” includes predictable RBAC group scaffolding + assignments.

* * *

## B. Non-human identities (service principals + managed identities)

### 6) **User Assigned Managed Identity (UAMI) access via group-based RBAC**

- **Goal:** Show governance for managed identities consistent with group-only RBAC.
- **Demo:** A pipeline UAMI requests/receives access to a Storage Account via membership in `AZ-<storage>-BLOB-CONTRIBUTOR` group which has the RBAC assignment.
- **Success criteria:** UAMI is governed like any identity; access is granted through group membership, not direct assignment.

### 7) **Service principal governance: create SP + assign via RBAC groups**

- **Goal:** Demonstrate controlled creation and standard entitlements.
- **Demo:** Request a new automation service principal → approval → SP created + added to RBAC groups (e.g., Reader to Dev subscription).
- **Success criteria:** SP creation is policy-controlled; entitlements follow the same group pattern as humans.

### 8) **Credential governance and rotation evidence (if supported)**

- **Goal:** Reduce secret risk and prove auditability.
- **Demo:** Show visibility of SP credentials (secret/cert), ownership, expiry, and a rotation/attestation workflow.
- **Success criteria:** You can produce an audit-ready report: who owns it, what it can access, when creds expire.

### 9) **Workload identity access review (non-human recertification)**

- **Goal:** Prove you can periodically review machine access.
- **Demo:** Certification campaign specifically for non-human identities:

    - UAMIs, system-assigned MIs, service principals
    - Focus on Prod scopes and high-priv roles
- **Success criteria:** Reviewers can approve/revoke; revocations remove group membership and access.

* * *

## C. Compliance, reporting, and operations

### 10) **RBAC entitlement inventory + effective access reporting**

- **Goal:** Show “who has access to what” across scopes.
- **Demo:** Generate reports for:

    - “All members of groups granting Owner/Contributor in Prod”
    - “Effective access of a user/MI”
    - “High-risk roles and scopes”
- **Success criteria:** Reports are exportable and defensible (source = RBAC assignments + group membership).

### 11) **Access certification (attestation) for privileged roles**

- **Goal:** Demonstrate compliance controls.
- **Demo:** Quarterly certification for:

    - Subscription Owner
    - User Access Administrator
    - Key Vault Administrator
- **Success criteria:** Clear evidence of review decisions + automatic enforcement of removals.

### 12) **Policy checks: prevent toxic combinations (SoD rules)**

- **Goal:** Show how you avoid dangerous access combos.
- **Demo:** Enforce “cannot have both `Owner` and `Role Admin`” (or other org-defined conflicts) across Prod.
- **Success criteria:** Requests that violate SoD are blocked or routed for exception approval with justification.

* * *

## Optional “multi-cloud” add-ons (only if you want to show breadth)

### 13) **Single access request granting least-priv roles in Azure + AWS (or GCP)**

- **Goal:** Show unified governance across CSPs.
- **Demo:** One request → Azure group membership + AWS role assignment workflow, with consistent approval and expiry.
- **Success criteria:** Common governance experience; CSP-specific entitlements handled correctly.

### 14) **Cloud account onboarding + continuous drift detection**

- **Goal:** Show ongoing control beyond one-time provisioning.
- **Demo:** Connect a new Azure subscription/AWS account → baseline policies applied → drift (direct assignment) detected.
- **Success criteria:** Continuous compliance reporting with remediation options.

* * *

## What I’d ask the vendor to prove (sharp, demo-friendly questions)

1. **Group-only RBAC enforcement:** Can you *detect* and *remediate* direct RBAC assignments at scale (user + SP + MI)?
2. **Non-human identity depth:** How are **managed identities** represented (service principal objects), and can you govern them with the same workflows as humans?
3. **Time-bound access:** Do you support expiring access natively (membership expiry / automatic deprovisioning) and show evidence?
4. **Scope granularity:** Can you target **management group**, **subscription**, **resource group**, and **resource-level** scopes cleanly?
5. **Audit evidence:** Can you produce an auditor-friendly chain: request → approvals → change → effective access?
6. **Scale & performance:** How do you handle thousands of groups/assignments across a landing zone without becoming brittle?

* * *

## If you want, here’s a concise message you can paste to the vendor

- “Please demo IdentityIQ Cloud Governance for Azure with **RBAC assignments to Entra ID groups only (no direct role assignments)** and include **managed identities** (UAMI + system-assigned) and service principals. We want end-to-end scenarios: access request/approval, time-bound access, direct-assignment detection/remediation, entitlement inventory, and access certifications for privileged roles.”

If you tell me your typical Azure scopes (management group names, subscription patterns, and 3–5 roles you care about most in Prod), I can tailor these into a tight 30–45 minute demo runbook with exact group names, approval steps, and expected outputs.