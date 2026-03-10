### Key Takeaways

- **Platform subscriptions will be stretched across both regions** (North Europe and Sweden Central) rather than creating duplicates.
- **Workload subscriptions may be duplicated per region** to support DR and operational control.
- **IAM constructs (RBAC groups, Service Principals, Managed Identities)** remain largely unchanged but must be replicated where resources are regional.
- **Policies and quotas are mostly region-aware**, so a single subscription can safely operate across multiple regions.
- **Operational concerns identified:** Log Analytics design, DR observability, Key Vault replication, and regional policy targeting.

* * *

# Multi-Region IAM Call – Summary

## 1. Objective of the Meeting

The meeting focused on **Identity and Access Management (IAM) considerations for expanding Azure into a second region (Sweden Central)**.

Specifically:

- How **subscriptions should be organised** in a multi-region architecture.
- Impact on **RBAC, Service Principals (SPs), Managed Identities, policies, and IAM resources**.
- Whether to **extend existing subscriptions or create new ones**.

The discussion emphasised **challenging earlier assumptions** and agreeing on the **target IAM design rather than lab-only implementations**.

* * *

# 2. Subscription Strategy Decision

### Platform Subscriptions

Agreement was reached to **extend the existing platform subscriptions across both regions**.

These include:

- **Connectivity**
- **Identity**
- **Management**

**Rationale**

- Aligns with **Microsoft Cloud Adoption Framework (CAF)** guidance.
- Subscriptions are **logical billing boundaries**, not regional boundaries.
- **Regional quotas already exist within a subscription**, so a new subscription is not required.
- Simpler operational model and avoids unnecessary complexity.

**Implementation details**

- Platform subscriptions will host resources in **both North Europe and Sweden Central**.
- Resource groups and naming conventions will distinguish the region.

Example approach:

    Subscription: Connectivity RG-NWE-Hub RG-SWE-Hub

* * *

### Workload Subscriptions

For **workloads (application landing zones)** the team may create **separate subscriptions in the new region**.

Possible reasons:

- Operational control
- Explicit DR permissions
- Avoid accidental operations on the wrong region
- Workstream isolation

However, **billing ownership remains the same**, so subscriptions are not being split for financial reasons.

* * *

# 3. RBAC and IAM Design Implications

### RBAC Structure

- RBAC groups remain **global (Entra ID groups)**.
- Access can be scoped using:

    - Resource groups
    - Resources
    - Regions

Example:

- Same RBAC group
- Assigned permissions to resources in both regions.

No IAM redesign required.

* * *

### Service Principals

Deployment service principals require access to:

- Hub VNets (Connectivity subscription)
- DNS zones (Identity subscription)
- Log Analytics workspace (Management subscription)
- Other core platform resources

Some permissions may need **extending to the Sweden region resources**.

* * *

### Managed Identities

Managed identities are **regional resources**, therefore:

- Must be **created in each region**
- Permissions must be **replicated**

Example:

    Managed Identity - North EuropeManaged Identity - Sweden Central

Same RBAC groups can still be used.

* * *

# 4. Azure Policy Considerations

Policies mostly remain unchanged because:

- Management group hierarchy stays the same.
- Policies can **target regions explicitly**.

Possible updates include:

- Expanding **Allowed Locations policy** to include Sweden Central.
- Creating **region-specific policies** where needed.

Example use case:

- Forward logs to a region-specific Event Hub.

* * *

# 5. Regional Resource Considerations

Some services **cannot be stretched globally** and must be duplicated.

### Key Vault

Key Vaults are **region-bound**.

Therefore:

- A new Key Vault must be created in Sweden Central.
- Secrets and certificates must be replicated.
- Applications will need **credentials from both vaults**.

* * *

### Log Analytics and Monitoring

A major design question emerged around observability.

Current situation:

- Dev, Test, and Prod logs all feed into **one Log Analytics workspace**.

Concerns raised:

- Cost management
- DR monitoring if North Europe becomes unavailable
- Troubleshooting during regional failover

Potential improvements:

- Separate **Prod vs Non-Prod workspaces**
- Regional logging strategy
- Revisit architecture in upcoming monitoring workshop.

* * *

### Event Hub / SIEM Integration

Operational logs currently flow through:

    Log Analytics → Event Hub → Splunk

Risk identified:

- If North Europe is down, **event streaming may also fail**.

This needs further analysis in the observability design session.

* * *

# 6. Quotas and Subscription Limits

Azure quotas are **region-specific even within the same subscription**.

Example:

    Subscription: ConnectivityNorth Europe: vCPU quotaSweden Central: separate vCPU quota

Implications:

- No need for separate subscriptions for capacity.
- Quotas must be monitored and increased per region when needed.

* * *

# 7. Naming and Resource Organisation

To distinguish regional resources, the following approaches will be used:

### Resource Groups

Example:

    RG-NWE-HubRG-SWE-Hub

### Resource Naming

Identifiers will include region codes such as:

- **NEU / WEU**
- **SWE / SDC**

This ensures resources remain identifiable even within the same subscription.

* * *

# 8. Lab Environment Decision

The lab environment previously created **duplicate subscriptions for the new region**.

Decision:

- These will be **decommissioned**.
- Lab will be **redeployed using the same subscription model as production**.

* * *

# 9. Action Items

### 1. Log Analytics DR Design

Determine how logs remain accessible if **North Europe becomes unavailable**.

### 2. Key Vault Replication

Define how secrets and certificates are replicated across regions.

### 3. Regional Observability Architecture

Review:

- Log Analytics design
- Event Hub dependencies
- Splunk forwarding

Discussion scheduled for the monitoring workshop.

* * *

# 10. Final Architecture Direction

**Platform Layer**

Single subscription spanning regions:

    ManagementIdentityConnectivity

**Workload Layer**

Separate subscriptions per workload and potentially per region.

* * *

## Strategic Observation

The architecture is following a **CAF-aligned multi-region extension model**, where:

- **Platform = shared across regions**
- **Landing zones = region-aware**

This reduces governance complexity while still allowing **operational separation for application workloads**.

Microsoft typically recommends this model for **DR expansion rather than geo-active architectures**.

Source:

- Microsoft Cloud Adoption Framework – Landing Zone Design Areas
- Azure Subscription Design Guidance (Microsoft Docs)

* * *

💡 **Strategic question worth exploring for your architecture**

Given that you already run **centralised platform subscriptions**, would it make sense to eventually introduce a **secondary management subscription in the DR region** for:

- monitoring
- automation
- security operations

This can prevent **control-plane dependencies on the primary region** during DR events.