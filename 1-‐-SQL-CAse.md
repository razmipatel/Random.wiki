Issue Title:
Unable to Authenticate to Azure SQL Servers via SSMS – PreProd Environment

Description:
We are experiencing issues connecting to certain Azure SQL Servers using SQL Server Management Studio (SSMS) from tech VDI clients (Eoin’s and Natarajan’s). The following details apply:

Working Server:

sqlservercrdpreneu001.database.windows.net

Admin: AZZ-RBAC-CRD-PRE-NEU-SQL-Admin

PE IP: 172.19.23.6

Not Working Servers:

sqlserveredbpreneu001.database.windows.net

Admin: AZZ-RBAC-EDB-PRE-NEU-SQL-Admin

PE IP: 172.19.11.6

sqlserverpaypreneu001.database.windows.net

Admin: AZZ-RBAC-PAY-PRE-NEU-SQL-Admin

PE IP: 172.19.17.6

Symptoms:

Authentication screen appears, but login fails upon entering AD password.

Firewall logs confirm that port 1433 traffic is permitted from VDI IPs 10.254.110.235 and 10.254.110.236 to the private endpoint IPs of all three SQL Servers.

One of the servers (CRD) works fine, suggesting network paths and ports are not blocked.

Authentication appears to be the likely failing point.

Troubleshooting Already Performed:

Verified private endpoint IPs and DNS resolution.

Confirmed firewall permits 1433 to target SQL servers.

Confirmed RBAC group setup and user membership in AZZ-RBAC-* roles.

Attempted SSMS connection from Tech VDIs to both working and non-working servers.

All servers are configured identically in terms of authentication and firewall.

Request:
We need assistance identifying why authentication fails specifically for the EDB and PAY PreProd SQL Servers despite having identical configurations to the working CRD PreProd instance.

Please advise next steps or investigate backend authentication/logging to identify discrepancies.