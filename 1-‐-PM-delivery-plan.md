### What you need to get out of this PM call (in one hour)

- **Lock the delivery plan to 17 March**: what is “in” vs “out”, and who owns each deliverable.
- **Unblock requirements**: Morris (M4) must provide the *Globant* Access Package matrix (roles → groups → environments).
- **Agree the execution path**: your **PowerShell automation → test tenant validation → Frank runs in prod** (with clear entry/exit criteria).
- **Document ownership**: HLD/LLD/ops docs (you) and **B2B form documentation** (decide: Simon vs PM vs BA vs you with Simon as reviewer).
- **Confirm the operating model** aligned to Option C (Entra-led lifecycle, SailPoint visibility/reporting) + the “block then delete” approach you already selected.

* * *

## Suggested 45–60 min agenda (tight, decision-driven)

**1) Outcomes + timeline (5 mins)**

- Reconfirm roll-off: **Tuesday 17 March 2026**
- Confirm “definition of done” for MVP vs Phase 2.

**2) Requirements: Globant Access Packages (15 mins)**  
You need Morris to provide (or commit a date to provide) the below:

- **Dev/Ops role catalogue** for Globant (e.g., Dev, DevOps, Support, ReadOnly, Break-glass/Incident)
- **Per-role entitlements**:

    - Target groups (AAD security groups / M365 groups if any)
    - Target Azure roles (if applicable) and scope (MG/sub/RG)
    - Any app roles / enterprise apps (if applicable)
- **Environment mapping**: Dev/Test/Pre-Prod/Prod differences
- **Approvers & reviewers**:

    - Who approves initial request?
    - Who does recurring reviews? (You previously aligned to **Resource Owners**)
- **Lifecycle policy**:

    - Default duration, extension rules, and your agreed **block-then-delete after 15–30 days**

**Decision to force:** “We cannot build packages until we have the role→group matrix. Morris to deliver by \_\_\_.”

**3) Automation plan (10–15 mins)**  
Walk the PM through the automation path and lock controls:

- What your PowerShell creates/updates (catalogs, packages, policies, assignment rules, connected org linkage, groups)
- **Test tenant exit criteria** (minimum):

    - Packages created with correct naming/metadata
    - Assignment policy works (request/approval/auto-approval as per design)
    - Access review configuration present (where required)
    - Expiry/removal works and leaves no “dangling” access
    - Audit/logging validated (at least evidence captured)
- **Production runbook** for Frank:

    - Inputs required (IDs, group object IDs, connected org IDs)
    - “Dry run” mode / what-if (even if manual)
    - Rollback approach (what you can safely delete vs must disable)

**4) Documentation set + ownership (10 mins)**  
Lock the doc set and who writes/reviews each:

- **HLD** (you write, PM + Simon review)
- **LLD** (you write, Frank + Simon review)
- **Operational docs / runbooks** (you draft; Frank owns final operational acceptance)
- **B2B form documentation** (open item) → decide today:

    - Option A: **Simon authors**, you review for alignment with packages/policies
    - Option B: **PM/BA authors**, Simon provides content, you validate technically
    - Option C: **You template it**, Simon fills, PM signs off

**Decision to force:** “Single named owner for the B2B form doc by end of call.”

**5) Risks, dependencies, next steps (5 mins)**

- Morris dependency
- Tenant access / permissions for test tenant
- Change windows for prod
- Anything that could slip beyond 17 March → identify now and move to Phase 2 backlog.

* * *

## Pre-read you should send (bullet email/Teams message content)

Send this to the PM + invitees before the call:

- **Goal:** confirm Globant package requirements, lock delivery plan to 17 March, assign doc owners.
- **Current status:** PowerShell automation in progress → test tenant validation → Frank to run in prod.
- **Dependency:** Morris to provide role→group→env matrix for Globant.
- **Decisions needed:** requirements deadline, doc ownership (incl. B2B form), test/prod acceptance criteria.

* * *

## The “requirements pack” you need from Morris (copy/paste checklist)

Ask for this in the meeting and capture as actions:

1. **Globant roles list** (Dev/Ops) with short descriptions
2. For each role:

    - Group name(s) required (and whether new or existing)
    - Target environment(s): Dev/Test/Pre-Prod/Prod
    - Any Azure RBAC roles + scope
    - Any app access (Enterprise Apps)
3. **Approvers** per role (name/group)
4. **Reviewers** per role (Resource Owners)
5. **Access duration** + renewal rules
6. Any **segregation of duties** constraints (roles that must not be held together)

If they don’t have it: force a **workshop date within 48–72 hours** to create it live.

* * *

## Deliverables you can realistically finish before 17 March (recommended cut)

Given the time constraint, aim for an MVP package:

**MVP (must)**

- HLD (Option C, operating model, lifecycle, controls, audit)
- LLD (naming, objects, policies, review/expiry, automation design)
- Automation scripts + test evidence
- Production runbook for Frank
- Ops guide: “how to request, approve, review, offboard” + drift control guidance

**Phase 2 (should)**

- Advanced reporting pack / dashboards
- Full exception handling automation
- Additional partners beyond Globant
- Enhanced drift detection and remediation automation

* * *

## Specific questions to ask that force clarity (use these verbatim)

1. “What exactly is the **MVP definition of done** for Globant by **17 March 2026**?”
2. “Morris, can you commit to delivering the **role→group→environment matrix** by **[date]**? If not, we book a 90-min workshop this week and build it live.”
3. “Who is the **single accountable owner** for documenting the **B2B form** end-to-end? Simon is building it—who writes the operational doc and keeps it current?”
4. “Are we enforcing **package-only access** (no direct group membership)? If yes, who owns monitoring and exception approvals?”
5. “Confirm lifecycle: **block then delete after 15–30 days** once no assignments remain—still agreed?”

* * *

## Invite list (keep it lean)

- PM (chair / decisions)
- You (automation + HLD/LLD)
- Frank (production execution owner)
- Morris (requirements owner for Globant roles)
- Simon (B2B form owner)
- Optional: a Globant resource owner / app owner if approvals are unclear

* * *

## Proposed 3-week timeline (backwards from 17 March 2026)

**Week 1 (now → end of week)**

- Requirements matrix produced and signed off (Morris)
- Draft HLD structure + key decisions captured
- Automation baseline ready in test tenant

**Week 2**

- Test tenant validation + evidence pack
- LLD completed (with IDs/naming/policies)
- Draft runbook for Frank

**Week 3 (final)**

- Production readiness review
- Frank executes production run (with your support)
- Docs finalised + handover session recorded/notes published