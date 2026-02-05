**Microsoft Entra ID Access Packages** *Deep Dive into Identity Governance Self-Service*

* * *

## **Slide 1: Title Slide**

**Microsoft Entra ID: Access Packages** Comprehensive Guide to Identity Governance Self-Service

*Deep Dive: Architecture, Configuration, and Lifecycle Management*

*Note: Excludes Access Reviews – focused strictly on Access Package functionality*

* * *

## **Slide 2: Agenda**

1. **Fundamentals**: What are Access Packages?
2. **Architecture**: Catalogs, Resources, Policies
3. **User Experience**: The Request & Approval Flow
4. **Administrative Deep Dive**: Configuration & Management
5. **Lifecycle Management**: Assignment, Expiration, Extension
6. **Advanced Capabilities**: Custom Extensions, Multi-stage Approvals
7. **Integration Scenarios**: PIM, B2B, Dynamic Groups
8. **Automation**: Graph API & PowerShell
9. **Best Practices & Licensing**

* * *

## **Slide 3: What Are Access Packages?**

**Definition**

- A **bundle of resources** (groups, apps, SharePoint sites, roles) with an associated **policy** governing assignment
- Enables **self-service access requests** with automated provisioning/de-provisioning
- Central component of **Entra ID Identity Governance**

**Core Value Proposition**

- **Decentralize access management** while maintaining centralized governance
- **Time-bound access** with automatic expiration
- **Standardized access packages** for repeatable scenarios (Onboarding, Project-based access)
- **Separation of duties**: Resource owners manage catalogs; IT manages infrastructure

**What This Is NOT**

- Not Access Reviews (recertification) – we focus on the *granting* and *lifecycle* of access, not periodic certification
- Not PIM (Privileged Identity Management) – though they integrate
- Not dynamic group membership – though they complement each other

* * *

## **Slide 4: Architecture Overview – The Four Pillars**

    ┌─────────────────────────────────────────────┐│ ACCESS PACKAGE ││ (The "SKU" or "Product" users request) │├──────────────┬──────────────────────────────┤│ CATALOG │ POLICY ││ (Container │ (Who can request, ││ of resources│ who approves, ││ + managers) │ duration, ││ │ questions) │├──────────────┴──────────────────────────────┤│ RESOURCES ││ (Groups, App roles, SharePoint, Sites, ││ Entra roles via PIM) │└─────────────────────────────────────────────┘

**Key Distinction**: A single Access Package can have **multiple policies** targeting different audiences (e.g., Employees vs. Contractors vs. Direct assignments)

* * *

## **Slide 5: Deep Dive – Catalogs**

**Definition**: Administrative containers that define the boundary of delegation

**Catalog Properties**

- **Status**: Available/Unavailable (soft delete capability)
- **Created By**: System (General catalog) vs. Custom
- **Resource Visibility**: Scoped to catalog owners

**Catalog Roles** | Role | Permissions | |------|-------------| | **Catalog Owner** | Add/remove resources, create packages, assign package managers | | **Access Package Manager** | Create/edit packages within the catalog, manage policies | | **Catalog Reader** | View-only (auditors) |

**Best Practice**: Create catalogs aligned with business functions

- "Marketing Resources"
- "Finance Applications"
- "Project Alpha (Contractors)"

**Important**: Resources must be **added to a catalog** before they can be included in packages. This is the security boundary.

* * *

## **Slide 6: Deep Dive – Resource Types**

**Supported Resource Types in Entra ID Governance**

1. **Groups & Teams**

    - Security groups (cloud only)
    - Microsoft 365 Groups (creates Team access automatically)
    - *Limitation*: Cannot nest on-premises synced groups if complex dynamic rules exist
2. **Applications**

    - Enterprise Applications (Service Principals)
    - Application roles (e.g., "Admin", "User", "Contributor")
    - SAML/OIDC apps supported
3. **SharePoint Online**

    - Sites (Communication sites, Team sites)
    - Specific permission levels: Owner, Member, Visitor
    - Granular site-level access without group membership
4. **Entra Roles (via PIM integration)**

    - Eligible assignments for directory roles
    - Resource roles (Azure subscriptions, Management Groups)

**Not Supported**: Exchange Online mailboxes (workaround via Groups), on-premises AD resources directly (requires entitlement management for on-premises - hybrid setup)

* * *

## **Slide 7: Deep Dive – Policies (The Brain)**

