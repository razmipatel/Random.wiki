ContainerRegistryRepositoryEvents
| where TimeGenerated >= ago(30d)
| extend clientPrincipalId = tostring(parse_json(Identity).principalId) // if Identity field exists
| extend clientPrincipalName = tostring(parse_json(Identity).principalName) // if principalName exists
| where clientPrincipalId == "b8d58fe9-d1c7-479b-aac5-581b3689bb02"
| project 
    TimeGenerated,
    Action,
    Repository,
    clientPrincipalId,
    clientPrincipalName,
    RemoteIpAddress,
    RequestUri,
    _ResourceId
| order by TimeGenerated desc
