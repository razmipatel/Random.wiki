### Key outcomes from the call

- **Raquel has joined as the new PM** and is taking over organisation of the workstreams, Jira/Confluence, and stage-gate documentation.
- The team **reconfirmed the delivery scope**: *B2B onboarding via SailPoint form + access provisioning via Entra Access Packages (automated by PowerShell)*.
- **Documentation and stage-gate expectations are unclear** and must be clarified via **Service Readiness / delivery framework requirements**.
- There is **debate over change classification** (standard change vs “new capability” requiring heavier governance). Raquel will **query Connor** on why it was marked “standard change.”
- The work is being **treated as a priority** among Raquel’s portfolio, but timing is tight due to your **roll-off on 17 March**.

* * *

## Summary of what was discussed

### 1) Project context and direction

- The project existed previously with **HLD/LLD completed for a different strategy** (iRequest orchestration).
- Strategy changed to:

    - **SailPoint forms** for B2B onboarding (Simon owns build)
    - **Entra ID Access Packages** for entitlement assignment
    - **PowerShell automation** to create/manage Access Packages (you are building this)
- Goal: deliver a repeatable onboarding and access model that can scale to future partners.

### 2) Roles and responsibilities (as described in the call)

- **You (Razmi):**

    - Update **HLD + produce LLD**
    - Build **PowerShell automation** for Access Package creation
    - Provide **supporting operational documentation** for Identity Management team to run/extend the solution
    - Focus on **Entra / Access Packages**, not SailPoint internals
- **Simon:**

    - Build the **B2B onboarding form** in SailPoint
    - Define/agree the **approval workflow**
    - (Open question raised) who documents the form and its ongoing lifecycle/extension model
- **Frank:**

    - Will run the automation in **production** once validated (implied as your stated approach)
- **Raquel (PM):**

    - Establish the **minimum required documentation** and stage-gate artefacts
    - Coordinate stakeholders and prioritisation
    - Clarify change classification with Connor
- **Brian:**

    - Flagged likely need for **LLD to go to the Infrastructure Board (IB)** and that approvals will be required regardless of “small vs standard”

### 3) Delivery governance and documentation pressure

- Raquel’s main concern: balancing **audit-ready documentation** with a “lighter” approach.
- Brian emphasised this is **not a trivial change** and may require multiple approvals/artifacts.
- You were clear: classification doesn’t matter—**you need the list of required documents and approvals** so the team can execute.

### 4) Timeline constraints and handover

- You highlighted the hard deadline: **you roll off on 17 March**.
- You proposed an approach:

    - Get solution **tested in test tenant**
    - Ensure it is **documented**
    - Then hand off to **Frank + Simon** for production execution and any remaining approvals

* * *

## Decisions made (explicit / implied)

- **Priority:** Raquel will treat this as one of her priority items.
- **Next step:** Raquel to identify **Service Readiness / delivery framework requirements** (templates, artefact list, approvals, timelines).
- **Change classification challenge:** Raquel will **challenge/verify** Connor’s “standard change” classification and its basis.

* * *

## Key open actions / dependencies

1. **Raquel:** Confirm required stage-gate artefacts and approvals (Service Readiness + any IB/ARB path).
2. **Raquel:** Follow up with **Connor** on why the work is marked “standard change” and whether that stands.
3. **Simon:** Complete the **SailPoint B2B form** and define approval workflow; agree who authors the operational documentation for it.
4. **You:** Continue PowerShell automation + prepare updated **HLD/LLD** and ops/runbook content aligned to the new approach.
5. **Team:** Align on “done by 17 March” scope and what moves to post-roll-off.

* * *

## Risks highlighted

- **Governance risk:** If documentation/approvals are heavier than expected, delivery could slip beyond **17 March**.
- **Dependency risk:** If the **connector/form promotion** path through environments is slow, it impacts end-to-end readiness.
- **Ownership gap:** Unclear **who documents the SailPoint form** and how it is maintained/extended.