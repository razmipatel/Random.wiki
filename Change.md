Change Title:
Grant ACR Roles to Terraform Managed Identity for Image Migration

Change Description:
This change involves assigning the following Azure roles to the managed identity mi-github-aib-dev-terraform to enable it to migrate container images from the Meniga ACR (within the Meniga Subscription) to the acrimglzdevneu001 Azure Container Registry (within the Img Subscription):

Container Registry Data Importer

Reader

AcrPush

These roles will allow the managed identity to import, read, and push images securely between ACRs across subscriptions.