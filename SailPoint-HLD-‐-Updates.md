## 1. Sections that should be updated

I’d update / add in these places:

1. **Section 2 – Components and Capabilities**

    - Clarify that the new Entra ID connector replaces the legacy “Azure AD Connector”, plus how PS is used going forward.
2. **Section 7 – As-Is Architecture**

    - Add a dedicated subsection describing the **current Azure AD SailPoint connector**, what it aggregates and how it uses PowerShell today.
3. **Section 8.4 – To-Be Technology Architecture**

    - Explicitly describe the **new Entra ID connector**, Graph usage, and the *remaining* PowerShell usages (M365 roles + PIM groups).
4. **Section 9 – Integration & API Design**

    - Add a small subsection explaining **connector behaviour & limitations** and where PowerShell still sits in the provisioning chain.
5. **Section 13.3 – Migration from Existing Azure AD Application**

    - Make this very explicit about decommissioning the “Azure AD Connector”, adopting “Entra ID Connector”, and changing aggregation patterns.
6. **Section 15 – Tech Debt**

    - Call out the **intentional residual PowerShell** (M365 roles + PIM group membership) as managed/acceptable technical debt.

Below is draft wording for each of those sections that you can paste straight into your HLD.

* * *

## 2. Updated / New HLD text

### 2. Components and Capabilities (update first bullet)

**Replace the first bullet under Component 1 with:**

> 
> 1. **Onboarding of the new Entra ID Application into SailPoint IdentityIQ**
> 
>     - The existing **“Azure AD Connector”** in SailPoint, which currently aggregates Entra users, groups and role information, will be **replaced** by a new **“Entra ID Connector”**.
>     - The legacy connector is also responsible for running a PowerShell script that imports Entra built-in roles and Microsoft 365 compliance roles (including Defender and Purview). This pattern was implemented before SailPoint provided out-of-the-box support for Entra built-in role aggregation.
>     - As part of this project, the new Entra ID connector will use its **native capabilities** to aggregate Entra ID users, groups and **built-in roles**, removing the dependency on PowerShell for built-in roles. PowerShell will remain in use **only** for:
> 
>         - Aggregating **M365 compliance roles and admin role groups**, which are still not available via standard connector aggregation, and
>         - Managing **PIM-eligible group membership** for Entra ID groups, because current out-of-the-box connector features do not support adding/removing PIM-eligible members.
> 

* * *

### 7. As-Is Architecture – NEW subsection

Add this under As-Is, e.g. **7.2 Current SailPoint Azure AD Connector**.

> 
> #### 7.2 Current SailPoint Azure AD Connector
> 
> SailPoint IdentityIQ currently integrates with Entra ID using a legacy **“Azure AD Connector”**. This connector:
> 
> - **Aggregates all Entra users and groups** into SailPoint, providing visibility of staff, B2B and service accounts, and Azure AD / Entra security groups.
> - Is used to pull **Defender AZZ-RBAC Entra ID cloud-only groups** into SailPoint. These groups are currently configured for **direct membership only**; PIM is not used for these groups in the existing implementation.
> - Executes a **PowerShell script** as part of its aggregation cycle to query Entra ID and:
> 
>     - Import all **Entra ID built-in roles** (e.g. Global Administrator, Security Administrator, etc.) into SailPoint as entitlements.
>     - Import **Microsoft 365 compliance and admin roles** (Purview, Defender, Exchange and other M365 roles) into SailPoint as role groups.
> 
> 
> This pattern was implemented **before** SailPoint provided out-of-the-box support for aggregating Entra ID built-in roles through the connector itself. As a result, the bank relies on a mixture of standard connector behaviour and custom PowerShell to build the entitlement catalog.
> 
> In addition, the current connector does **not** manage PIM-eligible membership for Entra ID groups. Where PIM is used today, eligible membership is configured manually outside SailPoint using PowerShell or portal changes, and only the resulting direct memberships are visible to SailPoint.

(If you already have a “7.2” subsection, just adjust the numbering.)

* * *

### 8.4 To-Be Technology Architecture (expand)

Replace / extend the text for this subsection with:

> 
> ### 8.4 To-Be Technology Architecture
> 
> In the target state, SailPoint will use the **Entra ID Connector** as the single integration point for Entra ID user, group and role data, with targeted use of PowerShell for capabilities not yet exposed via the standard connector.
> 
> - The legacy **“Azure AD Connector”** will be decommissioned and replaced with a new **“Entra ID Connector”** instance configured against the same Entra tenant.
> - The Entra ID connector will:
> 
>     - Aggregate **all Entra users and groups**, including AZZ-RBAC cloud-only groups used for ELZ access.
>     - Use the connector’s **native support for Entra built-in role aggregation** so that Entra tenant roles appear as entitlements in SailPoint without relying on the existing PowerShell role import script.
> - A **PowerShell integration** will remain in place, triggered from SailPoint tasks, for the following scenarios:
> 
>     - Aggregation of **M365 compliance roles and admin role groups** (Purview, Defender, Exchange and related roles), which are still not natively discoverable via the connector.
>     - **Add/remove PIM-eligible membership** of Entra ID groups (including AZZ-RBAC groups). Current SailPoint connector functionality does not support managing PIM-eligible group assignments directly, so PowerShell is used to call the appropriate Entra / PIM APIs and then update SailPoint with the resulting state.
> 
> 
> From a platform perspective:
> 
> - All standard read/write operations that are supported by the Entra ID connector (user lifecycle, groups, direct role assignments) will use **Microsoft Graph API** via the connector.
> - Only those operations that are **not** yet supported out-of-the-box (M365 role aggregation and PIM group eligibility) will use the SailPoint-initiated **PowerShell runner**.
> - This improves maintainability and reduces custom code compared to the current Azure AD connector implementation, while retaining the flexibility needed for advanced scenarios.
> 

