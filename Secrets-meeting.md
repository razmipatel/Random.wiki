
🗓 Agenda: Azure AD Secrets Rotation & Credential Inventory Management
1. Introduction & Objectives (5 mins)

Purpose of the session

Overview of current challenges with secrets management

Desired outcomes: automation, visibility, and compliance

2. Current State Review (10 mins)

Inventory of current Azure AD app registrations and secrets

Manual vs. automated secret creation and rotation

Known risks (expired secrets, excessive privileges, no visibility)

3. Target State & Best Practices (10 mins)

Desired lifecycle for secrets (creation, rotation, expiry, revocation)

Rotation intervals (e.g., every 90 days)

RBAC/PIM for app owner roles

Secret ownership and metadata tagging (owner, purpose, expiry)

4. Tooling & Integration Options (15 mins)

Azure Key Vault:

Native integration with app registrations

Policy-based rotation (preview), monitoring, RBAC integration

CyberArk:

Centralized credential management and rotation

Integration with Azure and hybrid secrets

Secrets Vault vs. Conjur options

Use cases for each tool (e.g., CyberArk for high-risk or hybrid apps; Key Vault for native apps)

5. Credential Inventory & Reporting (10 mins)

Options for building or integrating a secrets inventory

Audit/reporting needs (e.g., secrets without expiry, orphaned identities)

Role of Defender for Cloud / Microsoft Purview in visibility

6. Automation & Governance (10 mins)

Terraform or scripting for secret provisioning/rotation

Alerting for expiring secrets

Enforcing policies via Azure Policy or Entra Conditional Access

7. Next Steps & Actions (5 mins)

Define pilot scope (e.g., rotate secrets for top 5 apps)

Tooling selection decision (Key Vault vs. CyberArk)

Ownership for credential inventory management

Timeline for implementation

