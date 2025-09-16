Change Title:
Update PIM Role Assignments for SQL Admin Groups in PRE-NEU Environment

Change Description:
This change involves updating Privileged Identity Management (PIM) role assignments for three SQL Admin role-based access control (RBAC) groups in the PRE-NEU environment:

1. Group: AZZ-RBAC-EDB-PRE-NEU-SQLMI-SQLADMIN-MGA

Action: Remove assignments for the following users:

Elliot Craddock (301191@blah.biz
)

Andy Oram (601214@blah.biz
)

Hari Chapple (601218@blah.biz
)

2. Group: AZZ-RBAC-CRD-PRE-NEU-SQL-Admin

Action:

Remove assignments for the following users:

Elliot Craddock (301191@blah.biz
)

Andy Oram (601214@blah.biz
)

Hari Chapple (601218@blah.biz
)

Update expiry date to 25/10/2025 for the following users:

Lizi Eason (601220@blah.biz
)

Eoin Nitaray (601219@blah.biz
)

Mark Kandayam (309118@blah.biz
)

3. Group: AZZ-RBAC-PAY-PRE-NEU-SQL-Admin

Action: Remove assignments for the following users:

Elliot Craddock (301191@blah.biz
)

Andy Oram (601214@blah.biz
)

Hari Chapple (601218@blah.biz
)

Purpose of Change:

To ensure least privilege access by removing unnecessary assignments.

To align expiry dates of active users with organizational security policies.

To maintain compliance with internal audit requirements for privileged access.

Expected Outcome:

Elliot Craddock, Andy Oram, and Hari Chapple will no longer have privileged assignments in the above groups.

Lizi Eason, Eoin Nitaray, and Mark Kandayam will retain access with updated expiry dates where applicable.

RBAC groups will be aligned with current operational and security requirements.

Would you like me to also add a rollback plan section (detailing how to restore assignments if needed), so this is fully change-management ready?