 Revised CRQ Title:
Regenerate Client Secret for SP aib-sp-bmcdiscovery to Enable Production BMC Inventory Scans

📝 Revised CRQ Description:
The service principal aib-sp-bmcdiscovery was originally created to support BMC Discovery for on-prem inventory scanning of RedHat VMs in Azure. It was previously tested and confirmed working in the test BMC environment using a client secret generated on 09-05-25 (CRQ000000706027). However, the production BMC instance now requires access, and the current client secret is no longer accessible.

This CRQ is to:

Delete the existing client secret generated on 09-05-25.

Create and securely share a new client secret to enable production BMC scanning.

App Registration: AIB-SP-xxxxx
Client ID: xxxx

📎 Azure Portal - App Registration Credentials