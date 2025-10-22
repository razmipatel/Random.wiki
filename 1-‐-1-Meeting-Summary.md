# TL;DR (what matters)

- **Close requirements now, publish a clear HLD → LLD path**, then hand off to Infosys for SailPoint onboarding (“app”) and attestation setup.
- **Define post-programme ownership**: day-to-day sits with Identity/PAM (Ian’s team) and SailPoint application ownership with **Simon Toland**; ensure alignment with **Infosys**.
- **Integration split**: **Paul Wheeler** (SailPoint PS) is leading **iRequest ↔ SailPoint (ITPAM) integration**, reusing custom work built by **Bavna/Bavin**.
- **Request front door**: create **two new iRequest forms** (B2B user, Azure RBAC groups) and **update the PUR form** to include **M365 roles, Entra ID roles, and Azure RBAC privileged groups** that will call SailPoint APIs.
- **Make a before/after-Christmas plan with milestones, handovers, and owners**; reduce distractions (e.g., Databricks) so Luke can finish HLD/LLD and SOPs.

* * *

## Key outcomes & decisions

- **Plan**: Produce a single, stakeholder-approved plan dividing work **pre-Christmas / post-Christmas**, with milestones, deliverables, owners, and explicit 2025+/“next year” handovers.
- **Ownership direction**: Work should **land in Security/Identity (Ian’s team)** rather than Code Foundation after the programme. **Simon Toland** remains SailPoint application owner; **Infosys** operates the application/onboarding workflow.
- **People alignment**:

    - **Paul Wheeler**—Bank-embedded SailPoint PS—owning **ITPAM and iRequest→SailPoint integration**, using **Bavna/Bavin’s** custom API work.
    - **Bavna/Bavin**—Custom SailPoint development already in place; will be leveraged by Paul.
    - **Infosys (Jay/Sean)**—Run SailPoint onboarding workflow (“app”) for **B2B users** and **Azure RBAC groups** and manage attestation projects.
    - **Kamal**—Finalize consolidated requirements pack for approvals.
    - **Luke**—Focus next 6–7 weeks to complete **HLD**, seed **LLD** placeholders, and finish **SOPs**.
- **Forms & catalog**: Build **two new iRequest forms** (B2B; Azure RBAC groups) and **update the PUR form** so selections for **M365 / Entra ID / Azure RBAC** trigger SailPoint API calls (no manual emails).
- **SOPs**: Identity team handover SOPs (11/12 drafts in progress) to be approved by **Frank & Shea** and stored in the Identity SharePoint (not a programme deliverable).

* * *

## Dependencies

- **ITPAM project** completion (enables iRequest integration).
- **SailPoint API customisations** (from Bavna/Bavin) already available and to be reused.
- **Infosys onboarding workflow** for new “apps” (B2B users & Azure RBAC groups).
- **Data feeds & infra** owned by **Ian’s** team (AD, SAP → SailPoint, directories, JML orchestration).
- **Programme resourcing**—avoid Luke being pulled into Databricks/other tasks until identity milestones are done.

* * *

## Risks & issues

- **Ownership ambiguity** post-programme → risk to continuity and auditability.
- **Requirement closure lag** → blocks HLD/LLD and Infosys onboarding.
- **Split responsibilities (Paul vs. Bavna/Bavin vs. Infosys)** require tight coordination to avoid gaps.
- **Form scope creep** if iRequest configuration vs. visible form fields aren’t separated cleanly.
- **Reputational risk** if milestones slip (“what was Razmi/Luke doing?”).

* * *

## Immediate action items

**Planning & governance**

- Draft and circulate the **single-page plan** (pre/post-Christmas, milestones, handovers, owners). **Owner: Colin (with Razmi).**
- **RACI** for SailPoint/IAM post-programme (Ian, Simon, Infosys, Security). **Owner: Razmi.**
- Schedule **alignment meeting with Simon Toland** to confirm ownership, iRequest forms/PUR updates, and ITPAM dependency. **Owner: Razmi.**

**Requirements → Design**

- Consolidate requirements into **one pack**, review (Razmi/Luke/Kamal), then obtain approvals from all impacted teams. **Owner: Kamal.**
- Finalise **HLD** and seed **LLD placeholders** (incl. assumptions and dependencies). **Owner: Luke (support: Razmi).**

**Forms & integration**

- Define scope for **two new forms** (B2B, Azure RBAC groups) and **PUR form update** (add **M365 roles, Entra ID roles, Azure RBAC privileged groups**; API-driven). Include UX sketch + behind-the-scenes config. **Owner: Razmi (input: Kamal, iRequest team).**
- Confirm **Paul Wheeler’s** integration plan and reuse of **Bavna/Bavin** components; publish interface contract and test plan. **Owner: Luke.**

**Infosys onboarding & attestations**

- Kick off with **Infosys (Jay/Sean)** using approved requirements + HLD as inputs to onboard the two “apps” and configure **attestation projects**. **Owner: Luke.**

**SOPs & transition**

- Complete **Identity SOPs** (11/12 drafts), obtain **Frank & Shea** approvals, store in Identity SharePoint; share completion note to programme. **Owner: Luke.**

* * *

## Open questions to resolve

1. **Final service ownership:** After the programme, who is the **single accountable owner** for B2B access governance and Azure RBAC review cadence—**Simon** (app), **Ian** (infra/feeds), or **Security** (policy & risk)?
2. **iRequest governance:** Who owns the **PUR + new forms** long-term (product owner, backlog, change control)?
3. **Testing window:** Exact **test timelines** (integration + UAT/attestation dry-runs) and whether testing is **this year vs. early next year**.
4. **JML boundaries:** Confirm **Infosys vs. Ian’s team** responsibilities for JML orchestration and data feed exceptions.
5. **Resource focus:** Can we formally **shield Luke** from Databricks until identity milestones (HLD, forms scope, SOPs) are done?

* * *

## Recommendations (quick wins)

- **Lock RACI + ownership** now to avoid handover drift; publish it with the plan.
- **Build a “request taxonomy”** in iRequest that clearly separates **M365 roles, Entra ID roles, Azure RBAC groups** to reduce confusion and approval errors.
- **Quality gates:** Add pre-UAT checklists (API contracts, role/entitlement mapping, attestation configuration) before Infosys onboarding begins.
- **Metrics to track:** time-to-approve, auto-provision rate (API vs. manual), attestation completion %, and exceptions rate; include in the handover pack.
- **Change narrative:** One-slide “why this matters” for stakeholders: fewer manual emails, faster JML, auditable approvals, and stronger B2B/RBAC controls.

* * *

### People & roles (for clarity)

- **Luke**: HLD/LLD, iRequest integration coordination, SOPs.
- **Razmi**: Overall plan, ownership/RACI, stakeholder alignment (Simon/Ian/Infosys), forms scope.
- **Kamal**: Consolidated requirements pack and approvals.
- **Paul Wheeler**: iRequest↔SailPoint integration (ITPAM), leveraging **Bavna/Bavin** customisations.
- **Bavna/Bavin**: SailPoint custom API work already delivered/ongoing.
- **Infosys (Jay/Sean)**: Operate SailPoint app, onboard “apps” (B2B, Azure RBAC), configure attestations.
- **Simon Toland**: SailPoint application owner; approves PS work; oversees Infosys.
- **Ian (Identity Mgmt)**: SailPoint infra & feeds; JML orchestration (with AD/SAP directories).
- **Frank & Shea**: Approvers for Identity SOPs.
- **Shona**: Tracking SOPs.