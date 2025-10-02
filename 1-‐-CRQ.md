### **Key Discussion Points**

1. **Team Availability**

    - Some resources impacted by public holidays in India.
    - A few team members not available for approvals, which slows down testing and deployment cycles.
2. **Private Endpoint Issue (Databricks Web Auth Workspace)**

    - Error encountered when creating a private endpoint for Databricks Web Authentication.
    - Requires **both subresource name** (`browserAuthentication`) and **member names** (`North Europe` + `North Europe-C2`).
    - Options discussed:

        - Assign **multiple static IP configurations** (but complex).
        - Allow **dynamic IP assignment** (simpler but less predictable for firewall rules).
3. **Firewall Rules**

    - Current setup whitelists **individual IPs**.
    - Risk: every new workspace/private endpoint may require repeated firewall updates.
    - Suggested options:

        - Whitelist the **whole subnet range** (preferred for scalability).
        - Use **firewall groups** for easier management.
    - Decision: Proceed with adding the **second IP** for now, revisit design later.
4. **Networking Concerns**

    - Storage and workspaces currently share the same subnet, which is considered **poor network design**.
    - Proposal to revisit subnet separation for storage vs. workspaces once Sachin is available.
5. **Storage Account Replication**

    - Current configuration uses **GRS (Geo-Redundant Storage)**.
    - Agreement: For Databricks, all resources should remain within **North Europe only**.
    - Action: Change storage replication to **ZRS (Zone-Redundant Storage)** or **LRS**, avoiding cross-region replication.

* * *

### **Agreed Actions / Next Steps**

- **Chris** to:

    - Test creating private endpoint dynamically or with additional IP configuration.
    - Update firewall to include the second required IP (temporary solution).
    - Adjust Databricks storage account replication to **ZRS** as per team agreement.
- **Team** to:

    - Revisit **network design** (separate subnets for storage, web auth, and workspaces).
    - Consider long-term approach for **firewall rules** (range-based or group-based, not individual IPs).
- **Sachin (when back)** to review earlier decision on subnet placement.
- **Lorenzo** to monitor approvals and help expedite PR/code change reviews.

* * *

✅ **Main blockers**: Private endpoint configuration complexity + firewall/IP whitelisting strategy.  
✅ **Progress**: Clear path forward (temporary fix with static IP, long-term fix with ranges).  
✅ **Other note**: Agreement to align all Databricks resources under North Europe without geo-redundancy.