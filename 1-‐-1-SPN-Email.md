<head></head>

Subject - Clarification on Service Principal Automation and Deployment Model
Hi Team,

Following a discussion with Frank, I wanted to clarify a few points regarding the current and target approach for service principal (SP) creation and usage across the platform and workload subscriptions.

**1. Service Principal Automation (Identity SP)**

- Can you confirm the current status of the automation for creating service principals via the identity deployment pipelines?
- Is the identity SP expected to:

    - Create new service principals (app registrations)?
    - Add them to the relevant Entra ID groups?
    - Store client secrets in Key Vault?
- If this is not yet fully implemented, what is the expected timeline for completion?

**2. Deployment Model (Deployment SPs)**

- Our understanding is:

    - Platform subscriptions (Identity, Connectivity, Management) will continue to use a **shared deployment SP**, scoped via resource groups.
    - Workload landing zones will use **region-specific deployment SPs** (e.g. North Europe and Sweden Central).

    Can you confirm if this is still the agreed model?
- If so, will the creation and RBAC assignment of these region-specific deployment SPs be handled via automation, or should we continue to create and assign these manually for now?

**3. Current State vs Target State**

- For the upcoming production deployment in Sweden Central, should we proceed with:

    - Manual creation of the required SPs and role assignments, or
    - Is there an automated approach we should now be using?

**4. Key Vault Integration**

- Can you confirm whether the current pipeline implementation:

    - Stores SP client secrets in Key Vault, and
    - Supports retrieval of those secrets for downstream deployment pipelines?
- Also, is there any defined approach for handling secret rotation, or is this currently out of scope?

It would be helpful to understand where we are in terms of implementation vs target design so we can reflect this accurately in the HLD and align on the approach for the Sweden deployment.

Thanks,  
Razmi