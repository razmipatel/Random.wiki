## **Change Description**

We will provide Microsoft Cloud Solution Specialist **Pavel Repa** with time-bound guest access to our Azure tenant in order to conduct a Well-Architected Reliability Assessment.

This assessment is being conducted **as part of our Enterprise Agreement with Microsoft** and is supported by the **Cloud Foundations team**.

Guest access will only be active between **09:00 Tuesday 23rd September and 17:00 Friday 26th September**.

Well-Architected Framework – Microsoft Learn<svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg>

The change includes:

1. Updating Entra ID cross-tenant access settings to allow controlled collaboration with Microsoft.

    - Although Microsoft will be allowed as an organisation in cross-tenant settings, **only approved admin roles can invite guest users**.
2. Inviting **Pavel Repa (Cloud Solution Specialist, Microsoft)** as a guest account.
3. Enforcing Conditional Access Policy (CAP) under **B2B\_Globant\_Controls** to apply device compliance and MFA checks.
4. Assigning Reader role via PIM to the required management group scope (**AZZ-RBAC-MG-Root-Reader**).
5. Removing the guest account and reverting cross-tenant settings immediately after the engagement (17:00 Friday 26th September).

* * *

## **Risk Mitigation**

- Access will be restricted to read-only and scoped to the landing zone and required management group only.
- Enforced MFA and device compliance checks via CAP.
- **Users must activate the assigned group via PIM, ensuring just-in-time access with full auditing.**
- Strict time-bound access through PIM with expiry controls.
- Post-assessment cleanup (guest removal + cross-tenant setting removal) will ensure no residual exposure.

* * *

## **Execution Tasks**

### **Task 1 – Guest Account Provisioning (Setup)**

**Execution Date/Time:** 09:00 Tuesday, 23rd September

Steps:

1. Update **Entra ID Cross-tenant access settings** to allow collaboration with *microsoft.com*.

    - Restrict invitation capability to **approved admin roles only**.
2. Invite **Pavel Repa (Cloud Solution Specialist, Microsoft)** as a guest user.
3. Add invited guest user to targeted users under CAP (**B2B\_Globant\_Controls**) to enforce device compliance and MFA checks.
4. Assign **Reader access** at management group scope (**AZZ-RBAC-MG-Root-Reader**) via PIM.

    - Configure PIM assignment with expiry controls ending 17:00 Friday, 26th September.

**Outcome:** Guest user provisioned with **read-only, conditional-access protected, time-bound access**.

* * *

### **Task 2 – Guest Account Deprovisioning (Cleanup)**

**Execution Date/Time:** 17:00 Friday, 26th September

Steps:

1. Remove guest user account (**Pavel Repa**) from Entra ID.
2. Remove *microsoft.com* from **Cross-Tenant Access Settings**.
3. Verify removal of all associated role assignments and CAP references.
4. Confirm rollback and residual access cleanup.

**Outcome:** No residual guest access. Cross-tenant settings reverted to baseline.