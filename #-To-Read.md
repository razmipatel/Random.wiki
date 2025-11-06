Sev a cASE = 
2511060050002423

Databricks Account ID = 73aa72d4-a0d9-405a-b839-d3226f15e630
Region = North Europe
Metastore Name = dbm-databricks-dna-prd-new-001
Time of deleteion 11:00am today


https://learn.microsoft.com/en-us/azure/governance/service-groups/create-service-group-portal

https://learn.microsoft.com/en-us/entra/identity/conditional-access/agent-optimization

https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-all-users-copilot-ai-security

<head></head>
# Databricks Access from Tech VDI — DEV (Data Engineers)

## TL;DR — Summary (important points first)

- **Add `*.azuredatabricks.net` to your VDI proxy bypass list** before attempting to open the Databricks workspace.
- **Activate one of the DEV workspace groups** via **Entra PIM (Privileged Identity Management)** — membership is *eligible*, and you must *Activate* for Just-In-Time access.
- When activating you will likely see a **yellow Conditional Access banner** — click it to complete **MFA via PingID**.
- After activation, open the DEV workspace using the workspace endpoint URL (e.g. `https://adb-<GUID>.<region>.azuredatabricks.net`). Refresh any already-open tabs after activation so tokens refresh.
- To access Storage, use **Azure Storage Explorer** (download from Microsoft). Ensure proxy bypass is applied for storage endpoints (if necessary).

* * *

## Audience

Data Engineers using Tech Virtual Desktop Infrastructure (VDIs) who need to access the **DEV Databricks workspace** and associated storage.

## Prerequisites

- Tech VDI with proxy configuration (managed by Tech/VDI team).
- Entra (Azure AD) account with eligible group membership for the DEV Databricks workspace (you should see eligible groups in PIM).
- PingID configured as your MFA method.

* * *

## 1) Update VDI proxy bypass (most common blocker)

On your Tech VDI you must add the Databricks host pattern to the proxy exceptions so the browser can reach Databricks directly.

**Windows (example)** — open *Settings → Network & Internet → Proxy* and add the following to the exception list:

    *.azuredatabricks.net

(If the proxy exception field requires semicolon separated values, add `*.azuredatabricks.net` as one of the entries.)

*Why:* Databricks uses service endpoints under `*.azuredatabricks.net`. If traffic is forced through a corporate proxy that blocks or modifies auth redirects, authentication and workspace load will fail.

* * *

## 2) Activate your DEV workspace group in Entra PIM (Just‑In‑Time access)

1. In the Azure portal search box type: **Privileged Identity Management** and open it.
2. Go to **My roles** → **Groups** (or `Tasks > My roles > Groups`).
3. Locate the eligible assignment that maps to the DEV Databricks workspace. The naming convention usually looks like:

    AZZ-RBAC-{Scope}-{RoleName}# e.g. AZZ-RBAC-DNA-PRD-NEU-Databricks-WorkspaceAdminDEV

1. On the right-hand side click **Activate** for the appropriate assignment.
2. Fill in the **Reason** (short justification), choose **Duration (hours)** if needed, and click **Activate**.

> 
> Note: Some roles may require you to select a custom activation start time — only use that if you need access to start in the future.

* * *

## 3) Complete the Conditional Access MFA step (PingID)

- After you click **Activate**, you may see a **yellow Conditional Access banner** at the top of the activation pane that says a policy requires additional verification.
- Click the banner and follow the prompts to perform **MFA** using **PingID** (your PingID push or OTP).
- The activation process may take a few moments; wait for the portal to confirm the activation succeeded.

* * *

## 4) Access the DEV Databricks workspace

- Use the workspace endpoint URL provided in the portal or the shared endpoint you were given. Example format:

    https://adb-<workspace-id>.<region>.azuredatabricks.net

- If you had any tabs to the workspace open before activation, **refresh** them (or close and re-open) so your browser acquires the new access token with the stepped-up privilege.
- You will only have access for the **duration** you selected in the PIM activation — when it expires you must re-activate.

* * *

## 5) Accessing Storage (Azure Storage Explorer)

If you need to browse or transfer files in the subscription Storage Account(s):

1. Download **Azure Storage Explorer** from Microsoft:  
`https://azure.microsoft.com/en-us/products/storage/storage-explorer`
2. Install and sign in using **Azure AD** (your corporate account) or use SAS/connection string per the instructions from the owner of the storage account.
3. If you encounter connection or auth issues, ensure the VDI proxy exceptions include the storage endpoints you are trying to reach (sometimes `*.blob.core.windows.net` or specific storage hostnames need to be bypassed).

* * *

## Troubleshooting & common issues

**Workspace fails to load / endless loading spinner**

- Confirm `*.azuredatabricks.net` is present in the proxy bypass list.
- Clear browser cache and cookies, then retry.

**Activation shows error / can’t complete PingID MFA**

- Ensure your PingID device is reachable and registered.
- If PingID push fails, try the OTP/secondary method.
- If you still can’t complete MFA, escalate to Identity team (include timestamp and screenshots).

**Still *not authorized* after activation**

- Confirm you activated the correct group/role in PIM (double-check the Role and Scope fields).
- Check the activation end time in PIM — maybe it expired immediately due to misconfigured duration.

**Storage Explorer cannot list containers**

- Verify you have appropriate RBAC/SAS permissions on the storage account.
- Ensure proxy bypass for storage endpoints.

* * *

## Security notes

- Use PIM activation only for the time required; always follow least privilege principles.
- Put a concise, accurate reason in the activation request — this helps auditors and reduces friction on reviews.
- Do not share your session or access tokens. If you suspect a token was compromised, contact the Security/Identity team immediately.

* * *

## Contacts & escalation

- **Identity Team** (for PIM / PingID issues): [identity-support@yourcompany.example](mailto:identity-support@yourcompany.example)
- **VDI / Tech Support** (for proxy exceptions): [vdi-support@yourcompany.example](mailto:vdi-support@yourcompany.example)
- **Databricks Platform Owners**: [databricks-platform@yourcompany.example](mailto:databricks-platform@yourcompany.example)
- If urgent, include screenshots of the portal pages and timestamp of the attempt.

* * *

## Appendix — quick checklist for Data Engineers

- <input type="checkbox" disabled=""> Add `*.azuredatabricks.net` to proxy exceptions on your Tech VDI
- <input type="checkbox" disabled=""> Open Azure Portal → Privileged Identity Management → My roles → Groups
- <input type="checkbox" disabled=""> Activate the DEV group assignment (fill reason, set duration)
- <input type="checkbox" disabled=""> Complete PingID MFA when prompted (yellow banner)
- <input type="checkbox" disabled=""> Open workspace endpoint and refresh tab(s)
- <input type="checkbox" disabled=""> Download and sign into Azure Storage Explorer if storage access is required

* * *

*Document version: 1.0 — prepared for DEV Databricks workspace access via Tech VDI.*