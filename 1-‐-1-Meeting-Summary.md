### Change Notes (Update)

This Change is to update the required firewall rules for the Databricks solution to the Azure firewall.

- **Reference Original CR:** CRQ000000752277 (where the original firewall rules were created).
- **Update:** Modify **Rule 2** (allow Tech VDI users to access the Databricks console).

**Previous Destination IPs:**  
172.19.94.71, 172.19.94.72

**Updated Destination IPs (to include WebAuth workspace):**  
172.19.94.71, 172.19.94.72, **172.19.94.73**

**No other changes** to rules or scope are required.

* * *

### Additional CR Sections Update

- **Summary:**  
Update firewall Rule 2 to include additional WebAuth workspace IP (172.19.94.73), referencing original CRQ000000752277.
- **Risk Level:**  
Low (change validated, minor update to existing rule).
- **Testing / Validation:**  
Connectivity to Databricks console will be validated by Databricks team post-implementation.