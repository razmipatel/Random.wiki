### Participants / context

- You and **Brian** discussed upcoming **IGA / Identity** work and how you’ll be staffed and billed against specific initiatives.
- References to **Simon** (driving delivery by initiatives), **Connor** (sent the task/expectations breakdown), and engineering work by **Daniel** (and Leandro/DeAndro) around Azure controls.

* * *

## Key points discussed

### 1) Resourcing + billing setup

- Brian received a more detailed breakdown from Connor and will **add you as a named resource** against:

    - **Initiative 76538** (explicitly called out as “you”).
    - A broader **strategy initiative for the rest of the year** (Brian mentioned “2829”).
- Purpose: ensure your **PPM code is in place so you can bill time correctly**.
- Brian shared there’s a **Kanban link** in the email he sent, and expectations include **delivering updates into the tracker** (admin/logistics but required).

### 2) Attestation: moving from manual to operationalised governance

- Current state: **quarterly manual attestation** for group-based access (Sean previously supporting this).
- Brian highlighted **engineering work already done** (Daniel + others) using **Azure Policy**:

    - Policies to prevent/alert on **direct role assignments** and keep access **group-based**.
    - However, this doesn’t fully solve the **attestation/governance workflow** end-to-end.
- Brian’s intent: **build on what already exists** (policy + engineering controls) and align it with **IGA needs** rather than duplicating effort.

### 3) Strategic direction: simplify, reduce customisation, use platform capabilities

- Brian’s strong theme: the bank has historically **over-customised** (“web of nonsense”), creating manual work and delays.
- He wants to **standardise** and **pull processes back into the products**:

    - **Group creation via SailPoint** (removing broad permissions for ad-hoc group creation).
    - **Group policy approvals via SailPoint**.
    - Less reliance on heavily customised **iRequest**, especially where out-of-the-box tooling can do it better.
- You reinforced that **Entra ID capabilities** (e.g., **Entitlement Management / access packages + access reviews**) could provide:

    - Self-service with governance
    - Access reviews built-in
    - Minimal customisation compared with legacy request tooling

### 4) Near-term engagement (12th–13th)

- Brian flagged the **12th–13th** as key dates where Simon will walk through the initiative list and ask:

    - “What’s the best strategy?”
    - “What should we do, and how should we do it?”
- Brian explicitly positioned you as someone they want to **tell them what’s going on and what the best approach is**, and that if you define the approach they’ll support you to execute.

### 5) Broader considerations / themes

- **Purview** was mentioned as having identity-related features; Brian’s background is less deep there and he’s open to guidance.
- A “rumour” that the bank may explore **multi-cloud** this year; Brian sees simplification and strong IGA as supportive of that move.
- Interest in **Privileged Threat Analytics (PTA)**: licensed but historically not enabled; desire to turn it on and make use of it.
- Historical note: **SailPoint introduced ~2019**, with **OIA** before that; acknowledgement that older tooling tended to be heavily customised.

* * *

## Decisions / agreements

- Brian will **resource you on the key initiatives** (76538 and the broader strategy stream) to enable **proper billing** and formal allocation.
- Shared alignment on a principle: **reduce customisation, use out-of-the-box capabilities**, and ensure controls are **operationalised** (not just “policies exist”).

* * *

## Actions & next steps

### Brian

- Forward/share the **Connor email** and **Kanban link** (he already sent; you’ll review).
- Add you as a resource to the initiatives so your **PPM billing** is enabled.
- Share links/materials on Daniel’s attestation/policy work (Brian said he’d send).

### You

- Review Connor’s breakdown + Kanban, then **update status/logistics** in the tracker.
- Prepare for **12th–13th discussion** with Simon:

    - A recommended **IGA strategy** (SailPoint vs Entra vs iRequest split of responsibilities).
    - A pragmatic path to move from **manual quarterly attestation** → **automated access governance**.
    - How to integrate existing **Azure Policy guardrails** with **SailPoint/Entra governance workflows**.

* * *

## Risks / open questions surfaced

- Where exactly should **attestation “live”** long-term: SailPoint as system-of-record, Entra access reviews, or a hybrid?
- How quickly can the org **de-customise** (politics/sunk cost in iRequest, “we paid for it” dynamics)?
- If **multi-cloud** becomes real, what’s the target **IGA pattern** that won’t collapse under complexity?
- PTA enablement: what’s the **dependency chain** (data sources, prerequisites, ownership, operating model)?

* * *

## Strategic thinking prompts (to sharpen your position for Simon)

1. If you had to pick one: should **access request + approval + review** be anchored in **SailPoint** or **Entra Entitlement Management** for Azure/M365 admin access—and why?
2. What’s your “minimum viable governance” design that removes the quarterly manual pain **within 8–12 weeks** without waiting for a perfect future-state?
3. What operating model do you want for Azure Policy findings: **who owns triage**, what’s the SLA, and how does it feed into governance evidence?