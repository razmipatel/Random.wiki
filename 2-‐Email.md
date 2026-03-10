Actions and Updates Required for B2B Onboarding Form


Hi Mike,

Thanks for the session earlier. To help move the B2B onboarding workflow forward, I’ve summarised the specific updates and development tasks that we discussed.

**1. Email Domain Validation**  
Please implement validation to ensure the email domain entered in the form matches the selected partner.  
For example:

- If the partner selected is **Accenture**, the email must end with **@accenture.com**.
- If the partner selected is **Avanade**, the email must end with **@avanade.com**.

This validation should prevent incorrect partner selection and ensure the user is added to the correct baseline B2B group.

**2. Custom Object / Configuration File for Partner Settings**  
We agreed to implement a single configuration source (custom object) that the form can reference dynamically. This should include the following attributes per partner:

- Partner name (used in the form dropdown)
- Email domain for validation
- Baseline Entra ID B2B group (e.g. AZZ-RBAC-B2B-[Partner])
- Redirect / invitation URL
- Relationship Manager approval group
- Governance approval group (if applicable)

The goal is that when a partner is selected in the form, these values are automatically retrieved without needing to modify the form logic when new partners are added.

**3. Dynamic Form Behaviour**  
Based on the partner selected in the dropdown, the form should automatically:

- Validate the email domain
- Identify the correct **baseline B2B group**
- Identify the correct **approval group / relationship manager**
- Use the correct **redirect URL**

This should all be driven from the configuration object rather than hardcoded logic.

**4. Lifecycle / End-Date Logic**  
Please continue the work on lifecycle handling for the request. Specifically:

- Start date must be **today or a future date**
- End date must be **within the allowed range (e.g. 30–180 days)**
- Implement the **automatic offboarding / lifecycle handling** once the end date is reached.

**5. Email Notification Verification**  
Currently the email notifications are being written to file and cannot be fully verified.  
Please confirm:

- How we can verify notification delivery in **pre-prod**
- Whether any additional configuration is required to validate email templates.

**6. Test Preparation for Multiple Partners**  
To support proper testing, we will create additional partner groups in Entra ID. Once available, please ensure the form logic supports multiple partner entries so we can test:

- Domain validation
- Correct group assignment
- Correct approval routing.

**Next Step**

Once the above items are implemented, we can run another **end-to-end test of the full workflow**.

Please review the list above and confirm:

- Anything I may have missed
- What actions you will take on your side
- An estimate of when the updates will be ready for the next test.

Thanks again.

Best regards,  
Razmi