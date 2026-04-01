## 🔹 Overall Progress

- Continued steady progress across **LLD development and build activities**.
- No major blockers reported across teams.
- Focus remains on **finalising designs and progressing implementation in parallel**.

* * *

## 🔹 Key Workstreams

### Monitoring & Logging

- Initial **use cases defined**; pending internal review before finalisation.
- Ongoing refinement and alignment across stakeholders.

### DNS Design

- DNS use cases and challenges discussed.
- **Validation session with Microsoft scheduled** to confirm approach.
- Target to finalise DNS design imminently.

### Identity / Service Principals

- **Service principals created for Sweden subscriptions**.
- Work underway to **retrofit North Europe with region-specific service principals**.
- Increasing demand for service principals (including security use cases).

### Networking & Connectivity

- Progress on **ExpressRoute, firewall changes, and pipeline setup**.
- Pending decisions around **DNS architecture (Corp vs Custom DNS)**.
- Additional internal session required before engaging Microsoft further.

### Logging / SIEM (Splunk)

- Splunk workstream is **behind schedule**.
- Ownership reassigned to accelerate **design and vendor engagement**.
- Some **unclear overlapping activities** (Splunk cloud vs enterprise connectivity) need clarification.

* * *

## 🔹 Licensing & Commercial Considerations

- **Workload identity licenses exceeded** → additional licenses required.
- **Checkpoint management license limit reached** (lab environment).
- Temporary use of **evaluation licenses** to avoid blocking progress.
- Commercial discussions required but **no immediate delivery impact**.

* * *

## 🔹 Testing Strategy

- Dedicated support introduced:
    - **Mustafa leading multi-region test strategy** (leveraging Chaos Studio experience).
- Alignment between **test strategy and build activities** planned over next 2 weeks.

* * *

## 🔹 Governance & Design Approach

- Shift in presentation strategy:
    - Creation of a **“binder page” summarising key multi-region decisions**.
    - Deep links to detailed HLDs instead of presenting all individually.
- Potential selective deep dives (e.g., AKS) depending on audience.

* * *

## 🔹 Risks / Actions

- Need to:
    - Accelerate **DNS and networking decisions**
    - Clarify **Splunk architecture ownership and scope**
    - Monitor **license consumption (identity + network tooling)**
    - Coordinate **cross-team dependencies (networking, security, Microsoft engagement)**

* * *

## 🔹 Key Takeaway

- Programme is **on track with no critical blockers**, but:
    - **Design finalisation and cross-team alignment** (DNS, Splunk, networking) are the main focus areas.
    - **Licensing and governance coordination** are emerging operational considerations rather than blockers.

* * *

## 🔍 Strategic Reflection (for you)

Given your identity lead role:

- Are you comfortable with **service principal sprawl** vs moving toward **managed identities + workload identity federation**?
- Do you want to introduce **governance controls (naming, lifecycle, ownership, PIM for SPs)** now before scale increases further?
- Should identity be more tightly coupled with **test strategy (e.g., failover identity scenarios, token continuity, MI behaviour across regions)?**