AzureDiagnostics

| where ResourceType == "STORAGE"

| where OperationName in ("GetBlob", "PutBlob", "DeleteBlob")

| summarize TransactionCount = count() by Resource, bin(TimeGenerated, 1h)

| sort by TransactionCount des