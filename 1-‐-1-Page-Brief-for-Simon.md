## One-page brief for Simon (IGA / Azure access governance)

**Date:** 7 Jan 2026  
**Prepared by:** Razmi  
**Audience:** Simon (with Brian/Connor context)

### Outcome we’re aiming for (next 90 days)

Move Azure/Entra privileged and admin access from **manual quarterly attestations + customised request flows** to an **operationalised, evidence-driven model** that is:

- **Group-based by default** (no direct assignments)
- **Least-privilege + time-bound** (PIM/JIT where appropriate)
- **Automated access governance** (reviews + joiner/mover/leaver discipline)
- **De-customised** (use product capabilities first; minimise bespoke workflows)

* * *

## Current state (as understood)

- Azure role assignments are **group-based** and guarded by **Azure Policy** controls (e.g., prevent/alert on direct assignments) built by Daniel/Leandro.
- **Attestation** of key groups is still **manual and quarterly** (operational friction + audit burden).
- Requesting/approving access has historically leaned on **customised iRequest-style flows**, increasing lead time and change overhead.
- We have capability already licensed in the stack (not fully exploited): **Entra entitlement/access governance features** + **SailPoint**.

* * *

## Recommended approach (pragmatic “use what we have” pattern)

### 1) Define clear system responsibilities (reduce overlap)

- **SailPoint = system of record for identity governance**  
Joiner/Mover/Leaver, authoritative approvals, policy enforcement, and evidence capture for access *governance*.
- **Entra ID (Entitlement Management) = access delivery layer for Azure/M365** where it meaningfully reduces customisation  
Use **Access Packages** for self-service + built-in governance **when it replaces bespoke request flows**.
- **Azure RBAC / PIM = enforcement layer**  
Privileged roles should be **eligible** (PIM), time-bound activation, and aligned with a controlled group model.
- **Azure Policy = technical guardrails**  
Prevent/alert on drift (direct assignments, non-compliant scopes), but ensure findings are tied into an operating model.

### 2) Standardise the “front door”

- For **admin/privileged access**: prioritise **SailPoint-driven approvals** with either:

    - assignment into **PIM-eligible groups**, or
    - assignment into **Entra Access Packages** that map to those groups/roles.
- For **non-admin / application access**: default to **Entra Access Packages + Access Reviews** (least custom; quickest wins), with SailPoint maintaining governance oversight if required.

### 3) Replace manual attestation with automated evidence

- Implement **Access Reviews** for a defined set of “Tiered” groups (Tier 0/1 first).
- Ensure outputs (approval/deny, exceptions, remediation) are **exportable and auditable**, with a named owner per group.

* * *

## Decisions needed from Simon (to unblock delivery)

1. **Authoritative “front door” for admin access requests:**  
Default to **SailPoint** for approvals and lifecycle (yes/no), with Entra used where it replaces custom flows.
2. **De-customisation mandate:**  
Agree that bespoke request tooling is **not** the default where Entra/SailPoint provide an OOTB pattern.
3. **Scope for the first 90 days (pick 1–2):**

    - Azure RBAC privileged groups + PIM model (recommended)
    - M365 / Entra directory roles governance
    - B2B admin access governance (if it’s a burning platform)
4. **Operating model ownership:**  
Who owns: group definitions, reviews, policy alert triage, and audit evidence production?

* * *

## 30 / 60 / 90-day plan (deliverables and outcomes)

### Days 0–30: “Baseline + design + quick controls”

- Inventory: top **privileged groups/roles**, current review process, and gaps (who approves, how evidence is stored).
- Agree **tiering** (Tier 0/1/2) and review cadence (e.g., Tier 0 monthly; Tier 1 quarterly).
- Confirm **no-direct-assignment** guardrails + alert routing (what happens when policy fires?).
- Produce **standard patterns** (one-pagers):  
“Request → Approval → Provision → Review → Remove” for each access type.

**Outputs:** scope list, target pattern, RACI, backlog in Kanban, baseline metrics.

### Days 31–60: “Pilot automation”

- Pilot **automated access reviews** for a small set of high-value groups (e.g., Tier 0/1).
- Implement “front door” for those groups (SailPoint approval + automated provisioning path).
- Evidence pack template: review outputs + remediation actions + exception handling.

**Outputs:** working pilot, audit-ready evidence, measured reduction in manual steps.

### Days 61–90: “Scale + start deprecating manual”

- Expand to the next tranche of privileged groups.
- Lock down **group creation/approval** workflow (remove ad-hoc creation; route via SailPoint).
- Operationalise triage: policy alerts + review outcomes → ticketing/ownership → closure and reporting.
- Agree deprecation roadmap for the most painful customised flows.

**Outputs:** scaled governance, reduced quarterly manual workload, clear deprecation plan.

* * *

## Operating model (minimum viable)

- **Control owners:** one named owner per privileged group (Security/Platform) accountable for reviews.
- **Service owner:** IGA team accountable for tooling workflow reliability and evidence extraction.
- **Runbooks:** for (1) access review cycles, (2) policy drift alerts, (3) emergency access/break-glass exceptions.
- **Metrics (reported monthly):**

    - % privileged groups under automated reviews
    - Provisioning lead time (median)
    - # policy violations (direct assignments) and time to remediate
    - # access removals from reviews (evidence of control effectiveness)

* * *

## Key risks (and mitigations)

- **Sunk cost / “everything must go through iRequest”** → formalise the de-customisation decision + show quick wins.
- **Tool overlap confusion (SailPoint vs Entra)** → publish a clear responsibility map and stick to it.
- **Ownership ambiguity** → enforce RACI early; no group without an accountable owner.
- **Audit evidence gaps** → standard evidence pack from day 1; automate exports where possible.

* * *

## Suggested agenda for the 12th–13th session

1. Confirm the **90-day scope** (which access domains we prioritise)
2. Decide the **front door** + de-customisation stance
3. Approve the **pilot group set** + owners + review cadence
4. Agree success metrics and what “done” looks like for Q1