**Policy Components** – Defines the "Rules of Engagement"

**1. Request Settings**

- **Who can request**:
    - Specific users/groups (internal)
    - Connected organizations (B2B)
    - External email addresses (ad-hoc B2B)
    - None (Direct assignment only)

**2. Approval Settings**

- **Single-stage approval**: One approver pool
- **Multi-stage approval**: Sequential approval (e.g., Manager → Resource Owner)
- **Self-approval**: Automatic provisioning (rare, for low-risk)
- **No approval**: Direct assignment workflows

**3. Requestor Information**

- **Required questions**: Free text, Multiple choice, Short text, Long text
- **Required attestations**: "I agree to terms" checkboxes
- **Attachments**: Requestor can upload files (requires specific config)

**4. Lifecycle Settings**

- **Assignment duration**:
    - Permanent (until revoked)
    - Temporary (days/hours specific)
    - Expiration date
- **Extension options**: Allow users to request extensions before expiration
- **Re-certification**: *Note: This triggers Access Reviews (out of scope)*

* * *

## **Slide 8: Policy Deep Dive – Approval Workflows**

**Single-Stage Approval**

- **Primary Approver**: Manager, Specific users/groups, Self as approver
- **Backup approver**: If primary doesn't respond in X days
- **Delegation**: Approver can delegate to another user ad-hoc

**Multi-Stage Approval (Sequential)**

- **Stage 1** (e.g., Line Manager approval) → **Stage 2** (e.g., Data Owner approval)
- Each stage has independent:
    - Approver pool
    - Timeout duration (days)
    - Escalation path

**Approval Decision Options**

- **Approve**: Optionally modify end date (shorten duration)
- **Deny**: Must provide justification (visible to requestor)
- **Reassign**: Send to different approver

**Delegation vs. Alternate Approvers**

- **Delegate**: One-time transfer of this specific request
- **Alternate**: Pre-defined backup if primary is unavailable

* * *

## **Slide 9: The Request Process – Technical Flow**

    User initiates request ↓[Policy Validation] → Eligible? (Scope, existing assignments) ↓[Approval Required?] ┌──┴──┐ YES NO → [Provisioning] ↓[Approval Workflow] → Timeout handling ↓[Provisioning Engine] ↓[Resource Assignment] (Add to group, assign app role, etc.) ↓[Notification] → Requestor + Manager (if configured)

**Key Technical Details**:

- **Request states**: Submitted → Pending Approval → Delivered → Delivering (with error) → Expired
- **Error handling**: If one resource fails, others may succeed (partial provisioning)
- **Transaction ID**: Each request has a unique correlation ID for troubleshooting

* * *

## **Slide 10: User Experience – My Access Portal**

**Portal Location**: `https://myaccess.microsoft.com` (or tenant-specific)

**Requestor View**

1. **Available Packages**: Filter by catalog, Search by keyword
2. **Package Details**:
    - Description & Purpose (rich text supported)
    - Resource list (transparency into what they get)
    - Duration (how long it lasts)
    - Approval chain (who will approve)
3. **Request Workflow**:
    - Justification text (required/optional)
    - Answer policy questions
    - Business justification
    - Submit with optional start date (future access)

**Active Access View**

- **Currently assigned**: Active packages with expiration countdown
- **Pending requests**: Track approval status (who is currently reviewing)
- **History**: Past expired/revoked access
- **Extend access**: Request extension button (triggers new approval workflow)

* * *

## **Slide 11: Assignment Lifecycle Management**

**Assignment States**

1. **Delivered**: Active and provisioned
2. **Expired**: Time limit reached, resources removed (de-provisioned)
3. **Removed**: Admin or system removal before expiration
4. **Extended**: Duration increased via extension request

**Expiration Behavior**

- **Grace period**: None. Upon expiration, resources are removed immediately unless extension approved beforehand
- **Notification schedule**:
    - 14 days before expiration
    - 7 days before
    - 1 day before
    - Day of expiration

**Extension Workflows**

- Users can request extension 14 days before expiration
- Triggers same approval workflow as initial request
- Can be auto-approved for specific policies (if configured via extension rules)

**Direct Assignments**

- Admin bypasses request workflow
- Can set specific start/end dates
- No approval required (ideal for automated onboarding scripts)

* * *

## **Slide 12: Advanced Features – Custom Extensions**

