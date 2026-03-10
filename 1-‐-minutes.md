# Call Summary

## 1. Purpose of the Session

The call focused on reviewing and testing the **SailPoint B2B user onboarding form** that creates external users and integrates with **Entra ID B2B invitations and group assignment**.

The objective was to validate:

- The **workflow logic**
- **Approval steps**
- **Email notifications**
- **Group assignment for partners**
- The overall **end-to-end onboarding flow**

* * *

# 2. Current Implementation Status

### B2B Form Workflow

The form currently supports:

1. **Request creation**
2. **Manager approval**
3. **Governance group approval**
4. **B2B user creation**
5. **User invitation to Entra ID**
6. **Assignment to the partner baseline group**

The test demonstrated that:

- Workflow approval logic works.
- Email notifications are triggered.
- Actions (approve/reject) behave correctly in the workflow.

However, some capabilities are **not yet fully implemented or testable**.

* * *

# 3. Key Technical Limitations Identified

### 1. Email Notifications

- Notifications are currently **redirected to files** on the server.
- Access to the server is required to verify email outputs.
- Full validation will only be possible in **pre-production**.

* * *

### 2. Lifecycle Management Not Yet Implemented

Lifecycle automation (e.g., **automatic offboarding based on end date**) is still being developed.

Current status:

- Start date and end date logic partially defined.
- End date constraints expected (30–180 days).
- **Automatic deprovisioning logic still under investigation.**

* * *

### 3. Domain Validation Missing

The form currently does **not validate whether the email domain matches the selected partner**.

Example problem:

- User selects **Accenture** as partner
- Email entered = `user@avanade.com`

This would incorrectly assign the user to the wrong partner group.

**Action:**  
Implement domain validation.

Possible implementation:

- Match **email domain ↔ partner group naming convention**.

* * *

# 4. Proposed Solution – Central Configuration (Custom Object)

The team agreed to create a **central configuration file (custom object)** that the form will read dynamically.

This will store partner configuration data.

### Example Structure

For each partner the configuration will contain:

| Attribute | Purpose |
| --- | --- |
| Partner name | Used in form dropdown |
| Email domain | Validation rule |
| Baseline B2B group | Entra group to assign |
| Redirect URL | Invitation redirect |
| Manager approval group | First approval step |
| Governance group | Secondary approval |

Example entry:

    Partner: AccentureDomain: accenture.comBaselineGroup: AZZ-RBAC-B2B-AccentureRedirectURL: https://portal.aib.ieManagerGroup: Accenture-Relationship-Managers

* * *

### Benefits of This Approach

- **Future-proof**
- No need to modify the form for each new partner
- Easier onboarding of new partners
- Centralized configuration management

* * *

# 5. Partner Onboarding Process Alignment

The discussion clarified that **SailPoint configuration will be part of the wider partner onboarding process**.

Steps will include:

1. Create **partner B2B group in Entra ID**
2. Configure **Conditional Access policies**
3. Enable **cross-tenant authentication**
4. Configure **SailPoint custom object**
5. Enable onboarding through the form

This ensures governance consistency.

* * *

# 6. Approval Workflow

Current approval flow:

1️⃣ Request submitted  
2️⃣ **Relationship Manager approval**  
3️⃣ **B2B Governance group approval**  
4️⃣ Account creation and invite

Future improvement:

- Approver should be **automatically selected based on partner**.
- The user requesting access should **not select the manager manually**.

* * *

# 7. Testing Constraints

Testing limitations include:

- Email verification not possible yet.
- Domain validation not implemented.
- Lifecycle automation incomplete.
- Only one partner group currently exists.

To properly test the system the team needs:

- Additional **partner groups**
- Additional **work groups**
- Multiple **test domains**

Example test partners:

- Avanade
- Accenture
- IBM

* * *

# 8. UI Limitation

A minor SailPoint UI limitation was identified:

- Form buttons cannot dynamically change labels depending on context.
- The same form must support **requester and approver actions**.

Workaround:

- Use a **generic label** (Approve / Reject / Next).

* * *

# 9. Actions and Next Steps

### Mike

- Implement **email domain validation**
- Build **custom object configuration**
- Continue work on **lifecycle automation**
- Redesign configuration structure

* * *

### Razmi

- Create **additional test partner groups**
- Provide **test partner domains and URLs**

* * *

### Simon

- Send **summary email with confirmed requirements**
- Coordinate next **testing round**

* * *

### Team

- Perform **full workflow test** once updates are completed.

* * *

# 10. Next Milestone

A **second testing session is planned (likely tomorrow)** once:

- Configuration logic is updated
- Additional test partners exist
- Lifecycle logic progresses further