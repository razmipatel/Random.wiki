### **Key Points**

- **Purpose**: Discussion around configuring a jump box for the DBA team to enable controlled access with appropriate rights.
- **Accounts & Permissions**:

    - ADM accounts already have local admin rights.
    - AZZ accounts should only have *standard user logon rights* (not local admin) on the jump box.
- **Jump Box Strategy**:

    - Teams have designated jump boxes (DBA, Identity, etc.).
    - Recommendation: at least two jump boxes per team for high availability.
    - A new management server could potentially be repurposed instead of building a new jump box.
- **Access Method**:

    - AZZ accounts connect via RDP to the jump box.
    - They can run preinstalled tools but cannot install software (no local admin).
    - Proxy and firewall rules will already allow external connectivity.

* * *

### **Group Policy (GPO) Requirements**

- Create a **new GPO** that:

    - Grants the DBA team’s AZZ accounts the right to *log in locally* as standard users on the DBA jump box.
    - Does **not** provide local admin rights.
- Group naming convention:

    - Consistency with existing format → `GPWIN-<team>-M365` (e.g., `GPWIN-DBA-M365`).
- Server OS versions: Windows Server 2022 targeted.

* * *

### **Process / Tasks**

1. **Create a group** (e.g., `GPWIN-DBA-M365`) to contain the DBA AZZ accounts.
2. **Populate the group** with the DBA AZZ accounts (list to be provided).
3. **Raise CRQ/Remedy request** including:

    - Group creation & membership.
    - GPO creation.
    - GPO configuration by Windows team (WIZ).
4. **Task order**:

    - Step 1: Group creation and population.
    - Step 2: GPO creation.
    - Step 3: WIZ applies policy settings.
5. Future changes (new starters, leavers) can be handled via PRs (Permission Requests).

* * *

### **Next Actions**

- Raise a Remedy CRQ covering both group and GPO creation.
- Ensure naming conventions align with existing identity and SQL jump box groups.
- Provide the DBA AZZ account list for inclusion.
- Share CRQ number with stakeholders once approved.

* * *

✅ **Outcome**: DBA team will have controlled RDP access to their designated jump box using AZZ accounts (standard users), while ADM accounts retain local admin for installation/updates.