**Integration with Azure Logic Apps**

**Trigger Points**

1. **Request created**: For logging or preliminary validation
2. **Request approved**: Before provisioning (e.g., create ticket in ServiceNow)
3. **Grant access**: After successful provisioning (e.g., send Teams notification)
4. **Remove access**: Upon expiration/removal (e.g., close ticket, archive data)

**Common Use Cases**

- **Ticket integration**: Create ITSM ticket upon request, close on provisioning
- **Additional provisioning**: Trigger complex workflows in external systems
- **Validation**: Query external database to validate request eligibility before approval
- **Notifications**: Custom email templates via Logic Apps (beyond native notifications)

**Implementation**

- Custom extension attached to **Policy**
- Logic App must have valid Entra ID managed identity
- Timeout handling: 3 hours max for custom extension execution

* * *

## **Slide 13: Integration with Privileged Identity Management (PIM)**

**The "Just Enough Access" Model**

**How It Works**

1. Access Package includes **Entra role** or **Azure resource role**
2. User requests package → Gets **eligible** PIM assignment (not active)
3. User must activate role via PIM (time-bound, justification required)
4. Access Package manages the **underlying eligibility**; PIM manages the **activation**

**Configuration Requirements**

- PIM must be enabled for the role
- Access Package assigns "Eligible" status (not "Active")
- Role settings in PIM still apply (MFA, approval, ticket info)

**Use Case**

- Project-based privileged access: User added to "Contributor" role via Access Package for 6 months, but must activate daily with MFA

* * *

## **Slide 14: External User Scenarios (B2B)**

**Connected Organizations**

- Pre-established trust with partner Azure AD tenants
- Users from those tenants see packages in their own My Access portal (federation)

**Specific Allowed Partners**

- Whitelist specific external domains
- Users authenticate via B2B process, then request access

**Ad-hoc External Users**

- Allow any email address (Microsoft Account or any email)
- Access package request triggers B2B invitation process
- **Critical**: Request is pending until user redeems invitation

**Lifecycle Integration**

- When Access Package expires for external user:
    - Access removed from resources
    - **Guest account remains** in directory (unless configured to block)
    - Best practice: Pair with access reviews (out of scope) or manual cleanup

**Terms of Use**

- Can require acceptance of ToU before granting access (separate from Access Package policy)

* * *

## **Slide 15: Automation – Microsoft Graph API**

**Key Endpoints** (`beta` and `v1.0` supported)

**Catalog Management**

    GET /identityGovernance/entitlementManagement/accessPackageCatalogsPOST /identityGovernance/entitlementManagement/accessPackages

**Request Management**

    POST /identityGovernance/entitlementManagement/accessPackageAssignmentRequests# Body includes: targetUserId, assignmentPolicyId, accessPackageId

**Direct Assignment (Admin)**

    # Bypass approval workflow$request = @{ requestType = "AdminAdd" accessPackageAssignment = @{ targetId = $userId assignmentPolicyId = $policyId accessPackageId = $packageId }}

**Querying Assignments**

    GET /identityGovernance/entitlementManagement/accessPackageAssignments# Filter by state, expiredDateTime, target user

* * *

## **Slide 16: Automation – PowerShell Examples**

**Using Microsoft Graph PowerShell SDK**

    # Connect with appropriate scopeConnect-MgGraph -Scopes "EntitlementManagement.ReadWrite.All" # Create a new Access Package$params = @{ displayName = "Marketing Campaign Access" description = "Access to campaign tools for 90 days" catalog = @{ id = "catalog-guid-here" }}$package = New-MgEntitlementManagementAccessPackage -BodyParameter $params # Assign directly (no approval)$assignmentParams = @{ requestType = "adminAdd" accessPackageAssignment = @{ accessPackageId = $package.Id targetId = $userId assignmentPolicyId = $policyId }}New-MgEntitlementManagementAssignmentRequest -BodyParameter $assignmentParams

