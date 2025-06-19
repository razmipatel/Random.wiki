Hi All,

As agreed by the project team, I will raise a CRQ to provision three (3) Managed Identities for the Dev environments. These will be temporary and used exclusively for testing purposes.

Per the current plan, we will proceed with both SQL Authentication and Managed Identity for Liquibase in parallel during testing. This dual approach allows us to evaluate which method best meets our needs. Once a final decision is made, the unused method will be decommissioned accordingly. The SQL HLD has been updated to reflect this strategy.

Assuming the Managed Identity (MI) integration works as intended, deployment pipelines will be updated to automate MI creation for Liquibase across environments.

There is no need to create any Entra ID groups or local SQL logins at this stage—these will be managed by the SQL Admin team.

Note: A call has been scheduled during our daily stand-up at 09:10 AM to discuss this further, if required. If no additional input is needed, the call will be cancelled.

Please let me know if you have any questions or require clarification.

Kind regards,
Razmi