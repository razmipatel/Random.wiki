Hi Andrew,

Thanks for sharing the detailed PowerPoint—it's very clear and captures everything we’ve discussed and currently require. Great work pulling it all together.

A few quick clarifications from our side:

We don’t use domains in Azure in the same way as AD. Instead, we operate across two tenants: AIB (Production) and AIB TEST (Lab/Test).

Where "Domain" is currently listed, we could replace this with Value Streams, identified by a three-letter code (e.g., PES, CRD, PAY, etc.).

We won’t support temporary accounts. Access will either be revoked via a formal request or during the scheduled attestation campaign.

For Account Type, we propose two options only: Standard and AZZ (Privileged).

The group selection dropdown should dynamically populate based on the Value Stream selected, showing only groups that match the pattern:
AZZ-RBAC-<ValueStream>-xxxxxxxx

The "Other AD Group" field could still be available for exceptions, though it may complicate the approval process—ideally, we'd want to guide users toward using the predefined list.

Happy to walk through this on the follow-up call you mentioned.

Best regards,
Razmi