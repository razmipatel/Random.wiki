## Summary

- You need a clear callout that **Azure Bastion (portal) can’t do Entra (AAD) RDP to Windows**—only username/password is supported there.
- **Entra-auth RDP to Windows via Bastion works only with the Native Client (Azure CLI)**.
- Because AZZ credentials are vaulted in CyberArk (no password disclosure), **the portal path is not viable for Windows**.

* * *

### Paragraph (ready to paste)

**Product Limitation (Windows via Bastion):** As of today, **Azure Bastion in the Azure portal does *not* support Microsoft Entra (AAD) authentication for Windows RDP sessions**. The portal only accepts **username/password** (local account, or `domain\username` for domain-joined VMs). If you need **Entra-based RDP** to a Windows VM through Bastion, you must use the **Bastion Native Client via Azure CLI**. Given AZZ credentials are **vaulted in CyberArk and never disclosed**, the portal method is **not usable** for Windows administration in our environment; only a Native Client approach would meet Entra-auth requirements. [Microsoft Learn+2Microsoft Learn+2](https://learn.microsoft.com/en-us/azure/bastion/bastion-faq?utm_source=chatgpt.com)

* * *

### Where to put it (and why)

1. **Primary placement (recommended):**  
**Under “Option 2 – Azure Bastion Jump Servers,” as the first paragraph** before any bullets.

    - Rationale: This is the key blocker for Option 2; stakeholders see it immediately where the option is evaluated.
2. **Cross-reference (short footnote):**  
**Requirements → Integration & Authentication**

    - Add: “*Bastion portal RDP for Windows does not support Entra; Native Client (Azure CLI) is required for Entra RDP.*”
    - Rationale: Anchors the constraint in the mandatory criteria.
3. **Reinforcement (one-liners):**

    - **Pros/Cons table (Option 2 – Cons):** “Portal RDP lacks Entra for Windows; requires Native Client (Azure CLI).”
    - **Recommendation/Decision:** Briefly restate why Option 1 is selected for Windows (AZZ + no password disclosure) and Option 2 is conditional (Native Client only).

====================================================



**Testing discovery & product limitation (Windows via Bastion portal):** During lab validation we confirmed that **Azure Bastion in the Azure portal does *not* support Microsoft Entra (AAD) authentication for Windows RDP**—the portal accepts only **username/password** (local or domain) for Windows sessions. **Entra-based RDP to Windows is supported only via the Bastion *Native Client* (Azure CLI)**, with the VM configured for Entra sign-in (e.g., AADLoginForWindows and VM Login RBAC). Because AZZ credentials are **vaulted in CyberArk and never disclosed**, the portal path is **not usable** for Windows administration in our environment; only a Native Client pattern would satisfy Entra authentication. [Microsoft Learn+2Microsoft Learn+2](https://learn.microsoft.com/en-us/azure/bastion/bastion-faq?utm_source=chatgpt.com)

Operational pre-requisite for Native Client (Azure CLI): To use Bastion’s Native Client for Windows RDP with Entra (AAD) authentication, the operator must have a terminal session capable of running az login as the AZZ identity and then execute az network bastion rdp. Because AZZ credentials are vaulted and never disclosed, this CLI sign-in must occur inside a trusted session (e.g., the on-premises jump server after PSM SSO). The Azure portal alone does not provide this terminal capability. (Native Client requires Azure CLI and Bastion Standard+; Windows VMs must be Entra-enabled with the AADLoginForWindows extension and VM User/Admin Login RBAC.) 
Microsoft Learn
+3
Microsoft Learn
+3
Microsoft Learn
+3



