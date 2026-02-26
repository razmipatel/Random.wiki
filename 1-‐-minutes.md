### Key outcomes (what you need to know)

- The call was about **turning an existing Test-only task list into a complete plan for Production**, with **clear owners and dependencies**.
- A major open point is **change classification** (existing vs new service) and whether it triggers **ARB / heavier governance**.
- Delivery to Prod depends heavily on **SailPoint/Entra connector deployments** (Dev → Pre-Prod → Prod), **Access Package build-out**, and a **workaround for PIM-enabled group membership aggregation** until SailPoint ships a fix.

* * *

## Summary of the planning call

### 1) Purpose of the session

- Razmi was helping **Brian** by expanding the plan: ensuring tasks are captured, marked as **Completed / In Progress / Not Started**, and clarifying that “Completed” work is largely **in Test**.
- Focus was on what must happen to move from **Test → Pre-Prod → Prod**, and who owns each activity.

### 2) Governance / Change classification decision (open)

- Raquel (new PM) raised a key issue: is this change an **existing service enhancement** or a **new service**?
- Razmi + Brian’s view: it’s **existing** (so ideally no ARB), but **needs confirmation**.
- Brian will follow up / challenge the classification and potentially involve a more experienced delivery lead (“Don …”) to help navigate the process.
- There’s also a nuance: **Access Packages are “new” as a capability**, and **SailPoint forms may be the first use in the bank**, which could push it toward stricter governance.

### 3) Ownership model for ongoing operations (open)

- Brian has a planned discussion with **Shea (Identity Management team)** to confirm whether they will own **ongoing Access Package creation and maintenance**.
- Ongoing ownership is split:

    - **Entra Entitlement Management side**: potentially owned by Identity Management.
    - **SailPoint side**: still needs clarity, including how exceptions are handled.

### 4) Access Package inputs: “group matrix” dependency

- Because access has historically been done via change requests mapping people to groups, the team needs a **group matrix / role-to-groups mapping**:

    - Example: “Developer type X needs groups A/B/C; developer type Y needs X/Y/Z.”
- Brian to follow up with **Maurice Logan** to produce this matrix.
- This matrix becomes a hard dependency for building consistent Access Packages in Prod.

### 5) Policy decisions still required (Razmi to draft / automate)

They need agreement on policy parameters such as:

- **Approver model** (internal vs external request paths; number/type of approvers).
- **Access duration** (e.g., 90 days vs permanent).
- **How removal happens** (expiration vs certification/access review campaigns).

Razmi confirmed:

- He has already automated **catalogues** and **access packages** creation, and will implement **policies** in a flexible way (duration/logic configurable once decisions are made).
- **Frank** will use Razmi’s automation scripts to create Access Packages—**but only after** the connector is deployed and the group matrix exists.

### 6) SailPoint Entra ID connector rollout (critical path)

- A **new Entra ID connector** is deployed in **Dev** and used for testing / plugin development.
- It still must be deployed into **Pre-Prod** and then **Prod** (owner likely **Ian Siri / SailPoint team**).
- Expected approach:

    - Deploy to Pre-Prod → validate → promote to Prod → validate again.
- A key unknown: whether SailPoint has **fixed deployment windows** (monthly/quarterly) or can deploy ad hoc. Brian noted he’d check.

### 7) PIM-enabled group membership aggregation issue (risk + workaround)

- Current limitation: SailPoint out-of-the-box can aggregate:

    - Entra roles (PIM eligible roles) ✅
    - Standard group memberships ✅
    - **BUT NOT PIM-enabled group memberships** ❌ (eligible membership data).
- Microsoft has resolved a related issue; SailPoint will incorporate it in a **future IIQ version**.
- Until that release exists, Razmi provided a **PowerShell-based workaround** to pull the entitlements; **Sean Gallagher** is assessing how to implement it and how it will appear/behave in SailPoint once ingested.
- Sean’s work was marked ~**10%** (early stage), and this becomes a dependency for enabling the capability in Prod.

### 8) Certifications / Access reviews sequencing

- Once the PIM-group workaround is implemented in Prod, **Sean + J (Infosys)** can:

    - Review groups
    - Configure **certification campaigns**
- Dependency was explicitly called out: **Prod enablement before certification setup**.

### 9) Documentation responsibilities

- **Raquel** owns the delivery framework / control documents and has the latest **HLD/LLD templates/versions (ARB format)**.
- Documentation for the **B2B form** sits with **Simon / Morris** (Razmi not heavily involved there).

### 10) Actions agreed in-call

- Razmi will send wording to help capture the **PIM-group limitation as a formal risk** (dependency on a future SailPoint release).
- Brian will take the expanded plan and “start chipping away,” validating dependencies and confirming deployment schedule/governance path.