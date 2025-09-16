## 🔑 Key Notes for the Call (Identity-Focused)

**Purpose of WARA:**

- Identify gaps in architecture using Microsoft’s Well-Architected Framework (security, reliability, performance, cost, ops).
- For Identity, the lens will be *Security* and *Operational Excellence*.

**Identity Considerations in Azure WARA:**

1. **Authentication & Authorization**

    - Centralized identity management (Entra ID vs hybrid AD).
    - MFA enforcement across all user types.
    - Conditional Access strategy.
2. **Privileged Access Management**

    - Use of Privileged Identity Management (PIM).
    - Segregation of duties: roles vs groups.
    - Emergency/break-glass account setup.
3. **Identity Governance**

    - Lifecycle management for joiners/movers/leavers.
    - Access reviews for privileged roles.
    - Use of Identity Protection (risk-based).
4. **Non-Human Identities**

    - Service principals and managed identities—how secrets/credentials are handled.
    - RBAC scoping: least privilege at subscription/resource group.
    - Integration with CyberArk, Key Vault, or similar for secrets.
5. **External / B2B Access**

    - How guest/external users are provisioned and governed.
    - Conditional Access for B2B/B2C.
    - Restricting cross-tenant permissions.
6. **Compliance & Auditing**

    - Logging identity-related events (Sign-in Logs, Audit Logs).
    - Monitoring via Defender for Identity, Defender for Cloud Apps, and Sentinel.
    - Evidence for regulatory frameworks (CIS, ISO, financial sector compliance).

* * *

## 📌 Identity-Specific Questions to Ask During the Call

**Scoping / Discovery**

- Which Entra ID tenant(s) and subscriptions are in scope?
- Are we assessing only human identities, or also machine identities (service principals, managed identities, workload identities)?
- Are there multi-tenant identity integrations (e.g., partners, SaaS providers, other subsidiaries)?

**Workload Focus**

- Does the workload rely on Entra ID authentication (e.g., App Registrations, Enterprise Apps, Conditional Access)?
- Are there dependencies on legacy identity components (AD FS, LDAP, or on-premises AD)?

**Access & Privilege Management**

- How is privileged access controlled today (PIM, CyberArk, manual)?
- Are just-in-time (JIT) elevation and least-privilege principles enforced?
- Do we have "break glass" accounts, and how are they monitored?

**Governance & Compliance**

- Are periodic access reviews in place for high-privilege groups/roles?
- How is compliance reporting handled (audit logs, SailPoint, certifications)?

**Threat Detection & Monitoring**

- Are sign-in risks and identity protection signals integrated into security operations?
- Is Defender for Identity deployed for hybrid scenarios?
- Are identity logs integrated with SIEM (Microsoft Sentinel or other)?

**Future Considerations**

- Plans for Entra Verified ID / decentralized identity?
- Any upcoming migrations (e.g., from AD FS to Entra ID)?

* * *

## ✅ Your Role in the Call

- Position yourself as **the Identity SME**, focusing on security and governance.
- Use the questions to frame **risks, gaps, and dependencies** (especially around privileged access, B2B, service principals, and governance).
- Offer to follow up with **deep dives on PIM design, access reviews, or workload identity strategies** once scoping is clearer.