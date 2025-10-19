## **Test Connectivity**

At **AIB**, public network access to Azure Storage Accounts is **disabled** for security reasons.  
All connections must occur over **private connectivity** from authorised **Tech VDIs**.

To ensure connectivity, Tech VDIs must be **whitelisted** on both:

- The **on-premises firewall**, and
- The **Azure Storage Account firewall**.

If either firewall is missing the VDI’s IP address, connection attempts will fail.

* * *

### **1. Verify Network Access**

Run the following command in **PowerShell** to test connectivity from your Tech VDI to the Azure Storage Account endpoint over **port 443** (HTTPS):

    Test-NetConnection -ComputerName <storage-account-name>.blob.core.windows.net -Port 443

* * *

### **2. Example**

    Test-NetConnection -ComputerName sadbrdnalznpdneu001.blob.core.windows.net -Port 443

Expected result:

    TcpTestSucceeded : True

If `TcpTestSucceeded` returns **False**, it indicates that the connection is being blocked — most likely because the Tech VDI is **not whitelisted** on the:

- **AIB on-premises firewall**, or
- **Azure Storage firewall** for the target Storage Account.

* * *

### **3. Next Steps if Connection Fails**

- Confirm your Tech VDI’s IP address with IT Support.
- Verify that this IP is added to both the **on-premises** and **Azure** firewall rules for the relevant Storage Account.
- Retest the connection once access has been granted.