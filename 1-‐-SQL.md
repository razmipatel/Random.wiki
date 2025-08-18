Title

Correct Microsoft Entra Admin Object ID Assignment for SQL Servers

Description

During review of the SQL server configurations, it was identified that the Microsoft Entra Admin assignment has a mismatch between the group name and the Object ID.

Current State:

The group name shown in the SQL Server Entra Admin blade is correct (AZZ-RBAC-EDB-PRD-NEU-SQL-Admin).

However, the Object ID currently points to the DBOwner group (AZZ-RBAC-EDB-PRD-NEU-SQL-DBOwner) instead of the intended Admin group.

Issue:
This mismatch results in the SQL Admin configuration being effectively assigned to the wrong security group, granting unintended privileges.

Required Change:
Update the SQL Server Entra Admin configuration to ensure the Object ID aligns with the correct SQL Admin group (AZZ-RBAC-EDB-PRD-NEU-SQL-Admin, Object ID: b60119e7-c193-45c9-adc4-eb3eb53d38f2).

Impact if not remediated:

Misaligned role mapping (admin privileges granted via incorrect group).

Potential breach of least-privilege and RBAC compliance standards.

Risk of audit findings due to incorrect configuration.

Expected Outcome:
The SQL Servers will have the correct Microsoft Entra Admin group mapped with the correct Object ID, ensuring proper alignment of group name and security assignment.