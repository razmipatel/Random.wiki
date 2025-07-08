Title: Request for VM SKU AZ Whitelisting Across PES-DEV Subscription – North Europe Region

Description:

Hi Microsoft Support,

We would like to request availability across all three Availability Zones (AZs) in the North Europe region for the following VM SKUs under our PES-DEV subscription:

Requested VM SKUs:
Standard_D8s_v5

Currently not available for subscription in all 3 AZs.

Required for in-flight CRQs being raised by Orla for Kamesh.

Standard_D16s_v5

Recommended by Deloitte and Globant during our investigation.

Not available across all AZs in North Europe.

Standard_D4ps_v6

Recommended by Mustapha.

Available in North Europe, but not across all 3 AZs.

Standard_D4pls_v6

Also recommended by Mustapha.

Available in North Europe, but limited to only certain AZs.

Justification:
These SKUs are required to support our AKS PES-DEV cluster autoscaling and memory optimization, as investigated under [CLD-2608].

We’ve validated availability using the az vm list-skus command (please refer to screenshot attached for reference), confirming partial or no AZ support for the above SKUs.

Attachments:

Screenshot output from az vm list-skus

References to internal CRQ and JIRA tickets for justification