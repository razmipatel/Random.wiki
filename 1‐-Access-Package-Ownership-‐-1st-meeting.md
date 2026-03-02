## Key takeaways

- **Ownership split was agreed:** *Identity Management* will **create/manage** Access Packages (operational ownership), while **tech/team leads** will **define what goes in them** (content ownership).
- **Change control likely required:** New/changed packages should be tracked via a **work item** and likely a **change request** process.
- **Potential blocker/risk surfaced:** A parallel initiative (Defender for Cloud “permissions / over-permissive” style findings) could drive pressure toward **custom roles / direct role assignments**, which may **conflict with Access Package patterns** (packages mainly govern **groups/apps/sites**, not direct Azure role assignments).
- **Next step:** Reschedule discussion with missing stakeholders (Shea / Frank / Shay) and align with the KPMG engineer (Jordan) before any major RBAC upheaval.

* * *

## Call summary (Access Package ownership & process)

### 1) Attendance & meeting decision

- Key people (Shea and Frank) were **not present** (away/declined), making it hard to finalise decisions.
- The group agreed to **reschedule to Friday** (since Shea returns Thursday).

### 2) Who should “own” Access Packages (content vs platform)

- View expressed: **team leads / tech leads** should be the **owners of the access model requirements** (i.e., what access is needed for their apps/platforms).
- **Identity Management** (and/or central IAM team) should handle the **implementation mechanics**: building and maintaining the actual **catalogues, access packages, and policies**, and integrating with approvals/workflows as needed.
- Example stakeholders for content definition were mentioned (e.g., **John Lynch**, plus SRE-related leads who will specify what SRE needs access to).

### 3) How access requirements will be captured

- Approach: engage the **various team/tech leads** to define:

    - baseline roles needed
    - access patterns
    - groupings into “**persona-like**” bundles (not necessarily rigid personas, but a practical grouping approach)

### 4) Process for new/changed access packages

- Proposed operating model:

    - When **new resources/apps/subscriptions** are introduced, IAM gets engaged similarly to how **new SSO apps** are onboarded today.
    - A **tracked work item** would be raised (board/Jira style) and **likely a formal change request** would be used to introduce or expose new access packages to the right audience.
- Governance note: onboarding a **new B2B vendor/customer** in SailPoint requires a **separate approval path** (security approval via **Leandro/Security** was referenced). Once the vendor exists, **package contents remain with the resource/application owners**.

### 5) Automation updates (scripts)

- Razmi noted he has **scripts to create catalogues, access packages, and policies**.
- Constraint reiterated: Access Packages support **Entra groups**, **SharePoint sites**, **Teams**, and **Enterprise Apps** — **not direct Azure RBAC role assignments**.
- Plan: Razmi will **test in the test tenant** and then bring Frank in to review.

### 6) Related risk: Defender for Cloud “permissions scanning” & custom roles discussion

- A concern was raised about a KPMG engineer (**Jordan**) evaluating Defender for Cloud functionality that flags **over-permissive access / role assignments** (including “false positives”).
- Current landing zone stance was restated: **avoid custom roles** (built-in roles only) due to:

    - operational overhead of maintaining custom roles
    - supportability concerns
- Risk: Jordan may push for **custom roles** and/or more **direct role assignments**, which could:

    - increase **RBAC sprawl**
    - undermine the **group-based** entitlement model that Access Packages rely on
- Action agreed: Brian will **speak to Jordan first**, then loop Razmi in so any decision is **informed and properly lifecycled**, avoiding a disruptive redesign.

* * *

## Decisions / agreements captured

- **Operational owner:** Identity Management to **create/manage** access packages (once scripts/process proven).
- **Content owner:** Tech/team leads (e.g., platform/app/SRE leads) to **define access needs** and what resources belong in each package.
- **Change mechanism:** New packages/changes likely via **tracked work + change request**.
- **Next meeting:** **Friday** (to include Shea; Frank to be included where needed).

* * *

## Actions

- **Razmi:** Test automation scripts in **test tenant**; share with Frank for review.
- **Brian:** Engage **Jordan (KPMG)** to understand Defender-for-Cloud-driven concerns and impact before any RBAC changes are proposed.
- **Group:** Re-convene **Friday** to finalise ownership/process with absent stakeholders.

* * *

## Strategic questions to pressure-test the model (useful for Friday)

1. Do we want **one named “Access Package Owner”** per package (accountable), and separate **contributors** (tech leads) who propose changes?
2. What’s the **minimum evidence** required for a change request (e.g., new resource, required roles, data classification, SoD concerns, audit log requirements)?
3. How do we prevent drift: should package contents be tied to **landing zone blueprints** (Terraform outputs) so packages stay aligned as resources evolve?