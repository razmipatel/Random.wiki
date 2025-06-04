Subject: Support Request: ACR Pull Fails from On-Prem Jenkins with SP Despite Working from Other Locations

Hello Support Team,

We are encountering an issue where our Jenkins pipelines are failing to pull Docker images from Azure Container Registry (ACR). The following error occurs during the image pull step:

css
Copy
Edit
error pulling image configuration: download failed after attempts=1: denied: {"errors":[{"code":"DENIED","message":"requested access to the resource is denied"}]}
Key Details:

The Service Principal (SP) (b8d58fe9-d1c7-479b-aac5-581b3689bb02) has the AcrPush role assigned, which includes both push and pull permissions, per [Azure Docs](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-roles).

The same SP can successfully pull images from a local machine when connected via VPN.

However, the same pull operation fails when triggered through Jenkins on-prem.

Other ACR operations (including push, delete, and even pulling the image when it already exists locally) work fine from the same on-prem Jenkins.

Environment:

ACR name: acrpeslzdevneu001

SP: b8d58fe9-d1c7-479b-aac5-581b3689bb02

Request:
Could you please investigate this issue at your earliest convenience? It’s currently blocking us from deploying updates to our environment.

Let us know if you need logs, additional context, or any other details to assist in troubleshooting.

Thanks in advance!
Razmi