**Summary**  
The call focused on shaping the **high-level ELZ design** for a **secondary Azure region in Sweden Central**, with an emphasis on resilience, regional service design, and identifying gaps that need deeper technical follow-up. The team confirmed several key architectural decisions, including **Sweden Central as the secondary region**, a **warm standby model**, and a pattern where **platform subscriptions span both regions** while **workload subscriptions remain region-specific**. Most of the remaining discussion centred on how to handle regional dependencies for shared services such as **Terraform state, Key Vault, ACR, Log Analytics, Event Hubs, DNS, and monitoring**.

### Key decisions agreed

- **Sweden Central** is the agreed **secondary region**.
- The overall design approach is **warm standby**:

    - Full but scaled-down functional footprint in the secondary region.
    - Initial scope is focused on **pre-prod and prod for M4**.
- **Global VNet peering** will be used initially to provide connectivity between **North Europe and Sweden Central** over the Microsoft backbone.
- **ExpressRoute** will also be extended to the second region, although this may lag behind the initial setup.
- **Platform subscriptions** such as **connectivity, identity, and management** will **span both regions**.
- **Workload subscriptions** will be **separate per region**, for example one set in North Europe and equivalent subscriptions in Sweden Central.
- The group agreed that **every design choice must be tested against a North Europe outage scenario**.

### Main technical themes discussed

**1. Terraform state and global resources**  
A major concern was raised around **Terraform state placement**, especially for **global services** like **Front Door** and **DNS**. The issue is not whether the global service itself remains available, but whether the team would still be able to **make configuration changes during a North Europe outage** if the Terraform state or related resource definitions are tied to North Europe. This was flagged for a **dedicated follow-up workshop**, likely with Microsoft input.

**2. DNS**  
DNS was recognised as a **global service**, but the current implementation and future direction still need more work. There was discussion about the current tactical DNS solution, likely involving **Azure Firewall and Infoblox**, and whether this should be revisited as part of the multi-region design. No final design decision was taken here.

**3. Azure Key Vault**  
There is **no native cross-region replication option** for their chosen setup because **Sweden Central is not the paired region** for North Europe. The direction of travel is:

- Use **separate Key Vaults per application and per region**.
- If secret synchronisation is needed between regions, it will have to be **engineered manually**, likely via **pipeline-based automation**.
- Microsoft recommended caution here to avoid introducing **sync drift** or an unnecessarily broad **blast radius**.

**4. Azure Container Registry (ACR)**  
Unlike Key Vault, ACR has a more straightforward path:

- **Geo-replication** is available natively.
- The ACR in North Europe can replicate to Sweden Central.
- The understanding from the call was that this is an **active-active style capability**, not just a passive backup copy.
- A follow-up question was raised to confirm exactly how releases behave if North Europe is unavailable.

**5. Log Analytics**  
The agreed direction was:

- Create a **second Log Analytics workspace in Sweden Central**.
- Resources in Sweden Central should send logs to the **local regional workspace**, rather than backhauling to North Europe.
- This avoids unnecessary cross-region traffic and aligns better with resilience and operational clarity.
- Existing downstream integrations, such as SIEM forwarding, will need separate consideration.

**6. Azure Monitor / AMBA**  
AMBA and monitoring policy inheritance were discussed:

- The existing **management group policy model** should continue to work across both regions.
- However, **diagnostic settings, action groups, alert processing rules, and forwarding logic** will need to be made **region-specific**.
- That means separate policy targeting so that:

    - North Europe resources send telemetry to North Europe services.
    - Sweden Central resources send telemetry to Sweden Central equivalents.

**7. Defender for Cloud**  
No major regional issues were identified:

- **Defender for Cloud is enabled at subscription level**, not per region.
- The service is effectively centrally managed by Microsoft.
- The only requirement is to ensure the necessary Defender plans remain enabled through policy.

**8. Event Hubs**  
The conclusion was similar to Log Analytics:

- Sweden Central will need its **own Event Hubs namespace**.
- Diagnostic settings and policies must be updated so Swedish resources send events to **Sweden-local Event Hubs**.
- Existing downstream integrations will need to be recreated or mirrored for the second region.

**9. Storage accounts**  
Storage was left partly open and split into two concerns:

- General storage replication and failover behaviour.
- Specific handling for **Terraform state storage**.  
The key concern is that **read-only replicas may not be enough** if the team needs to make changes during an outage. This needs a more detailed failure-mode discussion.

### Risks and open questions

The main unresolved items coming out of the meeting were:

- Where should **Terraform state** for global resources live?
- Can the team still **change global services** like Front Door during a primary region outage?
- What is the future direction for **DNS / Infoblox** in the cloud?
- How should **Key Vault secret synchronisation** be implemented between regions?
- What exact failover and write capabilities are available for **storage-backed state**?
- How should existing **Event Hub and SIEM integrations** be mirrored for Sweden Central?
- What is the detailed transition plan from **temporary global peering** to full **independent regional connectivity via ExpressRoute**?

### Overall takeaway

The meeting gave the team enough to progress the **high-level ELZ design** for multi-region. The overall direction is now clear:

- **Sweden Central as secondary region**
- **Warm standby model**
- **Platform services stretched across regions**
- **Workloads duplicated regionally**
- **Regional monitoring, logging, and integration services**
- **No assumption that native replication exists for every service**

What remains is a set of **deeper technical design workshops**, especially around **Terraform state, storage, DNS, and failover operations**.