# Activity and Audit Logging

## Overview

Activity and audit logging for Entra ID Access Packages provides visibility into all lifecycle events associated with entitlement management. These logs enable monitoring of administrative activity, user access requests, approval workflows, entitlement assignments, and access removals.

Entra ID records these events within the **Audit Logs service under the EntitlementManagement category**, allowing organizations to track all Access Package operations for governance, compliance, and security monitoring purposes.

Audit logging supports key operational and security objectives including:

- Tracking creation and modification of Access Packages
- Monitoring user access requests and approvals
- Recording entitlement assignments and removals
- Providing traceability for administrative actions
- Supporting incident investigation and compliance reporting

* * *

# Logged Access Package Activities

The following Access Package events are captured within Entra ID audit logs:

| Activity Type | Description |
| --- | --- |
| Create access package | Creation of a new Access Package |
| Update access package | Modifications to Access Package configuration |
| Create assignment policy | Creation of approval policies |
| Fulfill access package assignment request | User request approved and entitlement granted |
| Fulfill access package resource assignment | Assignment of resources such as RBAC groups |
| Remove access package assignment | Access revoked from a user |
| Invite external user | B2B guest user invitation through Access Packages |
| Ready to fulfill request | Request processed and queued for provisioning |

Each event records detailed metadata including:

- Initiating user or application
- Timestamp
- Operation type
- Correlation ID
- Target resource
- Result status
- Additional entitlement metadata

This provides a complete audit trail for Access Package lifecycle activities.

* * *

# Centralized Logging Architecture

To enable centralized monitoring and long-term retention, Entra ID audit logs are integrated into the enterprise logging platform.

The logging architecture is implemented as follows:

| Component | Purpose |
| --- | --- |
| **Entra ID Audit Logs** | Native logging of Identity Governance activity |
| **Azure Log Analytics Workspace** | Centralized storage and querying of logs |
| **Event Hub** | Streaming of logs to external monitoring platforms |
| **QRadar SIEM** | Long-term log retention and security analytics |

Access Package audit logs are first exported to the **Azure Log Analytics workspace**, where they are retained for **30 days** to support operational troubleshooting and investigation.

Logs are then streamed through **Azure Event Hubs** to the enterprise **QRadar SIEM platform**, which provides:

- long-term retention
- security monitoring
- correlation with other enterprise events
- automated security alerting

This architecture ensures that Access Package activity is both **operationally observable and integrated into enterprise security monitoring processes**.

* * *

# Log Analytics Monitoring

Administrators can query Access Package activity directly from the Log Analytics workspace using Kusto queries.

Example query used to retrieve Access Package audit events:

    AuditLogs| where TimeGenerated > ago(30d)| where Category == "EntitlementManagement"

This query returns all Identity Governance activity including Access Package operations, entitlement assignments, and policy changes.

Log Analytics provides capabilities for:

- operational troubleshooting
- activity tracking
- audit reporting
- correlation with other Azure service logs

* * *

# SIEM Integration and Security Monitoring

Logs forwarded to **QRadar** enable the security team to perform:

- real-time monitoring of identity governance activity
- anomaly detection for privileged access assignments
- correlation with authentication and access events
- security alerting for suspicious activity

This ensures that identity governance operations are incorporated into the organization's broader **Security Operations Center (SOC) monitoring capabilities**.

* * *

# Audit Log Evidence

The following screenshots demonstrate Access Package activity captured within Entra ID audit logs and Log Analytics queries.

Examples include:

- Creation of Access Packages
- Access Package assignment requests
- Entitlement assignments
- B2B user invitations
- Administrative actions performed through Identity Governance

*(Insert the screenshots here)*

These logs confirm that all Access Package lifecycle activities are recorded and available for operational monitoring and security investigation.

* * *

# Key Design Considerations

| Control | Description |
| --- | --- |
| Centralized logging | All Identity Governance logs stored in Log Analytics |
| Operational retention | 30-day retention in Log Analytics workspace |
| Long-term retention | Logs streamed to QRadar SIEM |
| Security monitoring | SIEM correlation and alerting |
| Audit traceability | Full lifecycle logging of Access Package activities |