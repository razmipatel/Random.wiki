# Privileged Access to Pre-Production and Production Azure Resources  
## Jump Server Access Models

---

## Background

Access to **Pre-Production** and **Production** systems in the Enterprise Landing Zone (ELZ) requires the use of **AZZ privileged accounts**, stored in **CyberArk** and accessed via **Privileged Session Manager (PSM)**.

Once authenticated to PSM, users have two access options:

1. **RDP** to an internal, domain-joined jump server using the AZZ account  
2. Use **Chrome MultiURL**, a custom browser that automatically authenticates the AZZ account to **Azure / Entra ID**

CyberArk manages credential storage and rotation, ensuring administrators never have visibility of privileged credentials.  
Outside of the two access paths above, **AZZ accounts cannot be used**.

For additional detail, see:  
[Separation of M365 Privileged Accounts – HLD v1.5](https://wiki.app.aib.ie/display/SMAA/Separation+of+M365+Privileged+Accounts-+HLD+v1.5)

---

## Problem Statement

Users on **Tech VDIs** can install and use required tooling (e.g. **SSMS**, **PowerShell**) to manage Azure resources.  
However, when accessing Pre-Production and Production environments via **AZZ accounts through PSM**, users are limited to the two access methods above.

This creates a significant **operational blocker** for:
- DBAs  
- Infrastructure teams  
- Operations teams  

A revised jump-server access model is required to balance:
- Security  
- Tooling availability  
- Operational efficiency  

---

## Requirements

### 1. Tooling & Access
- Jump servers must provide administrative tooling:
  - SQL Server Management Studio (SSMS)
  - Power BI
  - PowerShell
  - Azure CLI
  - Microsoft 365 administrative tools
- Secure access to:
  - Azure SQL Databases
  - Virtual Machines
  - Other production resources
- Secure access to **Azure Private Endpoints**

---

### 2. Integration
- Integration with **CyberArk PSM** for privileged access and session management
- Authentication using **AZZ accounts** via **AD or Entra ID**
- Access controlled via **Entra ID / AD groups**
- **Just-In-Time (JIT)** elevation for privileged operations using **Entra ID Privileged Identity Management (PIM)**

---

### 3. Security & Compliance
- Full **session monitoring and recording** (CyberArk PSM)
- Jump servers built from **AIB hardened gold images**
- No public IP addresses
- Access restricted to secure channels only:
  - Internal RDP
  - HTTPS (443) via Azure Bastion
- MFA enforced for privileged access through PIM
- Internet access restricted to trusted sites/categories
- Tenant restrictions applied to prevent data exfiltration

---

### 4. File Transfer
- Controlled file transfer via:
  - AIB tenant OneDrive
  - Approved internal file shares

---

### 5. Operations & Scalability
- High availability with minimal downtime during patching
- Administrative rights granted only via **Remedy approval workflow**
- Ability to scale for multiple teams with team-specific toolsets
- Full audit trail aligned with AIB compliance standards
- Tool updates (SSMS, PowerShell modules, etc.) follow a **controlled patch cycle**

---

## Solution Options

### Option 1 – Traditional On-Premises Jump Servers (RDP via PSM)

- Jump servers provisioned per team with required tooling
- Access path:  
  `VDI / Shared Desktop → PSM → RDP → Jump Server → Azure SQL / Production Resources`
- Firewall rules required for:
  - RDP (3389) between PSM and jump servers
  - Entra ID, Azure Management, and Private Endpoints
- File transfer via mapped drives or managed file shares
- Internet access via AIB proxy
- Session recording via CyberArk PSM

---

### Option 2 – Azure Bastion Jump Servers

- Jump servers deployed in Azure
- Secure RDP over HTTPS (443) using **Azure Bastion**
- Access path:  
  `VDI / Shared Desktop → PSM → Chrome MultiURL → Azure Bastion → Jump Server → Azure Resources`
- Jump servers built from hardened **AIB gold images**
- Domain-joined or hybrid domain-joined
- Per-team virtual machines supported
- Bastion Premium SKU supports session recording if required  
  (CyberArk PSM remains the authoritative recorder for AZZ sessions)

---

## Comparative Assessment

| Option | Pros | Cons | Risk | Mitigant | Comments |
|---|---|---|---|---|---|
| **Option 1 – Traditional Jump Servers** | - Established design pattern (IDM/HCL)<br>- Lower cost than Bastion<br>- Familiar CyberArk integration<br>- Full tooling and file transfer support<br>- Existing patching processes | - RDP attack surface (3389)<br>- Manual overhead for file transfer<br>- Lower isolation for privileged sessions | TBD | TBD | Legacy-aligned |
| **Option 2 – Azure Bastion Jump Servers** | - No RDP port exposure<br>- Improved isolation and sandboxing<br>- Azure-native security model<br>- JIT with PIM<br>- Modern Entra ID authentication<br>- Reduced phishing/data exfiltration risk | - Higher service cost<br>- Hybrid file access requires design<br>- Patch/HA coordination required<br>- Defender tooling must be deployed | TBD | TBD | Strategic direction |

---

## Recommendation

**Option xx – _To be confirmed_**

---

## Decision

**Option xx – _To be confirmed_**
