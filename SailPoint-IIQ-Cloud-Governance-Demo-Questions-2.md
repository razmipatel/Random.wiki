### **Category 1: Role Modeling & "Groups-Only" Enforcement**

*Focus: Validating your requirement that RBAC must be handled via Groups, not direct assignment.*

**1. The "No Direct Assignment" Guardrail**

- **Scenario:** Attempt to provision a direct Azure Role (e.g., "Contributor") or AWS IAM Policy directly to a user identity via IdentityIQ.
- **The Test:** The system should either block this request or automatically reroute it to provision the user into the corresponding Azure AD Group / AWS Role that holds that permission.
- **Success Criteria:** Validation that the "Groups Only" policy is enforced at the request/provisioning layer, preventing "permission drift."

**2. Direct Assignment Detection & Remediation**

- **Scenario:** Manually assign a direct role to a user in the cloud console (bypassing IdentityIQ). Run an aggregation.
- **The Test:** IdentityIQ should detect this as a policy violation (unmanaged assignment) during the next refresh.
- **Success Criteria:** The system generates a violation report and triggers a workflow to either revoke the direct access or "adopt" it by moving the user into the correct group.

* * *

### **Category 2: Non-Human Identity (NHI) Governance**

*Focus: Managed Identities, Service Principals, and System Accounts.*

**3. System-Assigned Managed Identity Lifecycle**

- **Scenario:** Spin up an Azure VM (or AWS EC2) with a System-Assigned Managed Identity.
- **The Test:** Does IdentityIQ automatically detect this new identity identity? Since it is tied to the resource lifecycle, what happens in IIQ when the VM is deleted?
- **Success Criteria:** IIQ should aggregate the identity, but mark it as "System Managed" (read-only attribute). When the VM is deleted, the identity should be marked inactive or removed from IIQ without manual intervention.

**4. Service Principal Ownership & Certification**

- **Scenario:** An App Registration (Service Principal) has high-privilege permissions (e.g., User.ReadWrite.All).
- **The Test:** Trigger an Access Certification specifically for Non-Human Identities.
- **Success Criteria:** The review should be routed to the *owner* of the Service Principal (not the manager of the service account, since they don't exist). Show how IIQ identifies the "Owner" of a Service Principal if it's not explicitly defined in AD.

**5. User-Assigned Managed Identity Provisioning**

- **Scenario:** A developer requests a User-Assigned Managed Identity for a specific project scope.
- **The Test:** Request the identity via the IIQ catalog.
- **Success Criteria:** Verify that IIQ can provision the standalone identity and immediately associate it with the correct resource group or subscription scope.

* * *

### **Category 3: Cloud Policy & Custom Role Compliance**

*Focus: Your requirement regarding "Resources with custom roles which don't meet our policy."*

**6. "Toxic" Custom Role Detection**

- **Scenario:** Create a Custom Role in Azure/AWS that appears benign but contains a wildcard permission (e.g., `Microsoft.Compute/*` or `iam:Put*`) or violates the "Least Privilege" principle.
- **The Test:** Run a policy scan.
- **Success Criteria:** The Cloud Governance module should flag this *Role Definition* itself as a violation, not just the user holding it. It should identify that the role definition does not meet your internal security policy.

**7. Cross-Cloud Separation of Duties (SoD)**

- **Scenario:** Define an SoD policy that prevents a user from having "AWS Production Admin" and "Azure Production Admin" simultaneously.
- **The Test:** Request the second access for a user who already holds the first.
- **Success Criteria:** The "Cloud Governance" engine should detect the conflict across the two different cloud providers (since the slide emphasizes "Includes all three CSPs") and block the request.

* * *

### **Category 4: Just-In-Time (JIT) & Privileged Access**

*Focus: Reducing standing access for cloud resources.*

**8. Temporary Cloud Access (JIT)**

- **Scenario:** A user needs "Owner" access to a Subscription for 2 hours to fix an issue.
- **The Test:** Request time-bound access via IIQ.
- **Success Criteria:** IIQ provisions the access (via the Group) and strictly de-provisions it after the time window expires. Verify that the "Lifecycle Management" component (from the slide) handles the de-provisioning reliably.

* * *

### **Summary List for the Vendor (Copy/Paste Ready)**

> 
> **Demo Request: Cloud Governance Use Cases**
> 
> To ensure the solution meets our security posture, please include the following scenarios in the demo:
> 
> 1. **Enforcing "Groups Only" RBAC:** Show how the tool prevents direct role assignment to users and forces assignment via Groups.
> 2. **Existing Direct Assignment Cleanup:** Show how the tool detects users who currently have direct permissions (bypassing groups) and how it remediates them.
> 3. **Non-Human Identity Governance:** Show the aggregation and certification process for **Service Principals** and **System-Managed Identities**. specifically:
> 
>     - Who reviews access for a Service Principal?
>     - How are System-Assigned identities handled when the underlying resource (VM) is deleted?
> 4. **Custom Role Policy Analysis:** We have custom roles that often drift from policy. Show how the tool identifies a Custom Role that contains permissions violating our internal policy (e.g., wildcards or over-privileged actions).
> 5. **Cross-Cloud SoD:** Demonstrate a Separation of Duties violation check between an AWS Role and an Azure Group.
>