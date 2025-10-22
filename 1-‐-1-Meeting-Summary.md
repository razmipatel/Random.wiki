# Summary (TL;DR)

- **Scope:** Accenture owns the **Databricks platform build to the Bronze layer** (networking, security, storage, workspaces, Unity Catalog). **Data engineering/ML beyond Bronze is out of scope.**
- **Status:** Core networking issues fixed (DFS Private Endpoint/DNS added); **manual ingestion to Bronze is working** in lower envs; **Auto Loader not yet implemented**; **workspace access still blocked** pending firewall/VDI.
- **Need:** Clear, **repeatable ingestion patterns** (near-real-time, batch, ad-hoc) that all **land in a controlled landing zone → ADLS Bronze** across **Dev/Test/Prod** with Medallion structure.
- **Risks:** Early skills gap on Databricks, mixed manual/terraform deployments, unclear ingestion requirements, and client perception.
- **Decision/Plan:** Run **two streams in parallel**—(1) **Engineering** (Auto Loader + pipelines + Terraform) and (2) **Architecture** (landing zone design, Unity Catalog/ACLs, env topology)—and **prove one full E2E pattern in Dev** before scaling.

* * *

## Context

- **Client:** AIB (major Irish bank). Accenture is a strategic partner; Databricks platform is the next work package to enable fraud/AML and other analytics.
- **Accenture remit:** From “heavy-lift infra” (networking, Private Link, firewalls, storage, Databricks workspaces, Unity Catalog, IAM) **up to data reliably landing in Bronze**. **Transformations to Silver/Gold and ML/engineering are AIB’s**.

## Current State & Progress

- **Networking:** Resolved inability to mount external storage due to **missing DFS Private Endpoint/DNS**; Microsoft support confirmed fix.
- **Environments:** **Dev and Test exist** (no Pre-Prod). Bronze/Silver/Gold containers exist; **no automated Bronze→Silver→Gold yet**.
- **Ingestion (Dev/Test):** Business can **manually drop files** to **Blob “landing zone”**; team **manually loads to Bronze**. **Auto Loader not set up**.
- **Access:** Team has **Databricks Account Console** access but **cannot access workspaces** due to firewall constraints on admin VDIs (expected to be opened).
- **IaC:** Intended Terraform deployment, but **some components were created manually** due to deployment challenges.

## Target Ingestion Patterns (to be standardized)

1. **Batch (near-real-time not required):**  
Source (Confluent Cloud or Teradata/EDW via ADF) → **ADLS Landing** → **Bronze** → (AIB-owned pipelines to Silver/Gold).  
Orchestrate with **ADF** calling **Databricks notebooks** on a schedule.
2. **Streaming / Near-Real-Time:**  
**Kafka/Confluent connectors → Databricks Structured Streaming** → Bronze (Delta) → downstream as required.
3. **Ad-hoc (business file drops):**  
**Blob “landing zone”** for users → **Databricks Auto Loader** → Bronze.  
(Keeps users away from internal ADLS containers.)

> 
> **Non-negotiable:** All three patterns **converge on Landing → Bronze** in **each environment**, following the **Medallion architecture**.

## Key Issues/Gaps

- **Workspace access** not yet granted → blocks Unity Catalog setup, cluster policies, and ACL validation.
- **Auto Loader** not configured in Dev/Test.
- **Requirements clarity:** Degree of **near-real-time vs batch** and confirmed **Kafka topics/config** still pending.
- **Governance:** Unity Catalog **roles/ACLs**, groups, and data ownership model need definition and implementation.
- **Terraform debt:** Manual resources drift from desired state.

## Agreed Approach / Decisions

- **Two parallel workstreams:**

    - **Engineering stream** (led with Isha + pair with Vibe/George): implement **Auto Loader**, **ADF→DBX** batch pipelines, fix **Terraform**, and prove E2E flow.
    - **Architecture stream** (Marcus/Ajay + Razmi, Sachin): **landing zone structure**, **env topology**, **Unity Catalog/ACLs**, **networking standards**, and **access model**.
