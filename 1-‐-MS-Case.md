Title:

Unable to Connect to VM via Azure Bastion using Entra ID Authentication

Problem Description:

We have deployed an Azure Bastion instance (vmimddevazz01) but are unable to connect to the VM using Entra ID (formerly Azure AD) authentication.

Despite upgrading Bastion from Basic → Standard → Premium, the option to connect with Entra ID does not appear in the Bastion connection blade (only “VM Password” and “Password from Azure Key Vault” options are available).

Environment Details:

VM Name: vmimddevazz01

VM OS: Windows (with Entra ID Login extension installed during deployment)

Bastion SKU Tested: Basic, Standard, Premium

Role Assignments:

Owner at Management Group and Subscription level

Virtual Machine Administrator Login role at Subscription level

Steps Taken:

Deployed Bastion (vmimddevazz01).

Installed Entra ID Login extension on the VM.

Verified RBAC assignments (Owner + Virtual Machine Administrator Login).

Upgraded Bastion SKU to Premium to check if Entra ID option appears.

Confirmed Bastion connection options still only display VM Password and Azure Key Vault (no Entra ID option).

Issue / Expected Behavior:

Current: Unable to connect to the VM via Bastion using Entra ID credentials.

Expected: When using Bastion (Premium), the Entra ID authentication option should be available for login to the VM.