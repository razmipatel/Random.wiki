**Catalogs**

|  | Option A (Code) | Option B (Descriptive) | Option C (Hybrid) |
| --- | --- | --- | --- |
| Production/Privileged | `AZZ-CAT-PRIV` | `AZZ Privileged Access` | `AZZ-PRIV - Privileged Access` |
| Non-Prod/Shared | `AZZ-CAT-SHARED` | `AZZ Shared Access` | `AZZ-SHARED - Shared Access` |
| External/Partner | `AZZ-CAT-EXT` | `AZZ External Access` | `AZZ-EXT - External Access` |

* * *

**Access Packages**

`[ORG]-[SCOPE] - [RESOURCE TYPE] - [System] - [Role]`

|  | Option A (Code) | Option B (Descriptive) | Option C (Hybrid) |
| --- | --- | --- | --- |
| Example 1 | `AZZ-AP-PRIV-AZ-AAD-GlobalAdmin` | `Azure - Entra ID - Global Administrator` | `AZZ-PRIV - AZ - Entra ID - Global Admin` |
| Example 2 | `AZZ-AP-SHARED-AZ-FinanceApp-User` | `Azure - Finance Application - Standard User` | `AZZ-SHARED - AZ - Finance App - User` |
| Example 3 | `AZZ-AP-EXT-AZ-VendorPortal-ReadOnly` | `Azure - Vendor Portal - Read Only (External)` | `AZZ-EXT - AZ - Vendor Portal - Read Only` |
| Future SPO | `AZZ-AP-SHARED-SPO-HRIntranet-Member` | `SharePoint - HR Intranet - Member` | `AZZ-SHARED - SPO - HR Intranet - Member` |
| Future APP | `AZZ-AP-SHARED-APP-Salesforce-User` | `App - Salesforce - Standard User` | `AZZ-SHARED - APP - Salesforce - User` |

* * *

**Policies**

|  | Option A (Code) | Option B (Descriptive) | Option C (Hybrid) |
| --- | --- | --- | --- |
| Internal | `AZZ-POL-INT` | `Internal Users` | `POL-INT - Internal Users` |
| External | `AZZ-POL-EXT` | `External Users` | `POL-EXT - External Users` |
| Privileged | `AZZ-POL-PRIV` | `Privileged Users` | `POL-PRIV - Privileged Users` |

* * *

**Connected Organisations**

These don't vary much by style — the name needs to be recognisable to external users, so descriptive wins here regardless of which option you pick for everything else.

| Component | Example |
| --- | --- |
| Display Name | `Contoso Ltd (contoso.com)` |
| B2B Baseline Group | `AZZ-B2B-CONTOSO` |