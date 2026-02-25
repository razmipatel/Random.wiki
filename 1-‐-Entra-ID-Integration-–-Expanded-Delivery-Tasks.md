Here’s an expanded **high-level task list**, split into **Test (build/validate)** and **Production (deploy/operate)**, staying aligned to what your PM started but making it usable for delivery tracking.

## Entra ID Integration – Expanded Delivery Tasks

### A) Test tenant (build + validate)

**Identity & onboarding**

- Confirm **B2B guest invite flow** works end-to-end (invite → redeem → user created).
- Validate **Connected Organisation** setup for partner (e.g., Globant) and any partner-specific restrictions.
- Confirm **baseline groups** exist and are assigned correctly (e.g., `AZZ-Partner-*`), including naming conventions and ownership.

**Security controls**

- Validate **Conditional Access** for B2B users (baseline policy set, exclusions/break-glass, sign-in risk posture if applicable).
- Validate any **Terms of Use**, MFA requirements, device/platform conditions (where required).
- Confirm least-privilege admin model for who can manage packages/groups (RBAC/PIM if used).

**Access Packages (if chosen)**

- Create/validate **Catalog structure** (Partner catalog, ownership, access governance boundaries).
- Create/validate **Access Packages** for agreed partner roles (Dev/Ops roles mapped to groups).
- Configure **policies** (who can request, approval stages, expiry, renewal/extension rules).
- Validate **assignment lifecycle** (assign → access granted → expiry → access removed).

**Automation (PowerShell / Graph)**

- Validate script can **create/update**: catalogs, packages, policies, group links, connected org references.
- Validate idempotency: rerun script doesn’t duplicate/break objects (safe “update” behaviour).
- Capture **test evidence**: screenshots/exports/logs for what was created and proof of request/approval/removal.

**SailPoint integration touchpoints**

- Validate **Graph API provisioning path** (as applicable): request → approvals → user/group membership changes.
- Confirm **sync-back** expectations: which groups/roles appear in SailPoint for certification/reporting.
- Validate access removal/offboarding behaviour doesn’t leave “orphaned” memberships.

**Documentation (drafts)**

- Draft/update: **HLD**, **LLD**, and **Test Results / Evidence pack**.
- Draft **Runbook** for production execution (inputs, steps, validation, rollback).

* * *

### B) Production tenant (deploy + operate)

**Readiness / governance**

- Confirm **change classification** and required gates (Service Readiness, IB/ARB as needed).
- Confirm **production permissions** and who will execute (Frank) + who witnesses/approves.
- Confirm **implementation window**, comms plan, and backout approach.

**Production configuration**

- Enable/confirm **guest invite settings** and partner constraints match design.
- Deploy/confirm **baseline groups**, ownership model, and any PIM/role assignments required.
- Deploy/confirm **Conditional Access** policies and exclusions aligned to test outcomes.

**Access Packages in production**

- Create/confirm **Catalog(s)** and ownership model.
- Deploy **Access Packages** and policies (requestors, approvers, expiry, renewal).
- Validate initial **pilot request** with at least one Globant test user (request → approval → access).

**Automation execution**

- Run the **approved script** in production (Frank-run), using controlled inputs.
- Post-run validation: objects created/updated as expected (catalogs, packages, policies, group links).
- Store output logs and final configuration exports as audit evidence.

**SailPoint operationalisation**

- Confirm **SailPoint connector readiness** (promotion completed, production configured).
- Validate **sync-back** for certification (groups/roles visible in SailPoint as agreed).
- Confirm operational ownership: who handles incidents, access exceptions, re-requests, and leavers.

**Monitoring / audit**

- Confirm logging and audit trail approach (Entra audit logs, access package events, SailPoint evidence).
- Define cadence/owner for **access reviews** and periodic checks (e.g., quarterly certification).

**Documentation finalisation + handover**

- Finalise **HLD/LLD**, **Ops Guide**, and **Production Runbook**.
- Define ownership for ongoing maintenance:

    - Access Package updates
    - CA policy changes
    - New partner onboarding repeat process
- Handover session + link all artefacts in Confluence/Jira.

* * *

## C) Cross-cutting dependency you should add explicitly

- **Requirements pack from Morris (M4)**: Globant Dev/Ops roles → groups → environments → approvers (this drives package design and policies).
- **Owner for B2B form documentation**: Simon builds the form; agree who authors the operational doc and keeps it current (PM/BA vs Simon vs shared).