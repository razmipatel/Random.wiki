**Summary (Key Points First)**  
For an OAT test card like *OAT\_Infra\_015 – Access Management Process*, the most effective approach is:

1. **Use the Test Steps section** *only if you are validating a process flow step-by-step* (e.g., “check JML automation”, “check PIM activation logs”).
2. **If the objective is to validate documentation exists and is compliant**, then **you do NOT need detailed test steps** — instead,

    - Provide **screenshots** from the official documentation,
    - Provide **links** to the Confluence pages where this documentation lives,
    - Add a short statement confirming the documentation meets OAT criteria.

This card appears to be a **documentation validation check**, not a functional workflow test — so screenshots + links + a short confirmation is the cleanest and most appropriate approach.

* * *

## Recommended Approach for Your Card

### ✔️ **1. Keep the Description Focused on the Purpose**

State that the objective is to confirm:

- Documentation exists
- It is consistent, traceable, compliant
- Processes for permissions, RBAC, PIM, JML, B2B etc. are clearly documented

(You already have this text drafted — just tidy it.)

* * *

### ✔️ **2. Add Screenshots of Relevant Evidence**

From the materials you shared, include screenshots from:

- Identity Governance
- Account Lifecycle Management (JML)
- Privileged Access Governance
- IAM & RBAC Model
- RBAC Naming Convention
- PIM Model
- External Identities Governance

These directly prove that:

- Processes exist
- They are documented
- They follow least privilege and governance requirements

Attach these screenshots to the card under **Attachments** or embed them inside **Test Details**.

* * *

### ✔️ **3. Add Confluence Links**

Include direct links to:

- **IAM & RBAC Model** page
- **PIM Model and Privileged Access** page
- **External Identities** page
- **JML / Lifecycle Management** documentation
- Any Cloud Foundations governance overview page

This satisfies the OAT requirement for “traceability”.

* * *

### ✔️ **4. Minimal Use of Test Steps (Optional)**

Since this is a *documentation validation test*, you can keep the test steps extremely light.  
Example:

| Test Step | Test Data | Expected Result |
| --- | --- | --- |
| Review Identity Governance documentation | Confluence links provided | Documentation exists, is current, and aligns with RBAC & PIM requirements |
| Review RBAC & PIM model | Confluence links provided | RBAC architecture documented and consistent |
| Review External Identities governance | Confluence links provided | Controls for B2B access documented |

If you prefer, you can skip steps entirely — many teams write a single step:  
**“Validate documentation present and compliant”**.

* * *

### ✔️ **5. Provide a Final Sign-Off Statement**

At the bottom of the card:

> 
> Documentation reviewed and confirmed to be aligned with AIB Cloud Foundation access management standards. Screenshots and links attached as evidence.

* * *

## Strategic Recommendation

Given the nature of this OAT card, **screenshots + links + one or two light test steps** is the best balance.  
You avoid unnecessary complexity while meeting audit and traceability expectations.

* * *

## A Question to Strengthen the Card

Do you also want to include a short **mapping matrix** showing which documentation section satisfies which OAT requirement?  
This can make the card “audit-proof” and highly defensible.