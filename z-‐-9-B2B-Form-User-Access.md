## B2B User Onboarding Experience (SailPoint Form)

### B2B Identity Creation and Invitation Flow

The B2B onboarding experience is initiated through the **SailPoint QuickLinks B2B form**, which provides a controlled and standardised workflow for requesting and approving external user access. This replaces the current manual CRQ-driven process with a structured, policy-driven onboarding mechanism.

The request process begins when a sponsor or authorised requester submits a **B2B user creation request** via the SailPoint form. The form captures all required identity and governance attributes, including:

- User details (name, email)
- Partner organisation
- Sponsoring manager / relationship owner
- Start and end dates (access duration)
- Any additional metadata required for governance and lifecycle control

Once submitted, the request enters the configured **approval workflow**, typically involving the relevant **AIB relationship manager, sponsor, or designated approver**. This ensures that all external identities are created with appropriate business justification and ownership.

Following approval:

- The B2B identity is **created in SailPoint** and provisioned into **Entra ID** via the integration layer
- A **B2B invitation email** is automatically generated and sent to the external user

* * *

### Invitation and Access Acceptance

Upon receiving the invitation email, the external user initiates the onboarding process by selecting the **“Accept invitation”** link.

The user is then guided through the standard **Microsoft Entra B2B acceptance flow**, which includes:

- Validation of the inviting organisation (AIB tenant)
- Presentation of the permissions being requested
- Acceptance of **AIB terms and conditions** and consent to the required access

This step ensures that:

- The external user explicitly acknowledges the organisation they are accessing
- Consent is captured for directory access and activity logging
- The onboarding process aligns with Microsoft’s secure B2B collaboration model

* * *

### Access to Azure Resources

Once the invitation is accepted:

- The user is onboarded into the AIB Entra ID tenant as a **B2B guest user**
- The user can access the provided link, typically the **Azure portal**, or other authorised services
- Any baseline access (e.g. partner group membership) defined in the onboarding process is applied

Subsequent access to Azure resources is then governed through the **Access Package model**, ensuring that:

- Additional access must be requested through **My Access**
- Privileged access is granted as **PIM-eligible membership**
- All access remains subject to approval workflows and periodic certification

* * *

## End-to-End B2B User Journey

The B2B onboarding experience can be summarised as follows:

1. **B2B request submitted**  
Sponsor submits a B2B user request via the SailPoint QuickLinks form
2. **Approval workflow completed**  
Request is reviewed and approved by the relevant business owner or relationship manager
3. **Identity provisioned**  
B2B identity is created in SailPoint and provisioned into Entra ID
4. **Invitation email sent**  
External user receives a secure invitation email from Entra ID
5. **User accepts invitation**  
User validates the organisation, accepts permissions, and consents to terms and conditions
6. **User accesses tenant resources**  
User signs in and accesses the Azure portal or other services
7. **Access governed via Access Packages**  
Ongoing access is requested and managed through the Access Package model

* * *

## Suggested placement of the images

Use your images to visually walk the reader through the journey:

### Figure X. B2B onboarding request form (SailPoint QuickLinks)

Place the **B2B form image** here  
→ shows:

- required fields
- governance attributes
- approval action

### Figure Y. B2B invitation email

Place the **invitation email screenshot** here  
→ shows:

- invite context
- accept invitation link

### Figure Z. Invitation acceptance and consent screen

Place the **permissions / consent screen** here  
→ shows:

- terms and conditions
- access consent

### Figure AA. Post-login Azure portal experience

Place the **Azure portal screenshot** here  
→ shows:

- successful onboarding outcome
- user landing experience

* * *

## Suggested figure captions

- **Figure X. SailPoint B2B onboarding request form**
- **Figure Y. Entra ID B2B invitation email**
- **Figure Z. B2B invitation acceptance and consent experience**
- **Figure AA. Azure portal access following successful B2B onboarding**