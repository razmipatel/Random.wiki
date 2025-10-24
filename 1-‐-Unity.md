import requests
import json

# Get current Databricks workspace URL (e.g., "https://adb-1234567890123456.17.azuredatabricks.net")
workspace_url = spark.conf.get("spark.databricks.workspaceUrl")

# Get an access token from the Databricks notebook context
token = dbutils.notebook.entry_point.getDbutils().notebook().getContext().apiToken().get()

# Construct API request
headers = {"Authorization": f"Bearer {token}"}
url = f"https://{workspace_url}/api/2.1/unity-catalog/metastores"

response = requests. Get(url, headers=headers)
data = response.json()

# Pretty-print the result
print(json.dumps(data, indent=2))
