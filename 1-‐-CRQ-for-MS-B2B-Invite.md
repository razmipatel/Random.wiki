### **Change Title**

Temporary Guest Access for Microsoft Well-Architected Reliability Assessment

* * *

### **Change Description**

This change requests approval to provide Microsoft with **time-bound guest access** to our Azure tenant in order to conduct a **Well-Architected Reliability Assessment**.

The change includes:

1. Updating Entra ID cross-tenant access settings to allow controlled collaboration with Microsoft.
2. Inviting a Microsoft user as a guest account.
3. Enforcing **Conditional Access Policy (CAP)** under *B2B\_Globant\_Controls* to apply device compliance and MFA checks.
4. Assigning **Reader role** via PIM to the required management group scope (AZZ-RBAC-MG-Root-Reader).
5. Automatically removing the guest account and reverting cross-tenant settings after 4 days.

**Risk Mitigation:**

- Access will be **restricted to read-only** and scoped to the landing zone and required management group only.
- Enforced MFA and device compliance checks via CAP.
- Timeboxed access through PIM with expiry controls.
- Post-assessment cleanup (guest removal + cross-tenant setting removal) will ensure no residual exposure.

**Approval Required From:**

- **Security Architecture** – to validate security controls and risk mitigation.
- **Identity Management** – to approve guest identity lifecycle management.
- **Cloud Support** – to confirm technical implementation and rollback.