- **Prove one E2E slice in Dev first:** Ad-hoc pattern (Blob → Auto Loader → Bronze) end-to-end, then add batch and streaming variants.
- Bring in a **Unity Catalog ACL specialist** to accelerate catalog, permissions, and lineage setup.

## Action Items (owners / outcome)

1. **Unblock workspace access** (Network/SecOps + AIB)

    - Open required egress/ingress to Databricks workspaces for admin VDIs.
    - Outcome: Team can configure UC, clusters, jobs.
2. **Unity Catalog baseline** (Razmi + UC specialist)

    - Create **metastore**, **workspaces linked**, **catalogs/schemas** per env, **SCIM group sync**, **cluster policies**, **Table ACLs/Volumes**, and **external locations** with **Key Vault**-backed creds.
    - Outcome: Governed data plane with least privilege.
3. **Auto Loader (ad-hoc pattern) in Dev** (Isha + Engineering)

    - Configure **Auto Loader** from **Blob landing** (cloudFiles) to **Delta in Bronze**; checkpointing; schema evolution; file notification (ABFS or queue).
    - Outcome: Automated ingestion on file drop.
4. **Batch pipeline (Confluent/Teradata → Bronze)** (Isha + AIB DE team)

    - **ADF pipelines** that call **Databricks notebooks**; schedule + retry; idempotency; data quality checks (expectations).
    - Outcome: Repeatable batch ingestion.
5. **Streaming POC** (Engineering + AIB SME)

    - Confirm **Kafka topics/config**, bootstrap/brokers, auth; implement **Structured Streaming** to Bronze with **checkpointing**.
    - Outcome: Validated near-real-time path.
6. **Terraform alignment** (Engineering)

    - Capture existing resources; define **state import**; implement **workspace, UC external locations, PE/DNS, storage** modules; CI/CD.
    - Outcome: Reproducible infra, no drift.
7. **Operating model & RACI** (Architecture)

    - Define roles (**Workspace Admin, Data Steward, Data Engineer, DS/Analyst**), PIM/JIT access, change controls, and break-glass.
    - Outcome: Clarity for day-2 operations and audits.

## Risks & Mitigations

- **Skills/knowledge gaps → delivery risk**

    - *Mitigate:* UC expert, paired work, reference patterns, E2E slice first.
- **Manual vs IaC drift**

    - *Mitigate:* Prioritize Terraform import and guardrails.
- **Unclear real-time need**

    - *Mitigate:* Confirm SLA/latency per use case; choose pattern accordingly.
- **Client perception**

    - *Mitigate:* Time-boxed milestones, show quick wins (Auto Loader in Dev), transparent risk log.

## Open Questions (to close with AIB)

1. **Latency/SLA per use case:** Which datasets require **near-real-time** vs **hourly/daily**?
2. **Kafka details:** Topic names, partitions, schema registry, auth method (SASL/OAuth), network path.
3. **Ad-hoc uploads:** Confirm ongoing need and expected **file formats/volumes**.
4. **Data governance:** Data owners/stewards per domain; **PII classification** and masking needs at **Bronze**.
5. **Prod topology:** Final stance on **Pre-Prod** vs **Test-only** ahead of Prod cutover.

## Quick Recommendations (security & platform hygiene)

- **Private Link everywhere** (control+data plane), **deny-public-network-access** on storage, and **separate subnets** per workspace tier.
- **Unity Catalog as the single point of access control**; prefer **Table ACLs/ABAC** over storage ACLs; use **external locations + storage credentials** backed by **Key Vault**.
- **Cluster policies** to lock down runtimes, node types, init scripts, and egress; **service principals with PIM/JIT** for admin roles.
- **Delta + expectations** for data quality at ingestion; **checkpointing** for Auto Loader/streaming; **lineage** via UC.
- **Observability:** Enable **diagnostic logs** (workspace/audit), **SQL/UC audit**, and route to **Log Analytics/SIEM**.

* * *

### Suggested next milestone (1–2 weeks)

**Deliver a working Dev E2E for the ad-hoc pattern:**  
Blob Landing → Auto Loader → Delta Bronze (governed by UC) → validated access for Data Engineer & Analyst personas.  
Then layer **Batch** (ADF→DBX) and **Streaming** (Kafka→DBX) as the next two increments.