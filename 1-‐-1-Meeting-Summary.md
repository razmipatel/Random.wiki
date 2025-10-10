Hi Team,

Following our discussion this morning and Marcelo’s point about placement, I reviewed the Microsoft Cloud Adoption Framework guidance on **Data Management Landing Zones**. The reference architecture suggests placing **Databricks Unity Catalog** alongside **Microsoft Purview** within the **Data Management Landing Zone subscription** — as both are data governance services.

Since we don’t yet have a dedicated Data Management Landing Zone, our current decision to host Unity Catalog in the **Identity subscription** remains pragmatic — given it currently serves as our governance and IAM boundary. This ensures centralized control until a proper data management subscription is established.

Once the Data Landing Zone is in place, we can revisit the design and align Unity Catalog and Purview under that structure for consistency with CAF principles.

Kind regards,  
**Razmi**