* * *

### 9. Integration & API Design – NEW subsection

Add a short subsection, e.g. **9.6 Connector Behaviour and PowerShell Usage**.

> 
> #### 9.6 Connector Behaviour and PowerShell Usage
> 
> The SailPoint Entra ID connector and the PowerShell runner work together as follows:
> 
> - **Standard aggregation and provisioning**
> 
>     - Identities, Entra security groups, AZZ-RBAC groups and Entra built-in roles are aggregated and managed through the **Entra ID connector** using Microsoft Graph.
>     - Create/update/delete of B2B identities, direct group membership changes and PIM **role** eligibility (where supported) are executed through the connector as part of normal provisioning plans.
> - **PowerShell-based operations**
> 
>     - A scheduled SailPoint task runs a **PowerShell script** to query Entra / M365 admin endpoints and import **M365 compliance and admin roles**, which are then exposed in SailPoint as role groups and entitlements.
>     - For **PIM-eligible group membership**, fulfilment plans generated by the TPAA, AELZ and PUR flows call a SailPoint task that invokes PowerShell to:
> 
>         - Add users as **PIM-eligible members** of the specified Entra groups (including AZZ-RBAC groups), or
>         - Remove PIM-eligible membership on revocation.
>     - The PowerShell script returns status codes and any relevant identifiers to SailPoint, which updates provisioning logs and entitlement state and passes success/failure back to iRequest.
> 
> 
> This pattern ensures that **all capabilities that can be handled natively by the Entra ID connector are handled there**, while PowerShell is reserved for the small set of advanced use cases that the connector does not yet implement.

* * *

### 13.3 Migration from Existing Azure AD Application (replace/expand)

Replace the existing text in 13.3 with:

> 
> ### 13.3 Migration from Existing Azure AD Application
> 
> The migration from the legacy **“Azure AD Connector”** to the new **“Entra ID Connector”** will be carried out in a controlled manner to avoid disruption to existing governance processes. Key steps:
> 
> 1. **Introduce Entra ID Connector in non-production**
> 
>     - Configure the Entra ID connector in **SP Dev** and **SP PP** with read-only aggregation of users, groups and built-in roles.
>     - Validate that identity correlation, group mappings and role mappings generated by the Entra ID connector match (or improve on) the data currently produced by the Azure AD connector + PowerShell role import.
> 2. **Align entitlement models**
> 
>     - Confirm that all **Entra built-in roles** previously imported by the PowerShell script now appear via the Entra ID connector with stable identifiers.
>     - Mark the PowerShell-imported built-in role objects as deprecated in non-prod and validate that new campaigns and request flows use the connector-based entitlements.
> 3. **Repoint provisioning plans**
> 
>     - Update aggregation and provisioning tasks so that **user and group lifecycle operations** (including B2B accounts and AZZ-RBAC groups) use the Entra ID connector instead of the Azure AD connector.
>     - Ensure that TPAA, AELZ and PUR workflows generate fulfilment plans targeting the Entra ID connector plus the new PowerShell tasks for PIM group eligibility and M365 roles.
> 4. **Production cutover**
> 
>     - Schedule a change window to:
> 
>         - Disable aggregation and provisioning tasks for the **Azure AD connector** in SP Prod.
>         - Enable the equivalent tasks for the **Entra ID connector**.
>         - Switch the PowerShell execution context from the old connector implementation to the new task-based approach (for M365 roles and PIM groups).
>     - Perform a **post-cutover full aggregation** via the Entra ID connector to ensure the identity warehouse is synchronised.
> 5. **Decommission legacy PowerShell for built-in roles**
> 
>     - Once validation confirms that all Entra built-in roles are correctly aggregated and used via the Entra ID connector, permanently decommission the legacy PowerShell script used for built-in role import.
>     - Retain only the **M365 role aggregation** and **PIM group membership** functions in the new PowerShell tasks.
> 
> 
> This migration approach reduces custom code, aligns SailPoint with current Entra connector capabilities, and leaves a clearly defined and limited surface where PowerShell is still required.

* * *

### 15. Tech Debt (expand)

Update Section 15 to make the residual scripting explicit:

> 
> ### 15. Tech Debt
> 
> At this stage:
> 
> - The project intentionally **reduces** technical debt by:
> 
>     - Replacing the legacy “Azure AD Connector” and its embedded PowerShell role import with the **Entra ID connector** and its native support for Entra built-in roles.
>     - Standardising most Entra operations on **Microsoft Graph** via the connector.
> - A **small, controlled area of technical debt** remains in the form of SailPoint-initiated PowerShell scripts which are required to:
> 
>     - Aggregate **M365 compliance and admin roles**, which are not yet supported natively by the Entra ID connector.
>     - Manage **PIM-eligible membership** of Entra ID groups, as current out-of-the-box connector capabilities do not expose this function.
> 
> 
> These scripts are documented, version-controlled and owned by the IDM team. They will be reviewed periodically, with the intention to retire them when future versions of the Entra ID connector or SailPoint platform provide equivalent functionality.