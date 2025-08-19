# **Options Paper – Secure Access to Azure for Service Management**

## **Background**

- Current model requires privileged accounts stored in **CyberArk**, accessed via **PSM**.
- Challenge: users on Tech VDI connecting through PSM lack access to essential tooling (e.g., **SQL Server Management Studio (SSMS), PowerShell**) for managing production Azure resources.
- This creates an operational blocker for DBAs, Infrastructure, and Operations teams.
- Similar to the SQL Database decision approach, we need to evaluate **jump server access models** that balance security, tooling availability, and operational efficiency.

* * *
# **Requirements for Jump Server / Bastion Access to Azure**

1. **Tooling & Access**

    - Jump servers must provide essential administrative tooling (SSMS, PowerShell, Azure CLI, M365 tools).
    - Must enable secure access to Azure SQL databases, VMs, and other production resources.
2. **Integration**

    - Must integrate with **CyberArk PSM** for privileged account access and session management.
    - Access controlled through **Entra ID/AD groups** with **Just-In-Time (JIT)** elevation for privileged operations.
3. **Security & Compliance**

    - Sessions must support **monitoring and/or recording** (CyberArk PSM or Bastion Premium).
    - Jump servers to be built from **AIB hardened gold images** and follow baseline hardening standards.
    - No public IPs; all access restricted to secure channels (RDP internal only, or HTTPS via Bastion).
    - **MFA enforced** across all access points.
    - Internet access restricted to trusted sites/categories; apply **tenant restrictions** to prevent data exfiltration.
4. **File Transfer**

    - Support controlled file transfer via AIB tenant OneDrive, IDM file shares, or approved secure methods.
5. **Operations & Scalability**

    - Jump servers must support **high availability** and minimal downtime during patching.
    - Administrative rights granted only via **Remedy approval workflow**.
    - Must scale to support multiple teams with team-specific toolsets.
    - Provide full **audit trail** of privileged activities and align with AIB compliance standards.
    - Updates to toolsets (SSMS, PowerShell modules, etc.) must follow a **controlled patch cycle**.
## **Solution Options**

### **Option A – Traditional Jump Servers (On-Premise / Azure VM RDP via PSM)**

**Summary:**

- Jump servers provisioned for each team with required tooling.
- Access path: Tech VDI → PSM → RDP → Jump Server → Azure SQL / other production resources.
- Firewall rules required to allow RDP (3389) between PSM and jump servers.
- File transfer supported via mapped drives or IDM-managed file shares.

**Pros:**

- Follows existing **established design pattern** (HCL precedent).
- Lower cost than Bastion service (no extra Azure Bastion charges).
- Straightforward to manage within CyberArk/PSM framework.
- Allows richer tooling availability and file transfer options.

**Cons:**

- **Security exposure via RDP** (attack surface on 3389, even if restricted).
- Reliance on mapped drives for file transfer → more manual overhead.
- Less isolation compared to Bastion; privileged sessions less sandboxed.
- Patch windows/HA management are on AIB to coordinate.

* * *

### **Option B – Azure Bastion Jump Servers**

**Summary:**

- Jump servers deployed in Azure with **Azure Bastion** for secure HTTPS (443) RDP access.
- Access path: Tech VDI → PSM → Azure Bastion → Jump Server → Azure SQL / other resources.
- Jump servers built from hardened **AIB gold images** with required tooling.
- Per-team VMs can be provisioned; Bastion Premium SKU supports **session recording** if required.

**Pros:**

- **No RDP port exposure** (HTTPS-only model).
- Improved **isolation and sandboxing** for privileged sessions.
- Aligns with modern Azure-native security model.
- Stronger session control and monitoring possible (Premium).
- Reduces risk of phishing/data exfiltration by running in **browser-based sessions**.

**Cons:**

- **Higher cost** (Bastion service + Premium if session recording needed).
- File transfer limitations in Bastion (only small/manual uploads).
- Additional design work for hybrid access to on-prem file shares.
- More complex operational overhead (HA, patch windows, Bastion dependency).

