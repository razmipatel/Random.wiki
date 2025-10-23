## 🧩 **High-Level Purpose**

This code securely mounts an **Azure Data Lake Storage Gen2 (ADLS Gen2)** container into your **Databricks workspace** using a **Managed Identity** (through a Databricks Access Connector).

That means:  
👉 No secrets, keys, or OAuth credentials are stored in code.  
👉 Databricks authenticates to Azure automatically using its managed identity.  
👉 The ADLS container becomes accessible as a local file system path in Databricks (`/mnt/<mount-name>`).

* * *

## ⚙️ **Detailed Line-by-Line Explanation**

### 1. Configuration dictionary (`configs`)

    configs = { "fs.azure.account.auth.type": "CustomAccessToken", "fs.azure.account.custom.token.provider.class": "com.databricks.oauth2.ManagedIdentityTokenProvider"}

Let’s break that down:

| Setting | Purpose |
| --- | --- |
| `"fs.azure.account.auth.type": "CustomAccessToken"` | Tells Databricks that it should authenticate to Azure Storage using a **custom token** rather than basic credentials (like account keys or OAuth secrets). |
| `"fs.azure.account.custom.token.provider.class": "com.databricks.oauth2.ManagedIdentityTokenProvider"` | Specifies that the custom token should come from the **Managed Identity Token Provider**, which automatically requests and refreshes Azure AD access tokens for the Databricks Access Connector. |

➡️ In plain terms:  
This instructs Databricks to use **Azure Managed Identity authentication** to get an **OAuth 2.0 token** from Microsoft Entra ID for accessing ADLS Gen2.

* * *

### 2. Mounting the storage container (`dbutils.fs.mount`)

    dbutils.fs.mount( source = "abfss://<container-name>@<storage-account-name>.dfs.core.windows.net/", mount_point = "/mnt/<mount-name>", extra_configs = configs)

#### **a. source**

    source = "abfss://<container-name>@<storage-account-name>.dfs.core.windows.net/"

- This defines the **Azure Data Lake Storage Gen2 endpoint** using the **ABFS (Azure Blob File System)** scheme.
- `abfss://` = Secure version of the ABFS protocol (uses HTTPS).
- `<container-name>` = Name of your ADLS container (e.g., `raw-data`).
- `<storage-account-name>` = Your Azure Storage account name.

**Example:**

    source = "abfss://raw-data@financeadls.dfs.core.windows.net/"

So Databricks knows **where to connect**.

* * *

#### **b. mount\_point**

    mount_point = "/mnt/<mount-name>"

- This defines **where** in the Databricks file system (`/dbfs`) you want to mount the storage.
- Once mounted, users and notebooks can read/write to this location like a local directory.

**Example:**

    /mnt/rawdata

After mounting, you can do:

    display(dbutils.fs.ls("/mnt/rawdata"))

to list files in that ADLS container.

* * *

#### **c. extra\_configs**

    extra_configs = configs

- Passes the configuration dictionary you defined earlier, so Databricks knows **which authentication mechanism** to use when mounting.

* * *

## 🔐 **What Happens Behind the Scenes**

1. When the notebook runs, Databricks looks at the token provider class — `ManagedIdentityTokenProvider`.
2. This class calls Azure’s **Instance Metadata Service (IMDS)** endpoint to request a token for `https://storage.azure.com/` using the **Databricks Access Connector’s managed identity**.
3. Azure Entra ID issues a **short-lived OAuth 2.0 access token**.
4. Databricks uses this token to authenticate to the ADLS Gen2 endpoint securely via REST APIs.
5. The mount is established — Databricks creates a virtual mapping between `/mnt/<mount-name>` and the ADLS container.
6. The token is **automatically refreshed** by the Databricks runtime when it expires.

* * *

## 🧠 **Why This Is Best Practice**

- **No secrets in code** — managed identity eliminates client secrets, SAS tokens, or storage keys.
- **RBAC-controlled** — access depends on Azure role assignments like *Storage Blob Data Contributor*.
- **Token lifecycle managed** — tokens are short-lived and automatically refreshed.
- **Compliance-friendly** — aligns with enterprise security standards (no static credentials).

* * *

## ✅ **Example (Concrete Implementation)**

    configs = { "fs.azure.account.auth.type": "CustomAccessToken", "fs.azure.account.custom.token.provider.class": "com.databricks.oauth2.ManagedIdentityTokenProvider"} dbutils.fs.mount( source = "abfss://raw@financedatalake.dfs.core.windows.net/", mount_point = "/mnt/raw", extra_configs = configs)