**Reporting: Export all assignments expiring in 30 days**

    Get-MgEntitlementManagementAssignment ` -Filter "schedule/expiration/endDateTime lt 2024-03-01 and state eq 'Delivered'"

* * *

## **Slide 17: Reporting and Auditing**

**Native Reports (Entra Portal)**

- **Assignment activity**: Who requested what, when, and status
- **Resource assignments**: Cross-reference which users have access to specific resources via packages
- **Expired assignments**: Historical view of de-provisioned access

**Audit Logs**

- **Log location**: Entra ID &gt; Monitoring &gt; Audit logs
- **Key activities**:
    - `Create access package`
    - `Add resource to catalog`
    - `Process access package assignment request`
    - `Remove access package resource`

**Log Analytics Integration**

- Export audit logs to Log Analytics
- Create custom KQL queries:

    AuditLogs| where ActivityDisplayName contains "access package"| extend PackageName = tostring(TargetResources[0].displayName)| summarize count() by PackageName, bin(TimeGenerated, 1d)

**Who Has Access to What?**

- Complex query required due to intermediary of packages
- Must join Access Package Assignment → Access Package → Resource → User

* * *

## **Slide 18: Security Considerations**

**Privileged Access Management**

- **Catalog isolation**: Separate catalogs for high-risk resources
- **Emergency access**: Ensure break-glass accounts are excluded from package-requirements (or have permanent assignments)

**Attack Vectors**

- **Policy misconfiguration**: Overly permissive "Who can request" settings
    - *Mitigation*: Regular audit of policies, use connected orgs vs. "All users"
- **Approval delegation abuse**: Approver delegates to less-authorized user
    - *Mitigation*: Disable delegation in sensitive policies
- **Custom extensions**: Logic Apps with excessive permissions
    - *Mitigation*: Least privilege managed identity

**Data Loss Prevention**

- Requestor questions may contain sensitive data
- Audit logs retain justification text (consider data residency)

**External User Risks**

- Automatic invitation redemption upon approval
- Ensure conditional access policies target "Guest/External users" from packages appropriately

* * *

## **Slide 19: Best Practices – Design & Governance**

**Catalog Design**

- **Avoid the "General" catalog** for business-critical resources
- **Naming convention**: `[Department] - [Resource Type] - [Sensitivity]`
- **Resource lifecycle**: Remove stale resources from catalogs to prevent accidental inclusion

**Policy Design**

- **Default to shortest viable duration**: Prefer 30/90 days over permanent
- **Approval redundancy**: Always set backup approvers for critical access
- **Question design**: Use multiple choice over free text for reporting/validation

**Operational Hygiene**

- **Regular access audits**: Even without Access Reviews, audit package compositions quarterly
- **Versioning**: Use description fields to track package versions (v2.0, v2.1)
- **Documentation**: Maintain external spreadsheet mapping Packages to Business Owners

**Hybrid Scenarios**

- For on-premises resources: Use Access Packages to manage cloud group membership, then sync to AD via Connect (group writeback)

* * *

## **Slide 20: Licensing Requirements**

**Required Licenses**

| Feature | License Requirement | |---------|-------------------| | **Basic Access Packages** | Entra ID P2 (or Entra ID Governance) | | **Custom Extensions** | Entra ID Governance (formerly AD Premium P2 + Identity Governance) | | **PIM Integration** | Entra ID P2 minimum | | **Multiple stages of approval** | Entra ID Governance | | **Questions & Answers** | Entra ID P2 |

**Important Notes**

- **Requestors need P2**: Users requesting access must have P2 licenses
- **Approvers do not need P2**: Approving users don't consume licenses
- **External users**: 1:5 ratio applies (1 paid license covers 5 guest users for Access Packages)

**Cost Optimization**

- Use dynamic groups within packages to avoid individual licensing for group-based features
- Consider Microsoft Entra Suite (includes PIM, Access Packages, and Verified ID)

* * *

## **Slide 21: Common Scenarios & Use Cases**

**Scenario 1: Project-Based Access**

- Package: "Project Phoenix - Engineering"
- Resources: Azure DevOps project, Engineering Teams group, Jira instance
- Policy: 6-month duration, Manager approval required, auto-extension disabled
- Audience: Internal employees only

**Scenario 2: Contractor/Partner Onboarding**

- Package: "External Auditor - Financial Data"
- Resources: Specific SharePoint site (Visitor), Power BI app
- Policy: 30-day duration, Dual approval (Procurement + Data Owner), specific email domain allowed
- Audience: Connected organization (vendor tenant)

**Scenario 3: Privileged Emergency Access**

- Package: "Tier 2 Support - Weekend Coverage"
- Resources: PIM-eligible Helpdesk Admin role, ServiceNow admin app
- Policy: 48-hour duration, Self-activation via PIM after package approval
- Audience: Specific security group members only

**Scenario 4: Cross-Department Collaboration**

- Package: "Marketing to Sales Handoff"
- Resources: Shared Teams channel (via M365 Group), CRM read access
- Policy: Until end of quarter, single approval from resource owner

* * *

## **Slide 22: Troubleshooting Common Issues**

**Issue: "User cannot see package"**

- Check: User in scope of policy? (Which users/groups can request)
- Check: Catalog marked "Available"?
- Check: Package marked "Available"? (Hidden vs Visible)
- Check: For external users - is their domain allowed?

**Issue: "Approval stuck/timed out"**

- Check: Approver exists (not disabled/deleted)?
- Check: Escalation path configured?
- Resolution: Admin can "Override" and approve directly via Graph API

**Issue: "Resources not provisioning"**

- Check: Service principal permissions (Group.ReadWrite.All for groups)
- Check: Resource still exists in catalog? (If deleted, package breaks)
- Check: External user redeemed invitation? (PendingAcceptance state)

**Issue: "Extension denied but user still has access"**

- Check: Did assignment actually expire? (Time zones)
- Check: User has separate direct assignment outside of package?
- Check: Resource is also assigned via different package?

* * *

## **Slide 23: Migration & Implementation Strategy**

**Phase 1: Foundation (Weeks 1-2)**

- Enable Entra ID P2 licensing
- Identify catalog owners (business delegates)
- Create initial catalogs (3-5 max)
- Add high-value, low-risk resources first

**Phase 2: Pilot (Weeks 3-6)**

- Build packages for one department
- Implement single-stage approval
- Monitor request volume and errors
- Gather feedback on My Access portal UX

**Phase 3: Expansion (Weeks 7-12)**

- Add multi-stage approvals
- Implement custom extensions for ticketing
- Onboard external partners (B2B)
- Introduce time-bound expiration (30/60 days)

**Phase 4: Optimization (Ongoing)**

- Refine policies based on approval times
- Automate direct assignments for birthright access
- Integrate with HR systems via Graph API

* * *

## **Slide 24: Summary – Key Takeaways**

**Core Concepts**

- **Access Packages** decouple resource management from user management
- **Catalogs** provide security boundaries for delegation
- **Policies** are reusable templates defining who, how, and how long

**Critical Success Factors**

1. **Governance First**: Define catalog ownership before technical implementation
2. **Time-bound by Default**: Avoid permanent assignments unless absolutely necessary
3. **Automate the Friction**: Use custom extensions for ticketing, not manual processes
4. **External is Native**: B2B is a first-class citizen in Access Packages, not an afterthought

**Next Steps**

- Audit current group memberships candidates for package conversion
- Identify 3 pilot use cases with clear business owners
- Establish naming conventions and lifecycle policies

* * *

## **Slide 25: Resources & References**

**Documentation**

- Microsoft Learn: *What is Entra entitlement management?*
- Microsoft Learn: *Configure Access Packages*
- Graph API Reference: `entitlementManagement` resource type

**Tools**

- Graph Explorer: `https://developer.microsoft.com/graph/graph-explorer`
- Entra Admin Center: `https://entra.microsoft.com`

**Community**

- Microsoft Tech Community: Identity Governance blog
- GitHub: Microsoft Entra ID Governance samples (PowerShell/Graph)

**Support**

- FastTrack for Microsoft 365 (eligible customers)
- Premier Support for critical entitlement management issues

* * *

**Speaker Notes for Key Slides:**

*Slide 7 (Policies)*: Emphasize that one Access Package can have multiple policies. For example, a "Marketing Tools" package could have:

- Policy A: Employees (approval: manager, 90 days)
- Policy B: Contractors (approval: manager + procurement, 30 days)
- Policy C: VIP executives (no approval, permanent)

*Slide 14 (B2B)*: Clarify that when an external user's access package expires, their guest account remains in the tenant. They just lose access to the resources. The account must be cleaned up separately (though this often leads to Access Reviews, which we're excluding).

*Slide 18 (Security)*: Stress that Access Packages are only as secure as the weakest policy. A package containing sensitive data with "All users can request" and "Auto-approve" is a data breach waiting to happen.

*Slide 22 (Troubleshooting)*: Mention that the most common issue is resource deletion. If a group is deleted from Azure AD but remains in the catalog, the package breaks and requests fail at the provisioning stage.