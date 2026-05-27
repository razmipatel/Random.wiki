Hi Lorraine — quick update from the troubleshooting call:

* We made progress today and identified a few likely gaps rather than just continuing blind testing.
* The JDBC connection string was reviewed and updated to use the SDC AKS kubelet managed identity client ID, which is required for this SQL/JDBC pattern.
* A missing managed identity role assignment in SDC, compared with North Europe, was also added for parity.
* We tested with both Managed Identity and a temporary SQL username/password, but the connection still failed, so the issue now looks more likely to be network/routing related.
* Ramesh identified that additional egress routes may be required between SDC and North Europe. He is chasing approval for the connectivity change.
* Next step is to implement the routing change, then restart/retest the payment service from SDC.
* If it still fails after the routing fix, the team will consider raising a Microsoft support case with the evidence gathered.



Call summary

The team made progress troubleshooting the SDC AKS to North Europe SQL connectivity issue.

Key findings:

* The firewall change was completed, but the app/pod still fails to connect to SQL.
* Reader access was not enough to exec into pods; temporary elevated access was used for testing.
* Connectivity tests from a running pod showed some network path to the SQL private endpoint, but SQL logs did not show expected inbound/authentication activity from SDC.
* The JDBC connection string was reviewed. The client ID initially appeared wrong; it should use the SDC AKS kubelet managed identity client ID, as JDBC does not support the federated credential pattern being used elsewhere.
* The SDC kubelet identity was missing a role assignment that exists in North Europe, so this was added for parity.
* Testing with both Managed Identity and SQL username/password still failed, pointing back towards a network/routing issue rather than purely authentication.
* Ramesh identified likely missing egress routes between SDC and North Europe. These need approval/change implementation before retesting.
* Decision: implement the identified routing changes first, then retest. Microsoft support may be raised afterwards if the issue remains.

Bullets to share with Lorraine