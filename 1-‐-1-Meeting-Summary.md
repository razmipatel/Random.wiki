## TL;DR – What’s going on

1. **Your connections succeed** (Exchange Online + AzureADPreview), but:
2. **Every `Get-AzureAD*` call is failing** with `Authentication_Unauthorized` because **Azure AD Graph is now blocked/retired** for the AzureAD module. [Microsoft Learn+1](https://learn.microsoft.com/en-us/answers/questions/2259866/error-occurred-while-executing-getusers)
3. That means:

    - `Get-AzureADDirectoryRole`, `Get-AzureADUser`, `Get-AzureADTenantDetail` all fail.
    - `$tenantid` stays `$null`, so your PIM calls using `Get-AzureADMSPrivilegedRoleAssignment` and `Get-AzureADMSPrivilegedRoleDefinition` then fail with *“Cannot bind argument to parameter 'ResourceId' because it is null.”*
4. The warnings at the top are **deprecation notices** (Exchange Online RPS → REST, and AzureAD → Microsoft Graph SDK).
5. **Root cause:** the script relies on the legacy **AzureAD/AzureADPreview** module (Azure AD Graph), which is effectively dead; you now need to move this logic to the **Microsoft Graph PowerShell SDK** (`Get-MgUser`, PIM via Graph, etc.). [Microsoft Learn+1](https://learn.microsoft.com/en-us/powershell/microsoftgraph/azuread-msoline-cmdlet-map?view=graph-powershell-1.0&amp;utm_source=chatgpt.com)

* * *

## Walking through your output

### 1. The SCC / REST banner

    We have made updates to move the SCC admin experience to REST-based APIs......deprecating the legacy Remote PowerShell (RPS) protocol...

This comes from the **ExchangeOnlineManagement** module when you connect to Security & Compliance / EXO:

- It’s telling you that **RPS is deprecated** and the EXO V3+ module uses **REST-based cmdlets** instead.
- It’s informational; not the cause of your errors.

### 2. Graph PowerShell SDK warning

    WARNING: Install the latest PowerShell module, the Microsoft Graph PowerShell SDK, for new features and improvements!https://aka.ms/graphPSmigration

This is the **AzureADPreview / AzureAD** module warning you that:

- The module is **deprecated**, and you should move to the **Microsoft Graph PowerShell SDK**.
- This is directly related to the failures you see below.

### 3. Connect-AzureAD succeeds

    Account Environment TenantId TenantDomain AccountType------- ----------- -------- ------------ -----------razmi@conectado.biz AzureCloud 286c49f5-45cc-4566-a18b-c9039a901636 User

`Connect-AzureAD` *does* connect. Authentication itself is fine.

The issues start when the module tries to call the **back-end API** (Azure AD Graph).

### 4. All `Get-AzureAD*` calls are blocked

Example:

    Get-AzureADDirectoryRole : Error occurred while executing GetDirectoryRoles Code: Authentication_UnauthorizedMessage: Access blocked to AAD Graph API for this application. https://aka.ms/AzureADGraphMigration.HttpStatusCode: Forbidden

Same pattern for:

- `Get-AzureADDirectoryRole`
- `Get-AzureADUser` (multiple times)
- `Get-AzureADTenantDetail`

What this means:

- The **AzureADPreview module uses Azure AD Graph under the hood.**
- Microsoft has put Azure AD Graph into full retirement phases:

    - From **Feb 1, 2025**, apps must explicitly opt in to extended Azure AD Graph access (via `blockAzureADGraphAccess = false`); otherwise they get **403 Forbidden**. [Microsoft Learn+1](https://learn.microsoft.com/en-us/graph/applications-authenticationbehaviors?utm_source=chatgpt.com)
    - After the extended period (2025 retirement dates – June/Aug depending on the doc version), **all Azure AD Graph calls are blocked** regardless of configuration. [Microsoft Learn+1](https://learn.microsoft.com/en-us/graph/migrate-azure-ad-graph-overview?utm_source=chatgpt.com)
- Your AzureAD PowerShell app is now **blocked from calling Azure AD Graph**, so every `Get-AzureAD*` call returns `Authentication_Unauthorized` with that `AzureADGraphMigration` URL. [Microsoft Learn](https://learn.microsoft.com/en-us/answers/questions/2259866/error-occurred-while-executing-getusers)

In short: the script is fine, but the **platform it depends on no longer works**.

### 5. How this ties to your script lines

From your script:

    26: "Establishing AzureAD connection (interactive)" | Out-File ...27: Connect-AzureAD...33: $RoleArray = Get-AzureADDirectoryRole...44: $Memberdetail = Get-AzureADUser -SearchString $Member.Name | Select-Object -First 1...61: $tenantid = (Get-AzureADTenantDetail).ObjectId62: $roles = Get-AzureADMSPrivilegedRoleAssignment -ProviderId "aadRoles" -ResourceId $tenantid63: $roledefinition = Get-AzureADMSPrivilegedRoleDefinition -ProviderId "aadRoles" -ResourceId $tenantid

What happens:

1. `Connect-AzureAD` succeeds.
2. **Line 33** – `Get-AzureADDirectoryRole`

    - Fails with `Authentication_Unauthorized`.
3. **Line 44** – `Get-AzureADUser` in a loop

    - Fails each time you call it (hence repeated errors).
4. **Line 61** – `Get-AzureADTenantDetail`

    - Fails → `(Get-AzureADTenantDetail)` returns `$null` → `$tenantid` becomes `$null`.
5. **Lines 62–63** – PIM calls:

        Get-AzureADMSPrivilegedRoleAssignment : Cannot bind argument to parameter 'ResourceId' because it is null.Get-AzureADMSPrivilegedRoleDefinition : Cannot bind argument to parameter 'ResourceId' because it is null.

    These errors are **secondary**: they happen only because `$tenantid` is null due to the failed `Get-AzureADTenantDetail`.

So the PIM cmdlets themselves might still be viable, but they never get a valid `ResourceId` because the earlier Azure AD Graph call is blocked.

* * *

## Why this started happening “suddenly”

Microsoft’s Azure AD Graph retirement milestones explain it:

- Azure AD Graph is **deprecated** and on a hard retirement path.
- Key dates (as per Microsoft docs):

    - **Aug 31, 2024** – New apps can’t use Azure AD Graph unless explicitly configured for extended access. [Microsoft Learn+1](https://learn.microsoft.com/en-us/graph/migrate-azure-ad-graph-overview?utm_source=chatgpt.com)
    - **Feb 1, 2025** – *All* apps (new and existing) must be explicitly configured for extended access, or Azure AD Graph calls start returning **403 Forbidden**. [TECHCOMMUNITY.MICROSOFT.COM+1](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/action-required-azure-ad-graph-api-retirement/4090533?utm_source=chatgpt.com)
    - After the extended window (mid–/late–2025 depending on source), Azure AD Graph is **fully retired** and no requests work at all. [Microsoft Learn+1](https://learn.microsoft.com/en-us/graph/migrate-azure-ad-graph-overview?utm_source=chatgpt.com)

Your AzureADPreview-based script is hitting exactly that: the API it calls is retired, so you get `Access blocked to AAD Graph API for this application`.

* * *

## What this means for your script

Functionally:

- The **Exchange Online** bits (EXO / SCC, REST vs RPS) are fine – just deprecation notices.
- **All identity-related logic that uses `AzureADPreview` is broken**:

    - Role discovery: `Get-AzureADDirectoryRole`
    - User lookups: `Get-AzureADUser`
    - Tenant info: `Get-AzureADTenantDetail`
    - PIM role assignment reporting based on AzureADPreview

You won’t be able to “fix” this by changing permissions or tokens – the **API itself is being blocked/retired**.

* * *

## High-level path forward (not re-writing everything, just direction)

To get this working again, you’ll need to port the AzureAD bits to **Microsoft Graph PowerShell**:

1. **Install & import Graph modules**

        Install-Module Microsoft.Graph -Scope CurrentUserImport-Module Microsoft.Graph
2. **Connect using Graph**

        Connect-MgGraph -Scopes "Directory.Read.All","RoleManagement.Read.Directory"
3. **Replace key cmdlets**

    Rough mapping (exact details depend on what you need from each call): [Microsoft Learn+1](https://learn.microsoft.com/en-us/powershell/microsoftgraph/azuread-msoline-cmdlet-map?view=graph-powershell-1.0&amp;utm_source=chatgpt.com)

    | AzureAD cmdlet | Graph SDK direction |
    | --- | --- |
    | `Get-AzureADUser -SearchString` | `Get-MgUser -Search` (with `-ConsistencyLevel eventual`) |
    | `Get-AzureADDirectoryRole` | `Get-MgDirectoryRole` |
    | `Get-AzureADTenantDetail` | `Get-MgOrganization` (tenant info) |
    | `Get-AzureADMSPrivilegedRoleAssignment` | `Get-MgBetaRoleManagementDirectoryRoleAssignmentSchedule` / `Get-MgBetaRoleManagementDirectoryRoleEligibilitySchedule` for PIM [Microsoft Learn+1](https://learn.microsoft.com/en-us/answers/questions/1333753/get-eligible-and-active-members-of-an-azure-ad-gro?utm_source=chatgpt.com) |

    Example for your `$Memberdetail`:

        $Memberdetail = Get-MgUser -Search '"displayName:\""'+$Member.Name+'\""' -ConsistencyLevel eventual -Top 1

    And for PIM (conceptually equivalent to your eligible role logic):

        # Beta profile is needed for some PIM APIsSelect-MgProfile -Name beta $tenantId = (Get-MgOrganization).Id # Eligible PIM assignments for directory roles$eligible = Get-MgBetaRoleManagementDirectoryRoleEligibilitySchedule -All

    Then you can build the same `$user` array using the Graph-returned objects.

* * *

## In plain language

- The script itself isn’t “wrong”; it’s using **modules and APIs that Microsoft has now turned off**.
- The errors you’re seeing are **expected** once Azure AD Graph is blocked/retired.
- Everything failing with `Access blocked to AAD Graph API for this application` must be **re-implemented using Microsoft Graph PowerShell**.

If you’d like, next step we can take is:

- Pick **one** section (for example: the “Eligible Roles / PIM” part), and I’ll show you a full Graph-based rewrite of just that section so you can see a clear before/after.