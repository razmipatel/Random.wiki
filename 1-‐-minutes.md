### Key Takeaways

- The call focused on **handover of the B2B onboarding and access governance work** as Razmi transitions off the core delivery role.
- **Access Packages, SailPoint B2B workflows, and certification processes** are largely in place, but several **ownership and technical issues remain** (connector migration, lifecycle automation, and code branching).
- Some **tasks assigned to Mike need to be stopped** immediately to avoid unnecessary effort.
- **Testing and access gaps** exist because few team members currently have the required Azure/SailPoint permissions.
- **Documentation (HLD/LLD) is in progress**, with Razmi providing the overarching design and SailPoint-specific details expected from Simon.

* * *

# B2B Handover Call Summary

## 1. General Context

- The meeting was held to **bring the team up to speed on the B2B implementation work and outstanding items** as part of the project handover.
- Razmi has completed significant groundwork across:

    - **Entra ID Governance (Access Packages)**
    - **SailPoint B2B onboarding workflow**
    - **Automation scripts**
    - **Design documentation**

Team members acknowledged the **quality and completeness of the work completed** and thanked Razmi for driving progress and keeping the team aligned.

* * *

# 2. Access Packages & Governance

### Status

- **Licensing** for Entra ID Governance is being progressed by Simon with Connor.
- Role assignments for the **Mobile 4 partner (Globant)** are being progressed, with a follow-up meeting scheduled with stakeholders.

### Operating Model Agreed

Responsibilities for the access governance process were clarified:

| Function | Owner |
| --- | --- |
| Define Access Packages | Workload owners |
| Create Access Packages | Morrison / John |
| Certifications | NC Governance / InfoSec |
| Access Reviews | Workload owners |

Key point:

- **SailPoint certification campaigns will be used to manage access lifecycle**, including deprovisioning after reviews.

* * *

# 3. SailPoint Professional Services – Remaining Work

Ellie raised concerns about:

- **Remaining project hours**
- **Task ownership clarity**

Actions required:

- Provide an **updated task list with an owner column**.
- Ellie will **track Mike’s activities and hours**.

### Tasks to Stop Immediately

Two tasks assigned to Mike should be removed to avoid wasted effort:

- **Cyber code review**
- **Entra ID migration support**

These are not required and should be stopped.

* * *

# 4. B2B Onboarding Form & Testing

### Current Status

- B2B onboarding workflow has been tested in the **lab tenant**.
- Testing used **Avanade partner configuration**.
- Additional partner configurations have now been created for:

    - SailPoint
    - Accenture

Testing constraints:

- **Email notifications cannot be tested** in the dev environment due to lack of SMTP.
- Instead, notifications are **validated via file output logs**.

### Access Issue

Currently:

- Few team members have **Azure/SailPoint access to the environment**.

Action:

- Request **development access for testing** so the team is not dependent on Razmi.

* * *

# 5. SailPoint B2B Custom Module

Mike has developed a **custom configuration object** that supports partner onboarding.

Capabilities include:

- Partner-specific configuration
- Invitation URL management
- Baseline group assignment
- Email domain validation based on partner domain

Lifecycle management requirements are now being added because:

- The project **is no longer using iRequest** for lifecycle expiry management.

A new **identity lifecycle process must therefore be implemented directly in SailPoint**.

* * *

# 6. Lifecycle Management Requirement

Originally:

- iRequest handled:

    - Expiry reminders
    - Deprovisioning

Now:

- Lifecycle management must be implemented **inside SailPoint workflows**.

Next step:

- Mike will **estimate the development effort** required.

* * *

# 7. Connector Architecture

A new **Entra ID connector** is required to support:

- B2B invitations
- Access Packages
- Group entitlements
- M365 role assignments

Strategy:

- **Deploy a new connector alongside the existing one**
- Gradually migrate workloads to the new connector.

However, there is a **major issue**:

- The code currently **has no branch structure**.
- Without a branch, the deployment team cannot safely implement the changes.

Action:

- Ian must create the **code branch before work can continue**.

* * *

# 8. PIM Group Aggregation Issue

To support certification campaigns:

- **PIM-enabled groups must be aggregated into SailPoint**
- This requires:

    - PowerShell script execution
    - Import of entitlements as SailPoint custom objects

Ownership of this work is currently **unclear**.

Possible owners:

- Ian
- Sean
- Mike

Clarification required.

* * *

# 9. Access Package Automation

Razmi has delivered **PowerShell automation scripts** for Access Package provisioning.

Status:

- Scripts demonstrated to Frank
- Only minor parameter enhancements remain.

Certification testing was completed with:

- SailPoint governance team (Ursula / Usha)

Outstanding test:

- Validate certification campaigns against **PIM eligible groups**.

* * *

# 10. Documentation

### HLD

- Being migrated to the **new architecture template**.
- Expected completion: **today or Wednesday**.

### LLD

Approach agreed:

- Razmi:

    - Overall architecture
    - Identity integration design
- Simon:

    - Detailed SailPoint implementation LLD

* * *

# 11. Additional Governance Call

A **SailPoint Cloud Governance call** is scheduled:

- **Wednesday – 13:30**
- Updated pricing quote significantly reduced:

    - ~€100k → ~€30k

Razmi will attend.

* * *

# 12. Project Management / Next Steps

Key priorities for the team:

1. Stop unnecessary tasks assigned to Mike.
2. Clarify ownership of:

    - PIM group aggregation
    - Connector migration
3. Create **proper code branching**.
4. Grant **environment access for testing**.
5. Finalise **lifecycle automation in SailPoint**.
6. Complete **HLD/LLD documentation**.

* * *

✅ **Overall Assessment**

The B2B onboarding and access governance solution is **architecturally complete**, with the main work now shifting to:

- **Operationalisation**
- **Connector deployment**
- **Lifecycle automation**
- **Certification campaigns**

The call effectively confirmed that **the design and automation foundation is in place**, but several **delivery ownership gaps must now be resolved by the team.**