* * *

## **Security Considerations (for both models)**

- Access controlled by **Entra ID/AD groups** and **JIT elevation**.
- Internet access restricted to trusted categories/sites via **Azure Firewall**.
- Tenant restrictions to prevent exfiltration (e.g., OneDrive personal).
- Session recording mandatory for privileged accounts (Bastion Premium or CyberArk PSM).
- Jump servers must be deployed with **AIB hardened images**.

* * *

## **Decision Framework**

| Criteria | Option B – Traditional Jump Servers | Option C – Azure Bastion Jump Servers |
| --- | --- | --- |
| Security Posture | Moderate (RDP risk, mitigated by PSM) | Strong (HTTPS only, isolated sessions) |
| Cost | Lower | Higher (Bastion + Premium if needed) |
| Tooling Availability | High (supports SSMS, PowerShell, file transfer) | Medium (limited file transfer, tooling supported) |
| Operational Complexity | Medium (HA/patching managed internally) | Higher (Bastion dependency, HA planning required) |
| Alignment with Cloud-Native | Moderate | Strong |

* * *

## **Recommendation**

- **Option C (Azure Bastion Jump Servers)** is the **preferred long-term solution** as it provides stronger security alignment with AIB’s cloud-first strategy, better isolation, and reduced RDP exposure.
- **Option B (Traditional Jump Servers)** can be used as a **short-term interim solution**, leveraging existing design patterns and CyberArk integration until Bastion-based design is fully matured and cost-justified.

* * *

## **Next Steps**

1. Conduct **cost analysis** for Bastion Standard vs. Premium.
2. Confirm **session recording requirements** for privileged access.
3. Define **file transfer strategy** (OneDrive AIB tenant only, Bastion upload, IDM shares).
4. Pilot deployment of **Azure Bastion Jump Servers** with DBAs as first user group.
5. Create **runbooks** for patching/HA failover.



<head></head>

| **Option** | **Pros** | **Cons** | **Risk** | **Mitigant** | **Comments** |
| --- | --- | --- | --- | --- | --- |
| **Option B – Traditional Jump Servers (via PSM + RDP)** | - Follows existing **established design pattern** (already familiar within AIB).- Lower cost (no Bastion service charges).- Supports **full tooling availability** (SSMS, PowerShell, file transfers).- Integrates smoothly with **CyberArk PSM** workflows. | - **RDP exposure** on 3389 (even if internal-only).- Higher overhead for firewall management and patching.- File transfer is more **manual** (mapped drives, IDM shares).- Less isolation of privileged sessions compared to Bastion. | - Increased attack surface from RDP channels.- Risk of data exfiltration through mapped drives.- Misconfiguration may lead to privilege escalation. | - Restrict RDP only to PSM subnets.- Enforce MFA + JIT elevation.- Tenant restrictions on OneDrive and internet access. | A practical **short-term option**, leveraging current practices until Bastion adoption matures. |
| **Option C – Azure Bastion Jump Servers (via PSM + HTTPS)** | - **No RDP port exposure** (HTTPS 443 only).- Stronger **security posture** with session isolation.- Aligns with **cloud-native Azure best practices**.- Premium SKU supports **session recording**.- Reduced phishing/data exfiltration risk via browser-based sessions. | - **Higher cost** (Bastion service, esp. Premium).- Limited file transfer options (manual Bastion upload, OneDrive).- More complex HA/patching operations (dependency on Bastion service). | - Operational disruption if Bastion service unavailable.- Risk of admin productivity issues due to file transfer limitations.- Higher dependency on Microsoft service SLA. | - Implement HA Bastion in production regions.- Define approved file transfer workflows (AIB tenant OneDrive, IDM shares).- Pilot adoption with DBAs to validate usability. | Preferred **long-term solution** – aligns with strategic cloud-first and zero-trust posture. |