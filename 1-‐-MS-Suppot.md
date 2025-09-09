Title:

SQL Managed Instance Deployment Stuck in Provisioning – Plugin Did Not Respond

Summary:

We are experiencing an issue deploying an Azure SQL Managed Instance using Terraform in the North Europe region. The deployment has been stuck in the "Provisioning" state since 08-Sep-2025 and has not completed.

Deployment details:

Resource: mssql-mi-edb-pre-neu-001

Status: Stuck at Step 2/3: Virtual Cluster resize/creation

Region: North Europe

Creation date: 08-Sep-2025 14:53 UTC

Error observed in Terraform:

Error: Plugin did not respond
The plugin encountered an error and failed to respond to the plugin.(*GRPCProvider).ApplyResourceChange call.
Script returned exit code 1


Impact:

The SQL Managed Instance is not usable and remains in an indefinite provisioning state.

This is blocking project timelines as no other operations can proceed while the deployment is stuck.

Steps already taken:

Verified deployment status in Azure Portal (still "In Progress").

Checked Terraform logs (plugin crash at resource creation step).

Attempted multiple runs, but the issue persists.

We need Microsoft support to investigate the backend provisioning issue and assist with either:

Successfully completing the SQL Managed Instance deployment, or

Safely cancelling/removing the stuck resource so that redeployment can proceed.