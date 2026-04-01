### **High-Level Summary – Logging & Monitoring (Multi-Region)**

**1. Core Architecture Approach**

- Multi-region setup will **mirror existing North Europe design into Sweden Central**
- Key components duplicated:
    - **Log Analytics Workspaces (regional)**
    - **Event Hubs (regional)**
- Design is largely **“replicate + minimal change”**, with Entra ID logs as the main exception

* * *

**2. Log Segmentation Strategy**

- Two distinct log pipelines:
    - **Security logs → Event Hub → QRadar (SIEM)**
    - **Operational logs → Log Analytics (local, regional)**
- Diagnostic settings configured to **send logs to both destinations in parallel**

* * *

**3. QRadar Integration Model**

- **QRadar pulls logs exclusively from Event Hubs** (not Log Analytics)
- Integration will be:
    - **North Europe (primary) active**
    - **Sweden Central (secondary) passive until failover**
- Requires:
    - Replication of Event Hub config
    - Token/connection setup for Sweden
    - SOC team configuration on QRadar side

* * *

**4. Failover Strategy (Key Design Decision)**

- **Manual failover model**
    - SOC team disables primary Event Hub
    - Enables secondary (Sweden) Event Hub
- **QRadar acts as control plane** for switching ingestion
- Trade-offs:
    - ✅ No data loss
    - ⚠️ Acceptable **log duplication during failover**
    - ⚠️ Possible **duplicate alerts/incidents**

* * *

**5. Entra ID Logs (Special Case)**

- Global service → requires **dual-region streaming**
- Logs sent to:
    - Both **Event Hubs**
    - Both **Log Analytics Workspaces**
- However:
    - **Only one Event Hub actively consumed at a time** (to limit duplication)

* * *

**6. Resource & Diagnostic Logs**

- **Region-specific behavior (clean separation):**
    - Each region sends logs to its **own Event Hub + Log Analytics**
    - QRadar pulls from both regions in parallel
- No duplication issues due to **resource locality**

* * *

**7. Retention & Duplication Considerations**

- Default Event Hub retention = **7 days**
- Plan to reduce (e.g. **~36–48 hours**) to:
    - Limit duplication window
    - Align with **RPO (~24 hours)**
- Short-term approach: **keep defaults, optimise later**

* * *

**8. Additional Integrations**

- **Interlink / OpsBridge (on-prem):**
    - Region-specific routing (no duplication concerns)
- **Splunk / other integrations:**
    - Expected to be replicated in Sweden if in scope
- **ExpressRoute used for connectivity** (no proxy dependency)

* * *

**9. Out-of-Scope / Legacy Items**

- Legacy Log Analytics / Arc integrations:
    - Remain unchanged
    - **Not included in multi-region design**
- SQL/Guardium-related logging:
    - Explicitly **out of scope for this phase**

* * *

**10. Delivery Strategy**

- Focus on **rapid deployment using existing patterns**
- Accept short-term compromises (manual failover, duplication)
- Plan for **post-deployment optimisation phase**

* * *

### **Key Takeaways**

- Simple **duplication-based multi-region logging design**
- **Event Hub = central integration point for SIEM (QRadar)**
- **Manual failover with accepted duplication** is a deliberate trade-off
- **Clear separation of security vs operational logging pipelines**
- Minimal redesign required → **accelerates delivery**