## Key Points Summary

### 1. Commercial & PO Structure

- Initial PO (£57,960 / 20 days) caused ambiguity.
- Work will now be split into **two separate POs** to maintain:

    - Clear demarcation of **SailPoint work for Ventosis vs ATSL**.
- Alignment achieved across stakeholders after initial concern.

* * *

### 2. Project Phases & Status

- **Defined phases:**

    1. Proof of Technology – *Completed*
    2. Planning & Design – *Current*
    3. API Development – *In progress (SailPoint)*
    4. Provisioning Delivery
    5. Orchestration Delivery (I-Request)
    6. Integration Testing (CO-I)
    7. Handover

* * *

### 3. Governance & Partner Onboarding

- Partner onboarding assumptions (e.g. Globant) **require validation**.
- Clarity needed on:

    - Ownership of onboarding/offboarding
    - Access approvals
    - Contract extensions and terminations
- Governance must align with **attestation, certification, and compliance frameworks** (e.g. DORA).
- Identity lifecycle governance is in scope (privileged + standard account correlation).

* * *

### 4. Technical & Environment Considerations

- New **SailPoint connector** being built (separate from existing), deployed in Dev.
- Supports:

    - B2B user provisioning
    - Group management via APIs
- Strong separation required between **Dev / Pre-Prod / Prod**.
- Provisioning must be disabled in non-prod via **parameterised builds**.
- Orchestration (I-Request) dependency pending from KTSL.

* * *

### 5. Documentation & Requirements

- Two key documents:

    - **Requirements Table** (Kamal) – APIs, orchestration, technical inputs
    - **HLD** (Razmi) – phased architectural overview
- Documents need **alignment and standardisation**, especially headings and requirement types.

* * *

### 6. Team Alignment

- Core contributors: Ian, Sean, Kamal, Razmi.
- SailPoint, KTSL, PS, and Infosys involved across:

    - Provisioning
    - Integration
    - Governance
- Developer already active in Dev; further walkthroughs planned.

* * *

### 7. Next Steps

1. Schedule working session with Ian to align planning and requirements.
2. Define clear roles and responsibilities per phase (esp. Governance).
3. Review and refine initial plan with realistic timelines.
4. Run requirement workshops with SailPoint, KTSL, and SMEs.
5. Finalise requirements → align HLD → progress to LLD and delivery planning.

* * *

### 8. Risks & Considerations

- Risk of progressing delivery with **incomplete governance design**.
- Current timelines appear **optimistic**.
- Formal **partner onboarding lifecycle** still undefined and critical.