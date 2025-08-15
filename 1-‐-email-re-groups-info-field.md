Hi James / Shay,

We need to find a way to store Tier 0 / Tier 1 privileged classification data on our Entra ID groups so that this information can be used for entitlement mapping in irRequest forms, similar to the work James has done previously for on-premises Active Directory groups.

Unfortunately, Custom Security Attributes are not currently supported for Entra ID groups, and extending the group schema is unlikely to be a viable option—particularly if we need SailPoint to ingest this metadata into its identity warehouse for governance and reporting purposes.

I have noticed that some Entra groups already have CRQ references or description text populated. Could we potentially use the Azure RBAC group Description field to store the Tier classification? Or is this field reserved exclusively for CRQ or functional description information?

Your thoughts on feasibility—and any constraints or best practices—would be appreciated so we can determine the most practical approach.

Thanks,
Razmi