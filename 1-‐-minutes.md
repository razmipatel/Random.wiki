## 🔑 Key Highlights

- HLD work is progressing across regions, with updates starting in Australia.
- Strong emphasis on **preserving design traceability** (no edits to ratified designs).
- Failure scenario planning is underway, but requires **leadership alignment before expansion**.
- Preparation for **build phase alignment** will begin next week.
- Some design decisions (e.g., policy ownership) are **deferred to LLD stage**.

* * *

## 📊 Workstream Updates

### 1. HLD Progress

- **Australia region**: HLD work initiated with key design inputs being added.
- Team members (including you) are planning to:

    - Review existing HLDs
    - Create **new versions (copies)** rather than modifying approved designs

👉 **Important governance point:**

- Do **not modify ratified HLDs**
- Always duplicate pages to maintain:

    - Auditability
    - Traceability
    - Compliance integrity

* * *

### 2. General Team Progress

- Ongoing work on:

    - Design documentation
    - Architecture diagrams
- No major blockers reported across the team

* * *

### 3. Failure Scenarios & DR Design

- A discussion paper on **failure scenarios** has been produced
- Key areas highlighted:

    - Global dependencies (e.g., DNS, Front Door)
    - AKS failover limitations
    - Reduced functionality in DR scenarios (not full active-active)

👉 Key message:

- Solution is **not full parity failover**
- Stakeholders must understand **trade-offs and limitations**

#### Next Steps:

- Share document with team
- Align with leadership for:

    - Scope clarity
    - Explicit agreement on limitations
- Avoid deep expansion until leadership sign-off

* * *

### 4. Transition Towards Build Phase

- Plan to:

    - Start aligning HLD → LLD → Build activities
    - Bring additional stakeholders (e.g., Mustafa) into discussions
- Objective:

    - Ensure **parallel readiness** across design and implementation

* * *

### 5. Policy & Ownership (Open Item)

- Question raised on:

    - Ownership of policies (e.g., diagnostics, monitoring, connectivity)

👉 Outcome:

- Deferred to **LLD phase**
- Expect:

    - Policy refinement driven by detailed design
    - More clarity once architecture matures

* * *

### 6. Documentation & Structure Challenges

- Some confusion around:

    - Confluence page structure
    - Placement of connectivity documentation

#### Action:

- Marcel to support:

    - Creating / organising new pages
    - Ensuring consistent documentation structure

* * *

## ⚠️ Risks & Considerations

- **Traceability risk** if HLDs are edited instead of versioned
- **Expectation mismatch** on DR capabilities (especially AKS/global services)
- **Unclear ownership** of policies (temporary gap)
- **Documentation fragmentation** across teams

* * *

## ▶️ Immediate Next Steps

- Review and duplicate HLDs before making updates
- Share and review failure scenario paper
- Align scope with leadership before expanding design
- Begin preparing for LLD-driven decisions
- Improve Confluence structure for shared contributions

* * *

## 💡 Strategic Thought Starters

- How will you **enforce HLD version control** across distributed teams (process vs tooling)?
- Should failure scenarios be tied to a **formal risk acceptance framework** (e.g., sign-off per service like AKS)?
- Do you want to introduce **design guardrails** now (e.g., “DR capability tiers”) to avoid rework in LLD?