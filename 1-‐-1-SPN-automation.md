## Service Principal Automation

To support workload and platform deployments across the multi-region Azure landing zone, service principal creation and configuration will be automated as part of the deployment process. The target design is for the identity deployment automation to create the required service principals, assign the appropriate ownership and RBAC permissions, and store the associated client secrets securely in Azure Key Vault for downstream pipeline consumption.

For **platform subscriptions** such as Identity, Connectivity and Management, the design will continue to use a **single shared deployment service principal per platform area**, with deployments segregated operationally through region-specific resource groups and naming conventions. For **workload landing zone subscriptions**, the design introduces **region-specific deployment service principals** to align access more closely to the relevant regional subscription scope.

The intended automation pattern is that the identity deployment component creates the service principals, adds them to the required Entra ID groups, and provisions their secrets into the appropriate Key Vault. This supports a repeatable and controlled deployment model and reduces manual setup activity during environment build and expansion into additional regions.

At the time of writing, this automation pattern represents the **target state architecture**. Some elements of the multi-region service principal automation are still being completed in the deployment pipelines, and manual creation and permission assignment may still be required as an interim measure until the full automation is implemented.

* * *

## Key Vault

Azure Key Vault will be used as the central secure store for deployment secrets associated with the automated deployment service principals. The target design is for service principal client secrets to be created during the automation process and stored directly in the relevant Key Vault, from where they can be retrieved securely by authorised deployment pipelines.

Access to Key Vault will follow least privilege principles. The automation identity responsible for creating and storing secrets will require permission to write secrets, while deployment processes that consume those secrets will only be granted the minimum read access required. This ensures separation between secret creation, storage and usage. For shared platform subscriptions, the same Key Vault pattern will continue to be used, with Sweden-specific and North Europe-specific resources managed within the agreed regional structure.

This approach provides a consistent and secure mechanism for secret handling across both the existing North Europe deployment model and the expanded Sweden Central region. It also supports standardisation of deployment processes across platform and workload subscriptions.

A current limitation in the design is that Azure Key Vault does not natively rotate client secrets on Entra ID app registrations. Secret lifecycle management therefore remains a dependency that must be addressed operationally or through future automation enhancements. This should be recognised as part of the target operating model for the platform.