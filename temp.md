Change Title: Deletion of SQL Server Deployment Groups – PES Value Stream
CR Number / Reference ID: CR-PES-20250411-01
Requestor Name / Team: PES Value Stream Team
Change Owner: InfraOps Team
Environment: Production

1. Change Description
Purpose of the Change:
Remove unused or incorrectly scoped groups created during the SQL Server deployment process to clean up directory objects and reduce unnecessary access artifacts.

Detailed Description:

Delete specific security or AD groups that were automatically or manually created during a SQL Server instance setup tied to the PES Value Stream.

Groups have been identified as redundant or not aligned with current access control policies.

Technologies and Services Involved:

Active Directory (Group Management)

SQL Server (Deployment-related groups)