If your Databricks Access Connector’s managed identity has `Storage Blob Data Contributor` access to `financedatalake`, this will work immediately — no secrets required.

* * *

## 🧾 **Post-Mount Usage**

You can now interact with your data directly:

    display(dbutils.fs.ls("/mnt/raw"))

Or use Spark to read/write:

    df = spark.read.parquet("/mnt/raw/sales/2025/01/")df.write.csv("/mnt/raw/processed/output.csv")

* * *

## 🧩 **Goal**

You’ll securely **mount an ADLS Gen2 container** to Databricks `/mnt` using the **managed identity** from your **Databricks Access Connector**, without using client secrets or storage keys.

* * *

## ⚙️ **Pre-Requisites (outside Databricks)**

Before running any code:

1. **Create a Databricks Access Connector** (if not done already):

        az databricks access-connector create \ --resource-group <rg-name> \ --name <connector-name> \ --identity-type SystemAssigned
2. **Assign permissions** to the managed identity on the storage account:

        az role assignment create \ --assignee <access-connector-principal-id> \ --role "Storage Blob Data Contributor" \ --scope /subscriptions/<sub-id>/resourceGroups/<rg-name>/providers/Microsoft.Storage/storageAccounts/<storage-account-name>
3. **Attach the Access Connector** to your Databricks workspace:

    - Go to your Databricks workspace in the **Azure portal**
    - Select **Managed identity** under *Settings*
    - Choose the Access Connector you created
    - Save changes

Once this is done, the Databricks workspace can use that managed identity automatically.

* * *

## 🧠 **Notebook Code (Python)**

You can paste and run this directly in a **Databricks Python notebook cell**.

    # Databricks notebook: Mount ADLS Gen2 using Managed Identity # Step 1: Define variablesstorage_account_name = "<your-storage-account-name>"container_name = "<your-container-name>"mount_point = "/mnt/<your-mount-name>" # Step 2: Build the ABFS source URLabfss_path = f"abfss://{container_name}@{storage_account_name}.dfs.core.windows.net/" # Step 3: Set up the managed identity authentication configconfigs = { "fs.azure.account.auth.type": "CustomAccessToken", "fs.azure.account.custom.token.provider.class": "com.databricks.oauth2.ManagedIdentityTokenProvider"} # Step 4: (Optional) Unmount first if the mount already existstry: dbutils.fs.unmount(mount_point) print(f"Unmounted existing mount at {mount_point}")except Exception as e: print(f"No existing mount to remove at {mount_point}: {e}") # Step 5: Mount the ADLS Gen2 containertry: dbutils.fs.mount( source=abfss_path, mount_point=mount_point, extra_configs=configs ) print(f"✅ Successfully mounted {abfss_path} to {mount_point}")except Exception as e: print(f"❌ Mount failed: {e}") # Step 6: Verify mountdisplay(dbutils.fs.ls(mount_point))

* * *

## 🪄 **How to Run in Databricks**

1. **Open Databricks Workspace**

    - Go to your workspace in the Azure Portal → Launch Workspace → Databricks UI.
2. **Create a New Notebook**

    - Click **Workspace → Create → Notebook**
    - Name it: `Mount_ADLS_ManagedIdentity`
    - Set the **language** to **Python**.
    - Attach it to your **cluster**.
3. **Paste the code** above into a cell.
4. **Run each cell step-by-step** (`Shift+Enter`).
5. **Verify mount**

    - If successful, you’ll see the container contents in the output of:

            display(dbutils.fs.ls("/mnt/<your-mount-name>"))
    - You can now access files using `/mnt/<your-mount-name>` in any notebook.

* * *

## 🧾 **Example Output**

    ✅ Successfully mounted abfss://raw@financedatalake.dfs.core.windows.net/ to /mnt/raw

Then:

    display(dbutils.fs.ls("/mnt/raw"))

might show something like:

| path | name | size |
| --- | --- | --- |
| /mnt/raw/ | sales2025/ | 0 B |
| /mnt/raw/ | customers/ | 0 B |

* * *

## 🧰 **To Unmount (Cleanup)**

If you need to remove it later:

    dbutils.fs.unmount("/mnt/<your-mount-name>")

* * *

## ✅ **Security Notes**

- The **Managed Identity** handles all token requests — no credentials are visible.
- Token lifetime is managed by Databricks.
- Access control is enforced through **Azure RBAC**, not within Databricks.