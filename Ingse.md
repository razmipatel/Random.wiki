Hi all,

Following our recent call, please find below a consolidated and finalised summary of key actions, decisions and dependencies discussed. This version expands on the original summary to capture additional items related to governance, delivery, security, and strategic alignment.

✅ Key Takeaways and Agreements
1. Project Overlap
~70% overlap between Mobile 4 and Entitlements Mapping use cases.

Agreement to avoid duplication by collaborating on shared requirements:

iRequest → SailPoint API consumption

Exposure of group data from SailPoint to iRequest

Workflow approvals & entitlement visibility

2. Lifecycle Management
Automate:

Access reviews

Renewals and revocation workflows

3. Technical Dependencies
Additional APIs required for SailPoint to integrate with:

Azure Cloud / Entra ID

Cloud-only groups

SailPoint Professional Services effort will be needed.

Custom API work (e.g., B2B creation, cloud-only provisioning) will sit outside PUR forms.

KTSL will focus on delivering iRequest-PUR integration; coordination required.

🔐 Security & Access Control Policies
B2B users restricted to non-production (Tier 1/2 only).

No production access granted to B2B or guest users under any circumstances.

Production access requires full AIB onboarding (AADZ account and proper controls).

Clear escalation path and approval process for exceptions – none to be assumed.

⚙ Operational Assignments
Razmi will lead the Mobile 4 B2B delivery (targeting Q4).

EIS team continues on Entitlements Mapping (targeting Q3).

Dedicated AIB resource to be assigned for managing B2B user creation.

Attestation for eligible roles still manual due to MS Graph API limitations; SailPoint case open with Microsoft.

🛠 Governance & Strategy
IAM Governance Group to be reinstated on Simon’s return (2nd July) – fortnightly meetings to:

Review and approve design decisions

Oversee strategic alignment between Identity, Security, and Mobile 4 programmes

All designs to be raised and documented in Confluence.

Decision logs for IAM and Mobile 4 to be maintained and linked to delivery milestones.

Agreement to draft a forward-looking IAM strategy for SailPoint (2025–2026 focus), including tooling and scalability needs.

🧩 Immediate Next Steps
RP / KP / LU / BF to meet to close out existing design gaps (as agreed).

Razmi to be added to weekly project status calls for better cross-project alignment.

Working group to be formed to support joint review of:

B2B workflows

Entitlement approvals

PSM / Jump server usability

Future investment needs for 2026 to be captured in next planning cycle (e.g., SailPoint upgrades).