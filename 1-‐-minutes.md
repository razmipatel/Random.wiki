**Summary of the call**

- The team tested how **SailPoint certification campaigns** interact with **Entra ID Access Packages**.
- The goal was to ensure that **only the Access Package appears in certifications**, not the individual groups or roles inside it.
- A test certification was run, but the results showed **licenses and roles instead of Access Packages**, indicating the application configuration is not set correctly.
- The conclusion was that the **Entra ID application configuration in SailPoint needs to be updated** so the **Access Package object type is the certifiable entitlement**.
- The next step is to involve the **application onboarding/configuration owner (Usha)** to modify the configuration.

* * *

# Detailed Call Summary

## 1. Objective of the session

The purpose of the call was to test whether **SailPoint certification campaigns** could correctly certify **Entra ID Access Packages**.

The intended design:

- Certification reviewers should **only see the Access Package**.
- If the Access Package is revoked:

    - **Entra ID automatically removes the user from all groups inside the package**.
- Reviewers **should not see individual groups or roles**, as this would create confusion.

This aligns with the desired governance model:

    Certification target = Access PackageNOT = individual groups inside the package

* * *

# 2. Configuration issue discovered

During the test, the team examined the **termination options and entitlement revocation behaviour**.

Key finding:

- The application was configured with **“Do Nothing”** for revocation actions.
- If left this way:

    - Certification revocations **will not trigger the connector**.
    - No entitlement changes will occur.

They changed the setting to the **standard termination option used for two-way connectors** so SailPoint could trigger actions.

* * *

# 3. Certification test execution

A test certification campaign was run against the **Entra ID application**.

Steps performed:

1. Attempted to filter entitlements for:

    - **Access Packages**
2. Checked the **object type configuration**
3. Ran a certification to see what entitlements appear.

* * *

# 4. Test results

The certification results did **not show Access Packages**.

Instead, the results showed:

- Licenses
- Roles
- Other unrelated entitlements

This indicated that:

> 
> The Access Package object type is not configured as **certifiable** in the application schema.

Therefore the certification engine **cannot target Access Packages correctly**.

* * *

# 5. Desired behaviour

The correct setup should be:

Certification reviewers see **only the Access Package**, not the underlying components.

Example:

    User: John SmithCertification item:✔ Access Package: Globant-Azure-Developer

Not:

    User: John SmithCertification items:❌ Group 1❌ Group 2❌ Role 1❌ Access Package

Reason:

- Removing the package automatically removes group memberships in Entra ID.
- Showing groups creates **duplicate revocation decisions and governance confusion**.

* * *

# 6. Root cause

The SailPoint **application configuration for Entra ID** likely needs modification.

Specifically:

- **Native Object Type = Access Package**
- Marked as **certifiable entitlement**

This configuration is typically handled during **application onboarding**.

* * *

# 7. Next actions

### 1️⃣ Contact Usha (application configuration owner)

She manages the configuration of onboarded applications.

Task:

- Update the Entra ID application configuration so that:

    - **Only Access Packages are certifiable entitlements**
    - Groups/roles are hidden from certification campaigns.

* * *

### 2️⃣ Re-run certification test

After configuration changes:

- Run a new certification campaign.
- Validate that **only Access Packages appear**.

* * *

### 3️⃣ Test revocation behaviour

Confirm that revoking the package:

- Triggers SailPoint connector
- Removes the package in Entra ID
- Automatically removes user from underlying groups.

* * *

# 8. Governance note raised

If this feature will be used by **AIB managers for certifications**, it must go through:

- End-to-end testing
- UAT
- Certification workflow validation

This ensures it works correctly before being rolled out.

* * *

✅ **Final Outcome**

| Item | Status |
| --- | --- |
| Certification test | Completed |
| Access Packages visible in certification | ❌ Not working |
| Root cause | App configuration missing certifiable object type |
| Required action | Usha to update Entra ID app configuration |
| Next step | Re-run certification after fix |

* * *

💡 **Architectural observation (relevant to your design work)**  
Your approach is actually **the correct governance pattern**:

    SailPoint certifies Access PackagesEntra ID enforces group membership

This avoids **entitlement sprawl in certifications**, which is a common problem when groups are certified individually.