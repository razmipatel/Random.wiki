### **Change – Notes**

This change is to update the required firewall rules for the Databricks solution on the Azure firewall.

- **Reference Original CR:** CRQ000000752277 (previously created firewall rules).
- **Update:** Modify **Rule 2** to include an additional destination IP for the WebAuth workspace.

#### Rule 2 – Updated

**Allow Tech VDI users to access the Databricks console.**

- **Source:**  
172.19.79.65, 172.19.79.66, 10.254.100.122, 10.254.100.123, 10.254.101.43, 10.254.101.62, 10.254.101.63, 10.254.101.66, 10.254.101.67, 10.254.101.68
- **Destination (Updated):**  
172.19.94.71, 172.19.94.72, **172.19.94.73**
- **Protocol/Port:**  
TCP/443

* * *

### Additional Information

**2. When is it scheduled to be implemented?**  
01 Oct 2025, 17:00 – 23:00

**3. What teams are required to support this change and has their support been confirmed?**  
Cloud Ops Team

**4. What services, if any, could be impacted and risk to these services?**  
Low risk – minor update to existing firewall rule.

**5. Are you aware of any possible impacts from any other changes scheduled in this Change Window?**  
Not at this point in time.

**6. What validation (production testing post deployment) will be carried out to verify the success of the deployment?**  
Databricks team will validate connectivity to the Databricks console.

**7. Is there a back-out plan in place and has it been tested?**  
Yes – remove the additional IP address if issues occur.