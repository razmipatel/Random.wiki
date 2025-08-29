Following on from the TDA clarification and Shona’s summary: the approach to use SQL user accounts with Key Vault was based on a specific use case only, and should not be treated as the default pattern. For Liquibase integration with SQL, the agreed and preferred method is to use Managed Identities.

This aligns with the ongoing work completed under CLFD-1956 (Codifying Managed Identities), where the Build team has provisioned Managed Identities for Liquibase across CRD, EDB, and PAY value streams. Equivalent Managed Identities will also be created for PRE and PRD environments.

Accordingly, SQL user accounts with Key Vault integration should not be progressed further for Liquibase.