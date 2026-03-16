# What to Include in the HLD

### 1. Short Section: *User Access Request Experience*

Add a short subsection after your workflow diagram.

**Example heading**

**Access Request Experience (MyAccess Portal)**

Example content:

> 
> Users request access to resources through the **Entra ID MyAccess portal**, which provides a self-service interface for requesting Access Packages. Access Packages represent bundles of entitlements such as AZZ RBAC groups, Microsoft 365 roles, or application permissions.
> 
> Internal and external (B2B) users can browse available Access Packages and submit access requests. Depending on the policy configuration, the request triggers an approval workflow involving workload owners or designated approvers. Once approved, Entra ID Governance automatically assigns the required entitlements and notifies the user via email.

* * *

### 2. Include 1–2 Screenshots

Typical screenshots that work well:

**Screenshot 1 — MyAccess Access Package catalog**

Shows:

- Access Packages list
- user browsing available packages

Purpose:

> 
> Demonstrates **self-service discovery of access**

* * *

**Screenshot 2 — Request form / request workflow**

Shows:

- Access Package request page
- justification field
- approval details

Purpose:

> 
> Demonstrates **approval workflow and request submission**

* * *

# Where This Goes in the HLD

Typical structure:

    4. Access Packages Operating Model - Governance Workflow (diagram)4.1 Access Request Experience - MyAccess portal overview - screenshots4.2 Access Package Approval Workflow - description of approval logic4.3 Access Lifecycle and Certification - SailPoint certification campaigns

* * *

# Important: What NOT to include in an HLD

Avoid:

❌ step-by-step instructions  
❌ operational runbooks  
❌ screenshots of admin configuration pages  
❌ detailed UI walkthroughs

Those belong in:

- **LLD**
- **Runbook**
- **User Guide**

* * *

# Optional (but strong for governance reviews)

Add one line explaining **why MyAccess is used**:

> 
> The MyAccess portal provides a controlled and auditable mechanism for requesting entitlements, ensuring all access requests are logged, approved through policy-based workflows, and provisioned automatically.

Architecture boards like seeing this.

* * *

# My Recommendation for Your Document

Add **two screenshots only**:

1️⃣ **Access Package catalog view**  
2️⃣ **Request Access screen**

With **~5 lines of explanation**.

This is the sweet spot for an HLD.