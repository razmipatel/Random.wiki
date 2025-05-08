2. Change Description
Purpose of the Change:
To ensure consistency and traceability across Azure resources by applying the correct remedygroup tag.

Detailed Description:
The following Azure resources were missing the remedygroup tag (AS_DEV@AIB.IE) and were updated:

Resource Groups:

rg-aks-ith-lz-dev-neu-001

AKS Cluster:

aks-ith-lz-dev-neu-001

AKS VMSS Instances:

aks-userpool-31677653-vmss

aks-systempool-33616986-vmss

The change involved verifying and applying the remedygroup tag across these resources.

3. Justification & Business Impact
Business Justification:
Tagging is a governance requirement for resource management, cost tracking, and operational ownership.

Security/Compliance Impact:
Ensures compliance with internal cloud tagging policies for environment and owner traceability.

Risk of Not Implementing:
Untracked or misattributed resources could lead to billing inaccuracies or support issues.

4. Risk Assessment
Change Risk Level: Low

Potential Impacts:

No service downtime expected

No disruption to running workloads

Security Considerations:
No impact on identity/access or roles.

5. Rollback Plan
Rollback Strategy:
Remove the remedygroup tag from affected resources if needed.

Rollback Time Estimate:
~10 minutes

Tested?:
Yes – validation was completed post-tagging (confirmed visually and via portal refresh)

6. Pre-Change Validation
Validation Activities:

Identified affected resources

Checked tag absence

Informed stakeholders

Stakeholder Approvals:
Approval obtained via direct message confirmation (Kameswara, Sanket, Razmi)

7. Implementation Plan
Change Window:
08 May 2025, retroactive tagging confirmed

Steps:

Validate resources without tag

Apply remedygroup: AS_DEV@AIB.IE tag

Confirm in Azure Portal

Resources Involved:
Sanket Dhumal, Razmi Patel