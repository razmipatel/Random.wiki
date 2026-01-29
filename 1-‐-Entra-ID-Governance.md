## SailPoint weekly call summary (B2B plug-in / M365 roles / future certification)

### Key outcomes

- **Scope confirmed:** Current work is **only** to complete the **B2B plug-in** deliverables (provisioning + endpoints). **Certification and “merge the applications/connectors” are explicitly out of scope for now** and will be handled later under a new project once the PoC is complete.
- **Only remaining B2B plug-in functional gap:** **M365 role(s)** support.
- **Future direction acknowledged:** Even if these endpoints are delivered, the team may later choose either **SailPoint forms / built-in connector functionality** or **custom API endpoint calls** depending on the certification approach.

* * *

## What’s in scope now (B2B plug-in “finish line”)

1. **Provide/complete API endpoints** for:

    - Create B2B user
    - Delete B2B user
    - Add/Remove group membership (static membership)
    - Add/Remove **Entra eligible role assignments** (PIM-related)
    - **Add/Remove M365 roles** (new endpoint requirement)
2. **Update the document**:

    - Ensure the endpoint list is accurate
    - Ensure code is properly commented
3. **Testing evidence**:

    - Use **Bavna’s test case document** and deliver it alongside the work (as proof / acceptance artefact)
4. **Optional refactor / migration test**:

    - Refactor the implementation where needed
    - Run a migration-style regression test to confirm all endpoints behave as expected (same style as prior validation)

* * *

## What’s explicitly out of scope (for now)

- **Certification work** (ownership primarily with the SailPoint team)
- **Merging applications/connectors** as part of certification
- **iRequest integration** work under this current effort  
➡️ These will be revisited after the PoC is completed, and then a **new project** will be created if/when the organisation decides to proceed.

* * *

## Dependencies / blockers called out

- **Dev environment parity with Prod:**  
The **M365 roles script/module exists in Prod** but not in Dev (or Dev not aligned).  
Action needed: **Deploy the Prod-equivalent script into Dev** so role groups can be fetched and validated end-to-end.
- **Coordination required with Ian** to get Dev into the correct state before **Mike + Bavna** can complete plug-in testing.
- **CyberArk retrieval of client secret:**  
Script works in **pre-prod** using a client secret embedded in code, but for **production** it must retrieve secrets from **CyberArk**. This is internal work, but it was noted as still in progress.

* * *

## Hours / commercials / planning

- Brian needs an email clarifying scope and the approach to **consolidate hours into a single bucket** once B2B development completes.
- Intent stated:

    - Remaining hours in the **B2B bucket** + remaining hours in the **iRequest bucket** will be consolidated
    - **Brian** will then control prioritisation and allocation of hours going forward

* * *

## Action items (who / what)

- **L**

    - Send an email to **Brian** summarising:

        - Confirmed scope (B2B plug-in only; cert/merge out-of-scope for now)
        - Assumptions and next steps
        - Hours consolidation requirement so Brian can respond to others (Inse/Connor context)
- **Razmi (you)**

    - Set up time with **Ian** to deploy the Prod-equivalent script/module into **Dev** for M365 roles parity
    - Nudge the internal owner on **CyberArk secret retrieval** progress and confirm if any help is needed
- **Mike + Bavna**

    - Test updated plug-in once Dev parity is in place
    - Use / provide the **test case evidence** for closure
- **Team (general)**

    - Finalise endpoint delivery + doc update + code commenting
    - Run regression-style validation to confirm behaviour matches expectations

* * *

## Risks / watchpoints

- **Access timing:** Bavna’s access is expected to end soon; Mike’s access may need to ramp up quickly to avoid a testing gap.
- **Environment drift:** If Dev isn’t kept aligned with Prod for the relevant scripts/modules, testing may produce false negatives or rework.
- **Future certification ambiguity:** Different implementation routes (SailPoint forms vs direct endpoint calls) could change what gets reused; the team is mitigating this by delivering reusable endpoints now.

* * *

## Strategic questions to pressure-test the next phase

1. For certification, do you want a **single pattern** (forms-first or API-first), or a **hybrid** where only PIM/M365 roles use custom endpoints?
2. Who will be the **design authority** that decides the certification approach (and therefore whether these endpoints become the “official” integration surface)?
3. What’s the minimum set of **acceptance criteria** for “PoC complete” (tests, evidence, sign-off owners), so the follow-on project doesn’t stall?