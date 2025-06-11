Change Title:
Creation and PIM Enablement of RBAC Group for Serial Console Access on Connectivity Subscription


Change Description:
The ExpressRoute delivery project for Azure requires the deployment and configuration of Cisco 8000v routers as virtual machines (VMs) to establish IPsec tunnels over ExpressRoute private circuits. Due to tight timelines, the team will complete the configuration of the routers directly in the Azure Production environment. To enable this, serial console access is needed for the deployed VMs.

This change involves creating an Azure AD group named AZZ-RBAC-CONNECTIVITY-Virtual-Machine-Contributor, enabling Privileged Identity Management (PIM) for just-in-time access, and assigning the Virtual Machine Contributor role to the group at the subscription level (SUB-MG-Connectivity). This role assignment will allow secure and controlled serial console access for the routers’ configuration while enforcing MFA and minimizing standing privileged access.

