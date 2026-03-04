## Key takeaways

- AIB is moving from **single-region (North Europe)** to **multi-region**, with **Sweden Central** the preferred secondary region.
- The immediate goal is to **finalise a small set of “by end of week” decisions** so design work can start next week without delay.
- Target direction is **warm-standby / active-passive**, with the **hub and core connectivity always on**, and workloads scaled down in the secondary region.
- Microsoft introduced a structured **multi-region “VVD/BVD” engagement** (typically 4 sessions) but agreed to **prioritise AIB’s urgent decision deadlines this week**, then run the broader sessions afterwards.

* * *

## Purpose of the call

- **Kick-off / alignment** on multi-region expansion and stakeholder mobilisation.
- Confirm **scope boundaries** (what’s in/out).
- Agree the **critical decisions** needed **by Thursday (ideal)** / **Friday latest** for leadership updates and the “plan-on-a-page”.

* * *

## Scope and assumptions discussed

**In scope (current assumption):**

- “Mobile 4” platform services (except explicitly excluded items), including:

    - **Connectivity hub** (warm standby components, connectivity, security layers)
    - **Workload landing zones** (Mobile 4 largely AKS-based)
    - Supporting platform components (examples mentioned: ACR, Key Vault, observability platform on VMs, load balancers, etc.)
    - IAM/security elements and core connectivity services noted as part of the broader architecture conversation

**Out of scope:**

- **Meniga** (explicitly out)
- **DNA workloads including Databricks** (explicitly out)
- Some ambiguity remained around **SQL/“SeCo database”** (“follow-up conversation”; assumption parked)

**Operating model intent:**

- **Primary remains North Europe**
- **Secondary is Sweden Central**
- **Warm standby**: hub and core services running; application/workloads scaled down but able to scale up during failover.

* * *

## Decisions required by end of this week

1. **Secondary region confirmation**

    - Sweden Central is effectively the front-runner; Keith has already done a comparative assessment (Italy, West Europe, etc.).
    - Ask to **reuse existing analysis** and avoid restarting the evaluation.
2. **Connectivity / ExpressRoute direction**

    - How Sweden Central will be connected (circuits, gateways, routing, resiliency design).
    - Discussion hinted at **cross-connect / resilient links** patterns and the need to define behaviour during failures.
3. **Replication / resilience strategy**

    - Confirm the architecture approach: **warm standby vs other models** (pilot light / active-active were referenced, but warm standby was the current direction).
    - Tie this to **RTO/RPO expectations** and cost trade-offs.
4. **Ingress / traffic management direction (if time allows)**

    - Clarified it’s **not “Akamai vs Front Door”** — they **co-exist** today.
    - Need to define **failover behaviour** and “who switches what” in a regional outage scenario.

**Additional topic raised (not to block this week):**

- **Log Analytics / monitoring strategy** across regions was raised as a nuance area but not addressed in detail in this call.

* * *

## Non-functional targets and constraints captured

- Primary drivers for multi-region:

    1. **Capacity constraints in North Europe** (risk reduction)
    2. **Disaster Recovery / resilience** for a service described as **critical national-scale** (serving a large portion of Ireland’s population).
- **RTO** stated as **4 hours** for “Mobile 4 overall” (not just infra).
- Availability discussion referenced a recent “composite” figure around **~99.86** (with historic references in the 99.9–99.95 range).
- Expectation stated: **secondary region should be at least the same availability**, ideally improved as a result of multi-region.

* * *

## Microsoft “VVD/BVD” engagement overview (what they offered)

- Expected outcomes:

    - **Active-passive multi-region HLD direction**
    - **Service configuration guidance**
    - **Defined BCDR strategy + test plan**
    - Guidance to move into production
- Typical structure (flexible, not necessarily consecutive days):

    1. Optional education session (multi-region concepts)
    2. Review of prior reliability findings / recommendations
    3. Implementation planning (needs engineers + service owners)
    4. BCDR strategy + close-out

AIB’s response: **focus first on this week’s key decisions**, then schedule the structured sessions next week onward.

* * *

## Actions and owners

- **AIB**

    - Provide/confirm the **component inventory** (services deployed, region-bound classification) as the baseline for what must be replicated and what doesn’t.
    - Keep leadership deliverables on track: decisions **by Thu EOD (ideal)**, refinement **Fri**, submit **Fri COB**.
    - Use **Satish as the coordination proxy** for questions and SME mobilisation.
- **Microsoft**

    - Miriam + Akim to propose **session plan/availability** and align to AIB timelines.
    - Leverage **Keith’s existing papers/analysis** (region assessment, components scoping refinements).
    - Bring guidance specifically on:

        - **ExpressRoute architecture** to Sweden Central
        - **Ingress/failover patterns** with Akamai + Front Door
        - Multi-region + multi-zone best practice considerations and trade-offs
- **Connectivity SME**

    - Ramesh identified as a helpful contact for ExpressRoute discussion, but noted that AIB networking leads (e.g., Niall/Mark referenced) will be primary.

* * *

## Risks / open points to track

- **SQL / database scope** not fully resolved.
- **Log Analytics / monitoring multi-region approach** acknowledged as nuanced and pending.
- Need clarity on **multi-region + multi-zone** expectations and cost implications (acknowledged that multi-zone in both regions may increase cost materially).
- **Failover responsibility model** (what auto-fails over via Akamai/Front Door/DNS vs what is manual/operational) needs an explicit decision path.

* * *

## What “good” looked like by the end of the call

- Everyone aligned that this is **top priority**, teams are mobilised.
- Clear focus: **lock decisions this week** (region, ExpressRoute approach, replication model; ingress if possible), then proceed into deeper design sessions next week.