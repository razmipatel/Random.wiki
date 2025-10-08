Hi Andy,

I spoke with Frank, and we agreed that the WebAuth workspace should be hosted in the Identity subscription. This aligns with our ELZ design, where all identity and governance-related components—including Unity Catalog—are centralized.

Given that a single Entra ID tenant can only support one Databricks account, this setup also future-proofs deployments across multiple subscriptions, ensuring consistent governance and simplified management.

Additionally, hosting Unity Catalog in the Identity subscription positions us well for potential integration with Microsoft Purview for metadata scanning and lineage.

For any cost management or reporting, we can manage this through tagging across subscriptions.

Best regards,
Razmi