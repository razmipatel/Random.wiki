### Access Request Experience (My Access Portal)

The user access experience is delivered through the **Microsoft Entra ID My Access portal**, which provides a self-service interface for requesting access to governed resources through **Access Packages**. This gives both **internal users** and approved **B2B users** a consistent and user-friendly mechanism for requesting access, while ensuring that all requests remain subject to defined policy controls, approval workflows, and audit logging.

Through the My Access portal, users can browse or search for the Access Packages that have been made available to them. Package visibility is controlled by **Entra ID Entitlement Management policies**, meaning users will only see packages that are relevant to their population, such as internal users or members of a specific **Connected Organisation**. Each Access Package presents a summary of the access being requested, including the underlying resources or roles that will be assigned if the request is approved.

When submitting a request, the user is prompted to provide the information required by policy, such as **justification**, **business context**, and, where configured, a requested duration. This ensures that approvers have sufficient context to make an informed decision and that all requests are captured in a structured and auditable form. Once submitted, the request enters the defined approval workflow and generates the necessary notifications to approvers and other stakeholders.

Following approval, **Entra ID Governance** automatically provisions the access associated with the Access Package. In this design, this will typically result in the user being assigned **PIM-eligible membership** in one or more **AZZ-RBAC Entra ID security groups** rather than being granted direct standing privilege. The requester is then notified of the outcome by email, providing a clear and traceable user experience from request through to fulfilment.

Overall, the My Access portal provides a controlled and auditable front-end for request-based access management. It improves the end-user experience by replacing manual email and CRQ-driven processes with a standard self-service workflow, while ensuring that access requests are governed through policy-based approval, automatic provisioning, and full audit visibility.

* * *

## User Experience Stages

The user access journey through the My Access portal can be summarised as follows:

1. **Browse available Access Packages**  
The user signs in to the My Access portal and views the Access Packages available to them.
2. **Search and review package details**  
The user can search for relevant packages, review the package description, and view the resources included in the package.
3. **Submit an access request**  
The user selects the required package and provides the required business justification and any additional information defined by policy.
4. **Approval workflow is triggered**  
The request is routed to the configured approver or approvers, with email notifications and approval actions handled through Entra ID Governance.
5. **Access is provisioned automatically**  
Once approved, the Access Package assignment is created and the defined access is provisioned automatically.
6. **User receives notification of outcome**  
The requester receives email confirmation that the request has been approved and access has been assigned.

* * *

## Suggested placement of the images

A clean way to lay this section out would be:

### 5.x User Access Experience

**Introductory paragraph**

**Figure X. My Access portal – Access Package catalogue and request experience**  
Use the **Request Flow** image here, as it shows:

- available Access Packages
- package details
- justification and request submission

Then continue with a short paragraph explaining the request submission experience.

**Figure Y. Approval workflow in My Access and email notification**  
Use the **Approval Flow** image next, as it shows:

- email approval prompt
- approval screen
- request history and decision capture

Then continue with a short paragraph explaining how approvals are actioned.

**Figure Z. Approval notification to requester**  
Use the **Approval Notification** image last, as it shows:

- the user confirmation email after approval

This gives you a very natural sequence:

- request
- approve
- notify

* * *

## Optional shorter version

If you want a tighter HLD version:

### Access Request Experience (My Access Portal)

Users request access through the **Microsoft Entra ID My Access portal**, which provides a self-service interface for browsing and requesting Access Packages. Internal users and approved B2B users can view only those packages made available to them through Entitlement Management policy. Each package presents the resources included in the request, allowing the user to select the required access and provide the business justification needed for approval.

Once submitted, the request enters the configured approval workflow, with notifications sent to the relevant approvers. After approval, **Entra ID Governance** automatically provisions the required entitlements. In this design, that will typically result in the user being assigned **PIM-eligible membership** in the relevant **AZZ-RBAC groups**. The requester is then notified of the outcome by email. This provides a consistent, policy-driven, and auditable user experience for requesting governed access.

* * *

## Suggested figure captions

- **Figure X. My Access portal – Access Package catalogue and request submission**
- **Figure Y. Access Package approval workflow in My Access**
- **Figure Z. Approval notification sent to the requester**