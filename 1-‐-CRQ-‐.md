Change Request Title

Removal of Temporary Azure Flow Logs Enabled for AEM Troubleshooting

Change Request Description

As part of previous AEM troubleshooting, three Azure Flow Logs were temporarily enabled within the NetworkWatcherRG resource group in the North Europe region. These were not requested by EIR and were only required for short-term diagnostics.

This change request is to remove all three flow logs to revert the environment to its standard configuration.

Details of flow logs to be removed:

nsg-aem-int-dev-neu-001-rg-int-vnet-npd-neu-001-flowlog (NSG flow log)

snet-aem-int-dev-neu-001-rg-int-vnet-npd-neu-001-flowlog (VNet subnet flow log)

vnet-pes-lz-dev-neu-001-rg-vnet-pes-lz-dev-neu-001-flowlog (VNet flow log)

Target Resource Group: NetworkWatcherRG
Location: North Europe
Storage Account: samgmtneu001
Action: Disable and remove the above flow logs.

This change has no impact on production workloads, as the flow logs were only enabled for ad-hoc troubleshooting purposes. Enhanced logging can be re-enabled in the future on an as-needed basis to support incidents.