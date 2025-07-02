CRQ Title:
Upgrade VM SKUs to D16s_v5 for ExpressRoute Production Deployment Testing

CRQ Description:
Objective:
As part of the production deployment for Azure ExpressRoute, we are validating end-to-end connectivity using two Linux-based Azure VMs. To support higher throughput requirements (up to 10 Gbps) and enable accelerated networking features, we need to upgrade the current VM SKUs.

Scope of Change:

Upgrade the following VMs from Standard DS2_v2 to Standard D16s_v5:

rhithazvd15686 (IP: 172.19.54.141)

rhithazvd15171 (IP: 172.19.54.143)

Both VMs are hosted in:

Resource Group: rg-vnet-ith-lz-dev-neu-001

Subscription: sub-ith-dev-neu-001

Region: North Europe (Zone 2)

Enable accelerated networking during the SKU upgrade.

Justification:

D16s_v5 SKUs provide enhanced throughput (up to 10 Gbps) necessary for ExpressRoute performance testing.

Accelerated networking is a requirement for low-latency, high-throughput workloads.

This is a non-disruptive change to test production ExpressRoute network performance before cutover.

Pre-Change Checks:

Confirm VM status is "Running".

Ensure backup snapshots are taken prior to resize.

Post-Change Validation:

Confirm SKU is correctly applied via Azure Portal.

Validate ExpressRoute test traffic flows through upgraded VMs.

Ensure connectivity is unaffected post-upgrade.