# **🔷 Globant B2B Access Packages – Design & Decisions Workshop**




# 🔑 **1. Call Objectives (Open Strong)**

- Align on **role-based access model for Globant**
- Agree **Access Package structure (per role vs per value stream)**
- Define **entitlements and RBAC group mappings**
- Confirm **non-prod vs prod access strategy**
- Identify **approvers and governance controls**
- Validate **user identity + collaboration tooling needs**

* * *

# 🧭 **2. Anchor the Design Principles (Set Guardrails Early)**

State these upfront to avoid drift:

- Access is **role-based, not resource-based**
- Access is **granted via Access Packages only**
- **Non-prod by default** for external users
- **PIM + RBAC groups = enforcement layer**
- External users are **time-bound and governed**


### **Objective**

Define a **role-based, governed access model** for Globant using Entra ID Access Packages to enable secure, scalable self-service access.

* * *

## **1. Access Model**

- Role-based vs Value Stream (PES, EDB, CRD)?
- Recommendation: **Role-based packages**, optionally scoped by value stream

* * *

## **2. Environment Strategy**

- Non-Prod (Dev/Test): ✅ Standard access
- Production Read: ⚠️ Exception-based
- Production Admin: ❌ Not permitted

* * *

## **3. Proposed Access Packages**

- **Platform Reader** → Subscription Reader + AKS Reader
- **Platform Operator** → + AKS Admin (PIM)
- **SQL Owner** → SQL DB Owner
- **SQL Reader** → SQL DB Reader

* * *

## **4. Entitlement Model**

- Access via **AZZ-RBAC groups only**
- No direct role assignments
- All admin roles **PIM-enabled**

* * *

## **5. Identity & User Model**

- Will all users have **AIB Staff ID?**
- If not → define **unique external identifier**

* * *

## **6. Collaboration Access**

- Do all users need **Jira / Confluence?**
- Recommendation: **Separate Access Package (not bundled)**

* * *

## **7. Governance & Approval**

- Approvers = **Workload Owners**
- External users:

    - Approval required
    - Time-bound access
    - Mandatory access reviews

* * *

## **Key Outcomes Required**

- Agreed **role model & package structure**
- Confirmed **entitlements per role**
- Defined **approvers & policies**
- Decision on **Prod access & collaboration tools**

* * *

### **💬 Guiding Principle**

**“Access is assigned to roles via packages — not directly to users.”**