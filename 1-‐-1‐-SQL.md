Hi Lorraine — quick update from the troubleshooting call:

* We made progress today and identified a few likely gaps rather than just continuing blind testing.
* The JDBC connection string was reviewed and updated to use the SDC AKS kubelet managed identity client ID, which is required for this SQL/JDBC pattern.
* A missing managed identity role assignment in SDC, compared with North Europe, was also added for parity.
* We tested with both Managed Identity and a temporary SQL username/password, but the connection still failed, so the issue now looks more likely to be network/routing related.
* Ramesh identified that additional egress routes may be required between SDC and North Europe. He is chasing approval for the connectivity change.
* Next step is to implement the routing change, then restart/retest the payment service from SDC.
* If it still fails after the routing fix, the team will consider raising a Microsoft support case with the evidence gathered.