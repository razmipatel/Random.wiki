## 🔑 Key Takeaways

- **HLD progress broadly on track** across teams; most areas nearing completion or in review.
- **Key risks / decisions emerging**around:
    - Key Vault secret replication strategy (Sweden consistency)
    - Service Principal (SP) automation approach (manual vs automated)
    - DNS architecture changes (resolver path + firewall dependency)
    - Logging architecture (active-active ingestion + duplication handling)
    - Licensing gaps (Checkpoint gateway management limits)
- **Several design decisions still not finalised** (Terraform state strategy, SP automation, DNS flow).

* * *

## 🧩 Workstream Updates

### 1. Secrets / Key Vault / DevOps

- Ongoing work on **secret replication strategy to Sweden**.
- Workshop scheduled with stakeholders (Trevor / Stewart) to align approach.
- Need to define:
    - How secrets remain consistent cross-region
    - Pipeline-based vs native replication approach

👉 **Risk:** Inconsistent secrets during failover if not standardised.

* * *

### 2. Service Principals (IAM)

- **Open design question:**
    - Automated SP creation via an **Identity SP + Key Vault**
    - OR continue **manual SP provisioning** for regional deployments
- Current status:
    - Automation model tested in lab
    - Production approach **not yet confirmed**
- Awaiting confirmation before updating IAM HLD

👉 **Key dependency:** Alignment with security + DevOps teams  
👉 **Design implication:** Impacts least privilege, auditability, and scale

* * *

### 3. Networking / DNS

- Confirmed approach:
    - **Regional Private DNS resolvers** (North Europe + Sweden)
    - **Independent per region with failover capability**
- Required change:
    - DNS flow must shift:
        - ❌ Direct VNet → Private DNS
        - ✅ VNet → Firewall → DNS Resolver
- **Azure Firewall becomes mandatory in DNS path**
- Infoblox:
    - Considered but **ruled out (too complex / time-consuming)**
    - Remains **strategic future state**, not impacted by Sweden expansion

👉 **Action:** Align final DNS design internally before Microsoft discussion

* * *

### 4. Terraform / Deployment Design

- **Unresolved decision:**
    - Single TF state file vs **per-region state files**
- Still under discussion from a code perspective

👉 **Trade-off:**

- Single state → simpler but riskier in DR
- Split state → better isolation but more complexity

* * *

### 5. Checkpoint / Security Licensing

- Issue identified:
    - Current **gateway management license supports 10 gateways**
    - Sweden expansion exceeds this
- Proposal:
    - Upgrade to **~25 gateway capacity**
    - Include in existing licensing discussions

👉 **Risk:** Operational bottleneck if not resolved before scale-out

* * *

### 6. Monitoring & Logging

- HLD for monitoring:
    - **Lightweight scope** (compute + integrations)
    - No major blockers
- Logging architecture:
    - Push towards **active-active log ingestion (both regions)**
    - Focus on:
        - Entra ID sign-in logs
        - Security logs
- Requirements:
    - **&lt;15 min latency for SOC use cases**
    - Dual-region ingestion → **duplication challenge in SIEM (QRadar/Curator)**

👉 **Key challenge:** Handling duplicate events downstream  
👉 **Capacity concern:** Increased ingestion → potential licensing impact

* * *

### 7. Event Hub / SIEM Integration

- Plan:
    - **Separate Event Hubs per region**
    - Logs forwarded to central SIEM (Curator / QRadar)
- Open question:
    - How to handle **duplicate log streams**

* * *

## 📊 Overall Status

- **Green / On track:** Most HLDs nearing completion
- **Amber items (design decisions pending):**
    - SP automation model
    - DNS flow finalisation
    - Terraform state strategy
    - Logging duplication handling
- **Red risk (if delayed):**
    - Licensing (Checkpoint)
    - Secret replication consistency

* * *

## 🎯 Suggested Focus Areas (Strategic)

Given your IAM/security ownership, the critical areas to drive:

1. **Formalise SP Strategy**
    - Push for automation with guardrails (Key Vault + scoped permissions)
    - Ensure audit + rotation model is defined
2. **Define Secret Replication Pattern**
    - Pipeline-driven replication with validation
    - Avoid manual sync or region drift
3. **Influence Logging Design**
    - Ensure:
        - No SOC visibility gaps during failover
        - Clear duplication handling (hashing, correlation IDs, or SIEM rules)
4. **Challenge TF State Design**
    - Strong case for **region-isolated state** in DR scenarios

* * *

## 💡 Questions to Drive Next Discussion

- Should **SP creation be fully automated but gated via PIM/JIT approval** to balance control and scale?
- Do we need a **standardised secret replication framework** (e.g., pipeline + versioning + validation)?
- How will SOC differentiate **duplicate vs legitimate cross-region events**?
- Are we comfortable with **firewall dependency in DNS path** from a resilience perspective?