### **Key Highlights**

- **Positive Stakeholder Feedback**

    - Stakeholders are very happy with delivery, engagement, and communication.
    - The feedback is important recognition for the team under delivery pressure.
    - Confirms strong positioning for current and next year’s work.
- **Challenges with Current Setup**

    - Two Databricks workspaces in scope:

        1. **Shared workspace** (identity-focused, SSO required).
        2. **Dedicated workspace** for the Dev solution.
    - Shared workspace deployment blocked by policy:

        - No VNet attached → flagged as public, despite settings.
        - Security requires private endpoints.
    - Options being discussed:

        - Exemption from policy for this resource group.
        - Attach a VNet with public/private subnets.
- **Work in Progress**

    - Private endpoint creation pending approval for the Dev workspace.
    - Once approved: DNS + IP address will be provisioned.
    - Unity Catalog and cluster setup still outstanding.
- **Discussion on Workarounds**

    - Temporary proposal: use the **Test VNet** and its subnet to host a workspace for validation.
    - Pros:

        - Enables progress (workspace visible, login possible).
        - Confirms Terraform configuration.
    - Cons:

        - Requires rework later when final design is in place.
    - Agreement: test first with private endpoint approval; only implement workaround if necessary.
- **Security & Access Considerations**

    - Databricks always needs SSO (no standalone accounts).
    - Public Internet access would require security approval.
    - Until DNS and private endpoint are in place, access not possible.
    - Firewall rule updates in progress—confirmation from Sashi needed.
- **Next Steps**

    1. Await code approval for private endpoint → test access.
    2. Decide on long-term solution: exemption vs. VNet design.
    3. If private endpoint alone resolves the issue, avoid workaround.
    4. If workaround needed, proceed with temporary Test VNet deployment.
    5. Continue coordination with Sashi on firewall and IP updates.
    6. Prioritise final design decisions within the next 1–2 days.