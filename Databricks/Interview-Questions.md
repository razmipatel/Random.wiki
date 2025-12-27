# Databricks Interview Questions & Evaluation Guide

Here is a focused interview pack for a 60-minute technical interview.

**At a glance:**
*   **11 questions total**
*   **Rough pacing:** ~4–5 minutes per question
*   **Each question includes:** Purpose + Strong / Good / Weak signals

---

## 1. Databricks “in anger” – real experience

**Question:**
“Can you walk me through the most recent project where you used Databricks as the main compute engine? What was the architecture and your role?”

**Purpose:** Validate hands-on, recent Databricks experience in a real programme.

*   **Strong signals**
    *   Names a **specific programme** (client, year, scope) with Databricks at the centre.
    *   Describes **workspace layout, data lake zones, jobs, notebooks, cluster policies**, and integrations (ADF, Event Hub, Power BI, etc.).
    *   Clearly distinguishes **their own responsibilities** (e.g. platform design, security model, landing zone integration).
*   **Good signals**
    *   Has worked with Databricks but in a **shared responsibility** model (e.g. platform designed by central team).
    *   Knows the components conceptually and can describe a sensible architecture.
*   **Weak / red flags**
    *   Talks only about **Synapse / SQL / ADF** and is vague on where Databricks was used.
    *   Can’t clearly separate **“what I did” vs “what the team did”**.
    *   Stays at marketing / buzzword level.

---

## 2. Placement in Azure landing zone & environments

**Question:**
“How would you design Databricks workspaces and subscriptions for a bank with multiple environments (Dev/Test/Pre-Prod/Prod) and multiple value streams?”

**Purpose:** Understand their view on isolation, subscriptions, and landing zone integration.

*   **Strong signals**
    *   Talks about **separate subscriptions** or at least **separate workspaces per environment**, often with a **central ‘Identity/Platform’ subscription**.
    *   Mentions **naming conventions**, **peerings/Private Link**, and **shared services** (logging, key vault, policy) across environments.
    *   Acknowledges **Prod vs Non-Prod** segregation, including RBAC and network boundaries.
*   **Good signals**
    *   Suggests separate workspaces per environment and value stream but is lighter on subscription boundaries.
    *   Understands the need for **clear tenancy of ownership** and **separation of duties**.
*   **Weak / red flags**
    *   Proposes a **single workspace** for all environments “to keep it simple”.
    *   No mention of **landing zone**, **management groups**, or **governance**.

---

## 3. Security & RBAC model

**Question:**
“How would you design role-based access and privileged access for Databricks in a regulated bank?”

**Purpose:** Test their thinking on platform vs data roles, least privilege, and PIM.

*   **Strong signals**
    *   Differentiates **platform roles** (workspace admins, platform ops) vs **data roles** (data owners, stewards, consumers).
    *   Mentions **Entra ID groups**, **PIM**, and possibly **custom RBAC groups** per domain/value stream.
    *   Talks about **least privilege**, separation of **Dev vs Ops**, and using **group-based access** rather than direct user assignments.
*   **Good signals**
    *   Recognises the need for RBAC at multiple layers and mentions at least Entra ID + Databricks permissions.
    *   Understands **no direct user admin** pattern, but may be light on PIM specifics.
*   **Weak / red flags**
    *   Wants to assign high privilege roles directly to **individual users**.
    *   No mention of **PIM, audit, or access reviews**.
    *   Confuses **workspace admin** with **data owner** responsibilities.

---

## 4. Unity Catalog, governance & data model

**Question:**
“How would you use Unity Catalog and Lakehouse zones (bronze/silver/gold) to govern data in Databricks?”

**Purpose:** Check governance maturity and ability to structure the Lakehouse.

*   **Strong signals**
    *   Maps **bronze/silver/gold** to **ingestion / curation / serving** with clear purpose and ownership.
    *   Positions **Unity Catalog** as the central governance layer for **metastore, catalogs, schemas, tables, permissions, and lineage**.
    *   Mentions concepts like **catalog per domain**, **schema per product/subject area**, and **principals tied to Entra ID groups**.
*   **Good signals**
    *   Understands bronze/silver/gold and that governance needs to be centralised.
    *   Has a high-level view of Unity Catalog but may lack deep detail.
*   **Weak / red flags**
    *   No awareness of Unity Catalog or treats it as “just another schema”.
    *   No strategy for **who owns what** or how to avoid data swamps.

---

## 5. Networking, VNet injection & Private Link

**Question:**
“How would you design networking for Databricks in our bank – including VNet injection, private endpoints, and egress control?”

**Purpose:** See if they truly understand secure deployment patterns.

*   **Strong signals**
    *   Describes **VNet injection**, **host/container subnets**, and **IP planning**.
    *   Mentions **Private Link** to storage, key vault, SQL; **Private DNS zones**; and **Azure Firewall / NSGs** to control egress.
    *   Calls out need to separate **control plane vs data plane** considerations and think about **egress whitelisting**.
*   **Good signals**
    *   Knows VNet-injected vs non-VNet-injected workspaces.
    *   Understands need to keep Databricks **off public internet** for data plane but may not go deep on IP/subnet sizing.
*   **Weak / red flags**
    *   Suggests running Databricks fully **public with no private endpoints** “for speed”.
    *   No mention of **DNS**, firewall, or egress in a banking context.

---

## 6. CI/CD & Infrastructure as Code

**Question:**
“How would you implement CI/CD and Infrastructure as Code for Databricks (workspaces, clusters, jobs, UC objects)?”

**Purpose:** Validate DevOps maturity and repeatability.

