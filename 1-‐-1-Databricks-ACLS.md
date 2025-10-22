Since this is **Databricks with Unity Catalog**, the permission model is **catalog/schema/table–based**, and **workspace admin rights alone are *not* sufficient** for data access.

Let’s break this down carefully.

* * *

## 🔍 **Summary of the Problem**

Even though Rajesh is a **workspace admin**, the error message shows:

    [INSUFFICIENT_PERMISSIONS]Principal "Rajesh Nayak" does not have USE SCHEMA on Schema 'system.access'

That means Rajesh has full **workspace-level privileges** (e.g., can manage clusters, jobs, dashboards) but **not Unity Catalog data privileges** on the `system.access` schema.

Unity Catalog isolates **data permissions** from **workspace permissions**.  
So being a workspace admin ≠ having `USAGE` or `SELECT` on a catalog/schema/table.

* * *

## ⚙️ **What’s Needed**

To query data in Unity Catalog (and therefore render visualizations in dashboards), Rajesh needs **data access privileges**:

| Object | Required Privilege | Purpose |
| --- | --- | --- |
| **Catalog (e.g., `system`)** | `USE CATALOG` | Lets the user access the catalog |
| **Schema (e.g., `access`)** | `USE SCHEMA` | Lets the user reference the schema |
| **Tables/Views** | `SELECT` | Lets the user read data from the tables or views |
| *(Optional)* | `EXECUTE` on Functions | Needed if the dashboard uses functions or stored procedures |

* * *

## ✅ **How to Fix It**

### Step 1 – Confirm the catalog path

Identify the full path of the data source being queried:

    system.access.<table_name>

### Step 2 – Grant permissions in Unity Catalog

Run these SQL commands in a Databricks SQL editor or notebook as a **Catalog Owner** or **Metastore Admin**:

    -- Allow Rajesh to access the catalogGRANT USE CATALOG ON CATALOG system TO `Rajesh Nayak`; -- Allow Rajesh to access the schemaGRANT USE SCHEMA ON SCHEMA system.access TO `Rajesh Nayak`; -- Allow Rajesh to read all current tables/viewsGRANT SELECT ON ALL TABLES IN SCHEMA system.access TO `Rajesh Nayak`; -- (Optional but recommended) Grant SELECT on future tablesGRANT SELECT ON FUTURE TABLES IN SCHEMA system.access TO `Rajesh Nayak`;

If your environment uses **groups** (recommended best practice):

    GRANT USE CATALOG ON CATALOG system TO `analyst_group`;GRANT USE SCHEMA ON SCHEMA system.access TO `analyst_group`;GRANT SELECT ON ALL TABLES IN SCHEMA system.access TO `analyst_group`;

Then ensure Rajesh is a member of that group.

* * *

## 🧩 **Why Workspace Admin Isn’t Enough**

| Capability | Controlled By | Scope |
| --- | --- | --- |
| Create/modify clusters, jobs, dashboards | Workspace Admin role | Workspace-level |
| Access tables & schemas in Unity Catalog | Unity Catalog privileges | Data-level |

Databricks intentionally separates these to enforce **least privilege** and **data governance**.  
Even metastore admins often delegate schema/table permissions separately to maintain compliance.

* * *

## 🧠 **Optional Validation Steps**

You can verify Rajesh’s current permissions with:

    SHOW GRANTS ON SCHEMA system.access;SHOW GRANTS TO `Rajesh Nayak`;

That will show whether `USE SCHEMA` and `SELECT` are present.

* * *

## 🚀 **Summary of Required Actions**

1. Log in as **metastore admin** or **catalog owner**.
2. Run the `GRANT` statements shown above.
3. Verify with `SHOW GRANTS`.
4. Refresh the dashboard — it should now render correctly.