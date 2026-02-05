### Key outcomes

- **Test tenant confirmed**: Mike confirmed the **test tenant is OK to use freely** for testing (“do what you want”).
- **Two main workstreams**:

    1. **M365 compliance / groups provisioning via plugin + script testing**
    2. **iRequest replacement using Entra ID Access Packages + SailPoint + B2B invite form**
- **Near-term deadline**: Aim to **finish “compliance group provisioning requirements” by 13 Feb** to close off plugin requirements and update design documentation.

* * *

## Summary of the call (what was discussed)

### 1) Plugin / script testing (Mike + Razmi)

- Mike is using the **test tenant** and will **test the script today/tomorrow** across tenants.
- Razmi offered to **pair-test with Mike** if needed (Teams ping).
- Goal is to validate the **group provisioning / permissioning behaviour** (incl. compliance script permissions).

### 2) “MP5 groups” / Dev environment status (Ian dependency)

- There was a question whether **MP5 groups were deployed to the Dev environment**.
- Ellie asked; Ian hadn’t confirmed yet and has been busy.
- Action: Ellie has a separate **11:00 call with Ian** and will chase an update (or next weekly call if needed).

### 3) Requirements + documentation closure by 13 Feb

- Plan is to complete the **group provisioning requirements** before **13 February**.
- **Mike** to add/update these requirements in the **design document** so the solution is properly illustrated.
- After this, the team wants clarity on **what AIB/“AIDT” plan is next**, and whether any additional support is needed (noted that **Brian is away** and expected back **Monday**).

### 4) B2B form blocker (QuickLinks + SailPoint forms)

- A colleague (**Simon**) is struggling with **SailPoint forms + QuickLinks** for the **B2B invite flow** (this is **B2B**, but **not using the plugin**).
- **Mike offered to help** and Ellie plans to set up a short support call so Simon can get past the blocker.

**Proposed session times**

- Preferred: **today 15:30 UK time** (Mike free after 15:30).
- Backup: **tomorrow 12:00–14:00 UK time** window.

### 5) iRequest replacement progress (Access Packages + SailPoint)

- Ellie has been testing **Entra ID Access Packages** and documented the **end-user + admin experience** (presentation prepared).
- SailPoint was previously **aggregating Access Packages**, but Ellie needs to **re-check aggregation** now that users have started requesting packages (waiting on Ian / environment readiness).
- If the **B2B form works**, the approach becomes:

    - **Access Packages + B2B form** handle the flow
    - **No longer need iRequest** (team is happy with that direction)

### 6) Certification / aggregation next phase

- Next step after the iRequest replacement is **certification + aggregation design/approach**, expected to involve **Jer and Sean**, and consume more time with the wider team.

### 7) Secrets handling in Production (Ian)

- Ian wants to **“hash out” secrets in Production** and may grab Ellie for ~30 minutes to align (he’s testing moving the approach from Dev to Prod).

### 8) Access / onboarding admin items

- Someone noted they checked if a name was in the “GAL” (likely access/onboarding) and it **isn’t there yet**, so onboarding/access is still pending.
- Ellie offered to chase this to make collaboration easier.
- Once the plugin is ready, they can **update the plugin in Dev next week** (they still have access available for that).

* * *

## Actions & owners (crisp list)

- **Mike**

    - Continue **script testing** in test tenant (today/tomorrow).
    - Be available to support **B2B forms / QuickLinks** troubleshooting (from **15:30 UK**).
    - Update **design document** with finalized provisioning requirements.
- **Ellie**

    - Chase **MP5 group deployment status** with Ian (11:00 call / follow-up).
    - Coordinate **Simon + Mike** forms support call (today 15:30 UK if possible; otherwise tomorrow 12:00–14:00 UK).
    - Re-validate **SailPoint aggregation** of Access Packages now that requests exist.
- **Ian**

    - Confirm **MP5 groups** status in Dev.
    - Continue work on **secrets handling/migration** toward Production; align with Ellie as needed.
- **General / programme**

    - Align next steps with **Brian** once he’s back (**expected Monday**) on what’s next in the pipeline.

* * *

## Strategic questions to consider (for next call)

- Once the **13 Feb** provisioning scope is closed, what is the **next “definition of done”** for the plugin work (UAT? deployment gates? BAU handover)?
- For the **iRequest replacement**, what’s the **minimum evidence** AIB needs (screenshots, logs, SailPoint aggregation proof, audit trail) to sign it off?
- On **B2B forms**, do we need a **standard pattern** (templated form + QuickLink config) to reduce repeated troubleshooting across teams?