*   **Strong signals**
    *   Mentions **Git integration** for notebooks (Repos), **branching strategy**, **pull requests**, and **build/release pipelines**.
    *   Uses **Terraform/Bicep** to manage workspaces, cluster policies, UC objects, and possibly secrets/key vault.
    *   Has a clear **promotion model** across Dev–Test–Pre-Prod–Prod and avoids manual config drift.
*   **Good signals**
    *   Understands that Databricks resources should be **templated** and **versioned**, and at least talks about Terraform or ARM.
    *   Some notion of **environments mapped to branches or pipelines**.
*   **Weak / red flags**
    *   Heavy reliance on **click-ops in the portal**.
    *   No clear idea how to move artefacts from Dev to Prod beyond “export/import”.

---

## 7. Regulatory & PII handling

**Question:**
“How would you handle PII and regulatory constraints (e.g. GDPR) in a Databricks-based platform?”

**Purpose:** See if they can translate regulation into technical controls.

*   **Strong signals**
    *   Talks about **classifying data**, and using **column/row-level security, masking, tokenisation**, and **separate domains** for sensitive datasets.
    *   Mentions **encryption at rest and in transit**, **key management (Key Vault, CMKs)**, **audit logging**, and **access reviews**.
    *   Understands **data minimisation, purpose limitation**, and **retention policies** in the design.
*   **Good signals**
    *   Identifies need for **restricted zones**, limited access, and enhanced logging for PII.
    *   References past experience with GDPR in banks, even if not deeply Databricks-specific.
*   **Weak / red flags**
    *   Treats PII as “just another dataset”.
    *   No mention of **auditability**, **regulators**, or **data subject rights**.

---

## 8. Operating model & roles

**Question:**
“For a Databricks-based platform, what does a good operating model look like – who does what?”

**Purpose:** Assess whether they think beyond diagrams into day-2 operations.

*   **Strong signals**
    *   Describes clear roles: **platform team, domain teams, data owners/stewards, security, networking, IAM**.
    *   Talks about **onboarding processes, standards, runbooks, incident management, change control**, and **guardrails vs freedom** for domains.
    *   Mentions **access reviews**, lifecycle of projects, and how new use cases are onboarded.
*   **Good signals**
    *   At least distinguishes **central platform** vs **domain use cases** and notes need for shared standards.
*   **Weak / red flags**
    *   Focuses purely on **one-off project delivery**, with no thought of ongoing operations.
    *   “Everyone can do everything in the workspace” mindset.

---

## 9. Multi-cloud & strategic alignment

**Question:**
“Given your dual-cloud payments architecture experience, how would you prevent us from locking ourselves in if we used Databricks on Azure as our primary analytics platform?”

**Purpose:** Leverage their CV and test strategic thinking.

*   **Strong signals**
    *   Talks about **open formats (e.g. Delta, Parquet)**, **decoupling compute from storage**, and **avoiding cloud-specific tight coupling where not needed**.
    *   Mentions **data contracts / APIs**, and possible **patterns for cross-cloud replication** or DR.
    *   Understands that governance and **data model** matter more than just tools.
*   **Good signals**
    *   Conceptually understands that you should **avoid hard dependencies** on proprietary features unless there’s a deliberate trade-off.
*   **Weak / red flags**
    *   Either **ignores multi-cloud entirely** or suggests you can just “lift and shift everything later” without cost/complexity impact.

---

## 10. Scenario: end-to-end design

**Question (scenario):**
“Assume you’re leading the architecture for a new Databricks-based fraud/analytics platform for our bank. We need strict Prod/Non-Prod isolation, PII protection, batch + streaming, and integration with our existing security and logging stack. Talk me through your high-level design and top 5 decisions.”

**Purpose:** See how they synthesise everything.

*   **Strong signals**
    *   Gives a **structured answer**: landing zone & subscriptions → networking → security & IAM → data zones & UC → CI/CD & operations.
    *   Calls out a handful of **explicit trade-offs/decisions** (e.g. workspace split, UC vs legacy, IP ranges, cluster policy strategy).
    *   Links design choices to **risk reduction and regulatory comfort**.
*   **Good signals**
    *   Describes a coherent architecture but in less structured fashion, still covering most of: envs, security, data model, ops.
*   **Weak / red flags**
    *   Very high-level and generic (“we’d use Databricks, a data lake, and some pipelines…”).
    *   Missing key concerns: no mention of **security, networking, or governance**.

---

## 11. Stakeholder management & outcomes

**Question:**
“Can you describe a time you had to push back on a senior stakeholder about a data platform decision, and how you handled it?”

**Purpose:** Check they can navigate real bank politics and hold the line on good architecture.

*   **Strong signals**
    *   Concrete story from a major bank (e.g. Barclays, Nationwide, L&G) with **specific conflict** (e.g. security vs speed, cost vs resilience).
    *   Explains how they **framed the risk, presented options, built consensus**, and what outcome they achieved.
    *   Reflects on **what they learned** and how they’d approach it next time.
*   **Good signals**
    *   Reasonable example, maybe not perfect, but shows **communication, documentation, and escalation** skills.
*   **Weak / red flags**
    *   No examples, or stories where they **simply gave in** without challenge.
    *   Blames “the business” rather than showing **collaborative problem solving**.

---

## Suggested time split

*   **5 mins** – Intro & context (you outline your programme & expectations)
*   **35–40 mins** – Questions 1–10 (core technical & architectural)
*   **10 mins** – Question 11 + follow-ups on ways of working / culture
*   **5 mins** – Candidate questions & wrap-up