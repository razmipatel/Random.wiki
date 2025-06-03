// Replace 'ContainerRegistryRepositoryEvents' with the actual log table name if needed
ContainerRegistryRepositoryEvents
| where TimeGenerated >= ago(30d) // Adjust the time range as needed
| where AuthenticationType == "aad" // Filter for Azure AD authentication
| where ClientPrincipalType == "ServicePrincipal" // Focus on service principal-based access
| project 
    TimeGenerated,
    RegistryName,
    RepositoryName,
    OperationName,
    ResourceId,
    ClientPrincipalId, // SP Object ID
    ClientPrincipalName, // SP App Display Name (if available)
    SourceSystem,
    _ResourceId
| order by TimeGenerated desc
