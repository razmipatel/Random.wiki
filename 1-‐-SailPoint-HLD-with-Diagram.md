# High-Level Design: SailPoint & Entra ID Integration

## 1. Introduction
This document outlines the High-Level Design (HLD) for integrating SailPoint with Microsoft Entra ID. The integration aims to provide comprehensive visibility and governance over Entra ID identities, including standard users, groups, roles, and Privileged Identity Management (PIM) assignments.

## 2. Architecture Overview

The solution leverages the native SailPoint Entra ID Connector for standard object aggregation and provisioning, and a custom PowerShell-based approach for PIM data which is currently not supported by the native connector.

```mermaid
graph TD
    subgraph SailPoint
        SP_Core[Identity Security Cloud / IIQ]
        SP_Conn[Entra ID Connector]
        SP_File[Delimited File Connector]
    end

    subgraph "Microsoft Entra ID"
        Entra_Users[Users]
        Entra_Groups[Groups]
        Entra_Roles[Directory Roles]
        Entra_PIM[PIM Assignments]
    end

    subgraph "Infrastructure / IQService"
        IQS[IQService Host]
        Script_Runner[PowerShell Script Runner]
        CSV_Store[PIM Data CSV]
    end

    SP_Conn -->|Aggregate & Provision| Entra_Users
    SP_Conn -->|Aggregate & Provision| Entra_Groups
    SP_Conn -->|Aggregate| Entra_Roles
    SP_Conn -.->|Password Mgmt| IQS

    Script_Runner -->|Graph API| Entra_PIM
    Script_Runner -->|Export| CSV_Store
    SP_File -->|Aggregate| CSV_Store
```

## 3. Entra ID Native Connector
The native SailPoint Entra ID Connector will be the primary integration point for managing the lifecycle and governance of standard Entra ID objects.

### 3.1. Connection Configuration
- **Authentication Method**: OAuth 2.0 (Client Credentials Grant).
- **Required Credentials**:
    - `Tenant ID`
    - `Client ID`
    - `Client Secret`
- **IQService**: Required for password management operations and potentially for provisioning tasks that require Windows-native APIs.
    - **Host**: Dedicated Windows Server.
    - **Communication**: TLS encrypted port (default 5050).

### 3.2. Account Aggregation & Correlation
- **Source**: Entra ID Users
- **Filter**: Aggregate all users (or filter by `userType eq 'Member'`).
- **Correlation Logic**:
    - SailPoint Identity Attribute: `email`
    - Entra ID Account Attribute: `mail` (primary) or `userPrincipalName` (fallback).
- **Schema Attributes**: `userPrincipalName`, `id`, `displayName`, `givenName`, `surname`, `mail`, `accountEnabled`, `usageLocation`, `assignedLicenses`, `manager`.

### 3.3. Group & Role Aggregation
- **Entra ID Groups**:
    - **Types**: Security Groups, Microsoft 365 Groups, Distribution Lists.
    - **Membership**: Direct members aggregated as entitlements.
- **Directory Roles**:
    - **Source**: Built-in Entra ID Roles (e.g., Global Administrator, User Administrator).
    - **Membership**: Active assignments only.

### 3.4. Provisioning & Lifecycle Management
- **Create Identity (Joiner)**:
    - **UPN Generation**: Format `firstname.lastname@domain.com` (with uniqueness check).
    - **Initial Password**: Generated via policy and set on creation.
    - **Attributes**: Set `UsageLocation`, `Department`, `JobTitle`.
- **Update Identity (Mover)**:
    - Attribute synchronization (e.g., Name changes, Department changes) triggered by HR updates.
- **Disable Identity (Leaver)**:
    - **Action**: Set `accountEnabled` to `false`.
    - **Session**: Revoke all refresh tokens (Force Logout).
- **Access Requests**:
    - Enable self-service and manager-approval workflows for adding users to Security Groups and Directory Roles (Active assignments).

### 3.5. Required Permissions (Native Connector)
The App Registration for the native connector requires the following **Microsoft Graph API Application Permissions**:

| Permission | Purpose |
| :--- | :--- |
| `User.ReadWrite.All` | Create, update, and disable user accounts. |
| `Group.ReadWrite.All` | Manage group memberships and properties. |
| `RoleManagement.ReadWrite.Directory` | Manage directory role assignments. |
| `Directory.Read.All` | Read directory data for aggregation. |
| `Password.Reset` | (Delegated/App) Required if password management is in scope. |

## 4. Custom PIM Integration
Since the native connector does not support Entra ID Privileged Identity Management (PIM) "Eligible" assignments, a custom solution is required.

### 4.1. Solution Strategy
A PowerShell script will utilize the Microsoft Graph PowerShell SDK to fetch PIM assignment data and export it to a flat file (CSV). SailPoint will then aggregate this CSV using a Delimited File Connector.

### 4.2. Data Extraction Script
- **Target Data**: PIM-enabled group memberships (Eligible and Active).
- **Cmdlets**: 
    - `Get-MgIdentityGovernancePrivilegedAccessGroupAssignmentSchedule`
    - `Get-MgIdentityGovernancePrivilegedAccessGroupEligibilitySchedule`
- **Output Format**: CSV
    - Columns: `IdentityID` (UPN), `GroupName`, `GroupID`, `AssignmentType` (Eligible/Active), `RoleDefinition`, `StartTime`, `EndTime`.

### 4.3. Ingestion Process
1.  **Scheduled Task**: Runs every 4 hours on the IQService host or utility server.
2.  **Export**: Script authenticates via a *separate* App Registration and saves the CSV to a secured folder.
3.  **Aggregation**: SailPoint Delimited File Connector reads the CSV.
    - **Entitlement Modeling**: "Group Name - AssignmentType" (e.g., "Domain Admins - Eligible").

### 4.4. Required Permissions (PIM Script)
The App Registration for the custom PIM script requires the following **Microsoft Graph API Application Permissions**:

| Permission | Purpose |
| :--- | :--- |
| `PrivilegedAccess.Read.AzureADGroup` | Read PIM for Groups settings and assignments. |
| `Group.Read.All` | Resolve Group IDs to Names. |
| `User.Read.All` | Resolve User IDs to UPNs for correlation. |

## 5. Infrastructure Requirements
- **IQService Host**:
    - OS: Windows Server 2019/2022.
    - Software: .NET Framework 4.7.2+, SailPoint IQService.
    - Network: Outbound access to `graph.microsoft.com` (TCP 443).
- **Service Account**:
    - Least privilege account to run the scheduled task for the PIM script.
