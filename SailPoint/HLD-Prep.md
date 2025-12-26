## 1. One-page presenter crib sheet (talk track)

### Opening (30–60 sec)

- **Set context**

    - “This HLD focuses on how we integrate SailPoint, Entra ID and iRequest to automate B2B identities and Azure RBAC / Entra / M365 access.”
- **The story in one line**

    - “We’re moving from manual CRQs, scripts and spreadsheets to a governed, automated identity and access model with SailPoint at the centre.”
- **3 key outcomes**

    - Stronger governance & audit (attestations in SailPoint)
    - Security via PIM-based least privilege
    - Faster, consistent onboarding & offboarding

* * *

### Problem / As-Is (2–3 min)

- “Today, most of this is manual:”

    - B2B onboard/offboard → CRQs, emails, PowerShell, portal clicks
    - Azure RBAC groups → CRQs for each add/remove, manual PIM config
    - Attestations → exports, spreadsheets, email responses, manual revocation
- “Impact:”

    - Slow, error-prone, weak end-to-end traceability from request → config → review
- Line to land:

    - “The burning platform is that governance is fragmented and heavily reliant on people and spreadsheets.”

* * *

### Vision / To-Be (2–3 min)

- “In the target state:”

    - iRequest is **the single entry point** for all requests (TPAA, AELZ, PUR).
    - SailPoint is **the identity and governance engine** (B2B identities, groups, roles, attestations).
    - Entra ID & PIM are **the enforcement layer** (group membership, roles, PIM eligibility).
- Simple pattern to repeat:

    - “Request in iRequest → approvals → SailPoint API → Graph / scripts → Entra / PIM → attestation in SailPoint.”

* * *

### Security & Identity Model (2–3 min)

- **Identity types**

    - AIB staff, AZZ privileged identities, B2B users as a first-class identity in SailPoint.
    - Link via staff ID where applicable: “One person may have multiple identities, but we keep them linked.”
- **Authorisation objects**

    - Azure RBAC groups (AZZ-RBAC-…)
    - Entra built-in roles via PIM
    - M365 / compliance role groups (Defender, Purview, etc.)
    - B2B “base” groups per partner
- **Security principles**

    - PIM everywhere for privileged access.
    - SailPoint connector SP with app permissions; secrets stored in CyberArk.
    - No direct, permanent privileged assignment except controlled break-glass.

* * *

### Flows / How it works (3–5 min)

Choose 2–3 flows to explain, not all of them in detail:

1. **B2B onboarding**

    - TPAA form → approvals → SailPoint creates B2B identity → Graph invite → base groups → invite email.
    - “From a business view, they just use TPAA – everything else is orchestrated behind the scenes.”
2. **RBAC access (AELZ)**

    - AELZ form → approvals → SailPoint adds user as **PIM-eligible** member of AZZ-RBAC group.
3. **Attestation & revocation**

    - Quarterly campaign in SailPoint → manager/owner confirms or revokes → SailPoint removes group membership or deletes guest → full audit trail.

Key line:

- “The same pattern is reused for B2B, RBAC, Entra roles and M365 roles – which simplifies governance and operations.”

* * *

### Data / Governance Model (2–3 min)

- “This is not just plumbing – the data model is critical:”

    - Identities, accounts and entitlements structured so SailPoint can:

        - Run targeted campaigns (e.g. B2B by partner; RBAC by application).
        - Route approvals based on group owner/deputy.
- Group attributes:

    - Owner, deputy, privileged flag, iRequest flag → “These are how we drive who can request what, and who approves what.”

* * *

### Decisions, Risks, Dependencies (2–3 min)

- **Key decisions**

    - Use SailPoint Entra connector + APIs as strategic integration point.
    - Enforce PIM-based access as standard.
    - Declare PowerShell for PIM group config as explicit tech debt until native support.
- **Top dependencies**

    - iRequest–SailPoint integration delivery.
    - Entra non-prod/prod tenants aligned with SailPoint environments.
    - CyberArk setup for the connector credentials.
- **Risk framing**

    - If delayed: we remain on manual CRQs/spreadsheets and fail to meet future audit and scaling needs.

* * *

### Closing (30–60 sec)

- “To close:”

    - “We standardise on a single pattern: iRequest for requests, SailPoint for governance, Entra/PIM for enforcement.”
    - “We improve auditability, reduce manual effort, and apply least-privilege consistently across B2B, Azure RBAC and M365 roles.”
    - “Today I’m looking for validation of this architecture and agreement to proceed to LLD and implementation planning.”