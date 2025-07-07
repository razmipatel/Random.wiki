🔧 Title:
Deploy Temporary VM in PES-DEV to Troubleshoot AKS Connectivity to AEM (MS Case: 2507070050001917)

📝 Description:
As part of ongoing investigation under Microsoft Support Case 2507070050001917, we are deploying a temporary VM in the PES-DEV environment to perform direct connectivity testing to Adobe Experience Manager (AEM) hosted behind a Private Endpoint.

This is to validate outbound HTTPS (port 443) traffic from a VM on the same network path as our AKS cluster, bypassing AKS complexity. DNS resolution has been confirmed to be working, and Azure Firewall logs show no explicit deny rules for outbound traffic on port 443. However, HTTPS connectivity to the AEM private endpoint (pe-aem-int-dev-neu-001.aem.azure.cloud | IP: 172.19.94.20) is still failing.

The test VM will help isolate whether the issue is AKS-specific or network/firewall-related.

✅ Tasks:

Task 1: Deploy Temporary Test VM in PES-DEV

Owner: [Assign team/member]

Due: [Today’s Date]

Details: Deploy a VM in the same subnet or with equivalent outbound routing as the AKS cluster. Configure NSG rules if needed. Use the VM to test HTTPS connectivity to pe-aem-int-dev-neu-001.aem.azure.cloud.

Task 2: Decommission and Delete VM

Owner: [Assign team/member]

Due: [Today + 2 days]

Details: Remove the VM after testing is complete and results are documented for Microsoft Support.

