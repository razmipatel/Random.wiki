## **Narrative for Attachment – OAT\_Infra\_047: Break-glass Account Test**

### **Objective**

To validate the functionality, accessibility, and control mechanisms associated with the Microsoft Entra ID (Azure AD) Break-glass account in alignment with enterprise PUAM (Privileged User Access Management) controls. The purpose of this test is to confirm that break-glass accounts remain operational during a disaster recovery or identity lockout scenario and that access is auditable and compliant.

* * *

### **Step 1 – Account Availability in CyberArk Vault**

The break-glass account `srv_dirsync@aibonline.onmicrosoft.com` is securely stored in the CyberArk shared vault under the safe **LG-CBR-IDENTITY**.  
The account was located through the CyberArk Accounts View interface to confirm its availability and correct classification as **Unmanaged**, ensuring no automated password rotation interferes with emergency usability.

*(Refer to Screenshot 1 & 2)*

When attempting to retrieve the password, the CyberArk workflow enforces an approval process via Remedy ticket integration. This ensures access is appropriately authorized, traceable, and logged, maintaining compliance with privileged access governance.

* * *

### **Step 2 – Authentication Validation in Entra ID**

Using the credentials retrieved through CyberArk, authentication to the Microsoft Entra ID tenant (**AIB**) was successfully completed.  
The test confirmed that the break-glass account possesses **Global Administrator** privileges as expected and that the account remains permanently excluded from Conditional Access (CA) enforcement and MFA, in accordance with Microsoft’s recommended emergency access design pattern.

*(Refer to Screenshot 3)*

* * *

### **Step 3 – Sign-in Verification**

Sign-in logs from Microsoft Entra ID verified a **successful authentication** into the Azure Portal from a controlled network location (Dublin, IE).  
The sign-in entries show the session’s success status, IP address, and timestamps, confirming that access was achieved and monitored effectively.

*(Refer to Screenshot 4)*

* * *

### **Step 4 – Conditional Access Policy Review**

A review of Conditional Access activity confirmed that **no CA policies were applied** to the break-glass account during the test.  
This aligns with the enterprise policy and Microsoft’s best practices for maintaining an unaffected emergency access path during outages or policy misconfigurations.

*(Refer to Screenshot 5)*

* * *

### **Outcome**

✅ The test successfully demonstrated that:

- The break-glass account is stored securely and retrievable via CyberArk under controlled approval workflows.
- The account maintains active Global Administrator privileges and can access the Entra ID tenant without restrictions.
- Conditional Access policies and MFA enforcement are intentionally bypassed, validating compliance with emergency access configuration.
- All access attempts were logged, traceable, and validated through the Entra ID sign-in logs.

* * *

### **Conclusion**

The break-glass account test for Microsoft Entra ID has passed.  
Identity Management and Cloud Operations teams have validated the end-to-end access and auditing process through CyberArk and Microsoft Entra ID logs.  
The test confirms the account’s readiness for use in emergency or disaster recovery scenarios, with full traceability and compliance to internal PUAM standards.

* * *

## **JIRA Closure Comments**

**Summary:**  
Break-glass account access validation completed successfully for Entra ID.

**Details:**

- Verified account availability in CyberArk (LG-CBR-IDENTITY Safe).
- Validated retrieval workflow with Remedy ticket approval.
- Confirmed successful authentication into Entra ID tenant as Global Admin.
- Confirmed sign-in logs and audit trail for access validation.
- Verified no Conditional Access or MFA policies applied as per break-glass policy.

**Result:**  
✅ Test Passed – Break-glass account functional and compliant with PUAM controls.  
**Next Action:** None required. Card ready for closure.