Hi [SME’s Name],

I’m exploring options for storing Tier 0 / Tier 1 privileged group classifications within Entra ID groups, so this metadata can be leveraged for entitlement mapping and governance.

Since Custom Security Attributes are not currently supported for Entra ID groups, I wanted to check whether we could instead use schema extensions in Entra ID to store this information.

The key question is:
👉 Can SailPoint ingest and synchronize schema extension data from Entra ID groups into its identity warehouse for reporting and governance purposes?

If this approach is supported, it could provide a more sustainable way to handle Tier classification rather than relying on existing fields like the group description.

I’ve included Microsoft documentation for reference:

Custom security attributes in Microsoft Entra ID

Add custom data to groups using schema extensions

Would you be able to confirm if SailPoint can consume this schema extension metadata, or if there are recommended alternatives we should consider?

Thanks in advance for your guidance.

Best regards,
Razmi