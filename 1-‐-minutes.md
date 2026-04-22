## Summary

The call focused on two main areas:

1. **Azure Front Door purge/RBAC limitations**
2. **M4 Sweden Central service principals, AKS/container registry access, Key Vault access, and scope clarifications**

A secondary point was confirmation of the current **multi-region logging approach** and some discussion around the recent **change freeze/connectivity incident**.

* * *

## Call Summary

### 1) Azure Front Door purge access and RBAC

The team discussed whether it is possible to restrict a service principal so it can purge cache for only specific **domains** within an Azure Front Door profile.

The conclusion was:

- Purge operations can be targeted to a specific **domain/path** in the pipeline logic.
- However, **RBAC does not appear to be separable at domain level** within Front Door.
- Access appears to be granted at the **Front Door profile/resource scope**, not per domain.
- There does not seem to be clear Microsoft documentation explicitly stating this limitation.
- Current built-in roles that include purge capability are broader than desired, so **least privilege at domain level is not currently achievable** with the present architecture.
- The practical workaround discussed was:
    - keep a **single pipeline** and control which domains/paths it purges through pipeline logic and approvals, or
    - if strict segregation is required, consider **separate Front Door profiles** for domains requiring separate administrative boundaries.
- If challenged, the plan is to **raise a Microsoft support case** to validate the limitation and cover the team formally, even if the likely outcome is only a feature request.

### 2) Sweden Central M4 service principals

The bulk of the call was to clarify which service principals are needed for **Sweden Central (SDC)** and how they should be named and permissioned.

The request from Maurice covered:

- **Key Vault SPs for Jenkins**
- **CloudBees SPs**
- **AAP/Jenkins SPs**
- **SPs for value streams to pull from Key Vault**

The discussion clarified what needs to be created and what already exists.

#### Key Vault SPs for Jenkins

These are needed per relevant environment/subscription for the M4 value streams in scope. The approach is understood and follows the existing pattern:

- create SPs
- create supporting groups
- add SPs to groups
- assign RBAC at subscription level
- add to Conditional Access policies
- update the information list / change record

#### CloudBees vs Jenkins naming and usage

There was some historical inconsistency in naming.

Key conclusions:

- **CloudBees SPs** are for cloud-based pipeline activity in **dev/test/pre-prod**
- **Jenkins SPs** should be used for **production/on-prem pipeline execution**
- One of the existing **AAP** service principals was effectively serving the same purpose and should really be treated/named as **Jenkins**
- The naming had become inconsistent due to earlier rushed implementation decisions

Agreed direction:

- create **CloudBees SPs for pre-prod**
- use/create **Jenkins SPs for prod**
- standardise naming moving forward so production pipeline identities align to the **Jenkins** naming model

#### Cards and Payments

There are no equivalent CloudBees SPs yet for some areas such as **Cards** and **Payments**, but Frank confirmed the pipeline SPs are tied primarily to the **clusters**, not to workload namespaces with fine-grained segregation.

So the approach should mirror the existing model used elsewhere rather than introducing unnecessary granularity.

### 3) AKS and container registry permissions

A useful catch from Frank was that the pipeline identities also need the right **container registry permissions**.

The model discussed was:

- **kubelet / cluster identities**: typically need **pull**
- **cosign identities**: also need **pull**
- **pipeline SPs**: need **push**
- in some cases pipeline SPs may also need **delete** for image cleanup, but that needs confirmation before granting

There was concern about some existing production permissions and whether older CloudBees production identities should still exist at all. The view was that at least one of those should probably no longer be used, but changes should be handled carefully.

### 4) SPs for value streams pulling secrets from Key Vault

This turned out to be easier than expected.

The discussion confirmed that the identities used by workloads/pods to access Key Vault secrets are the **federated credential managed identities**, and these are:

- **created by code**
- not something that needs to be manually created as part of this task

That removed a large chunk of manual effort.

### 5) Scope clarification: M4 vs EDB / Meniga / PFM / SQL

There was some important clarification around what is and is not in scope.

- The **M4 clusters** in scope are essentially the clusters in the **PES subscriptions**
- The **EDB-hosted Meniga/PFM functionality** is more complicated because it depends on **SQL**
- **SQL remains out of scope**
- Therefore, new cluster builds may proceed for the in-scope parts, but full Meniga/PFM functionality would not come across unless the SQL-related pieces are separately addressed
- Any **kubelet identity permissions to SQL** would need to be replicated later if those new clusters must read from the same SQL resources

So the immediate conclusion was:

- proceed for M4 scope,
- but SQL dependencies and related permissions will require later alignment with the application team and Liz

### 6) FEZ / Front Door certificates / Key Vault

They also revisited the FEZ/front-door-related Key Vault question.

Understanding from the call:

- FEZ appears to use a Key Vault to hold secrets/certificates related to Front Door
- Front Door is a **global service**, but the associated **resource group location** can still create management issues
- That supports the concern previously raised that even globally scoped services may become operationally awkward if their management objects sit in region-specific resource groups

This area was not fully resolved, but the key questions were captured correctly.

### 7) Logging and diagnostics in Sweden Central

Frank confirmed the current approach for logging in SDC:

- a new **regional Log Analytics workspace** will exist in Sweden Central
- a regional **Event Hub** path remains in place
- Swedish resources will send diagnostics to the Sweden Central workspace
- Entra diagnostic settings will need to be configured to stream to both:
    - Event Hub
    - Log Analytics

However:

- **managed identity sign-in logs** are intentionally **not** being added to Log Analytics due to cost concerns
- those will continue to go only to **Event Hub**
- as a result, diagnostic settings will remain split rather than fully consolidated

### 8) Change freeze / incident context

At the end of the call there was brief context on the recent incident:

- the change freeze was triggered after connectivity issues during a period where multiple changes were happening at the same time
- there was confusion over which change caused the issue
- it appears another team’s change was ultimately responsible rather than Frank’s team’s work

* * *

## Actions

### Immediate actions for you

1. **Document the Front Door RBAC position**
    - Write back clearly that cache purge can be scoped by domain/path in the pipeline logic, but RBAC appears to be only at Front Door profile/resource scope, not per domain.
    - Position pipeline controls and approvals as the practical mitigation.
2. **Consider raising a Microsoft case on Front Door RBAC**
    - Use this if the team pushes back and wants formal confirmation from Microsoft.
3. **Create Key Vault SPs for the M4 Sweden Central environments in scope**
    - Follow the existing Jenkins/Key Vault pattern.
    - Create supporting groups.
    - Add SPs to groups.
    - Assign RBAC at subscription scope.
    - add to CA policies.
    - update the information list / CRQ.
4. **Create CloudBees SPs for pre-prod only**
    - Follow the current cluster-based model.
    - Do not introduce finer namespace-level RBAC unless explicitly required.
5. **Use/create Jenkins SPs for production**
    - Treat the production pipeline identities as **Jenkins** rather than CloudBees.
    - Standardise the naming accordingly.
6. **Review and clean up inconsistent naming**
    - Especially where older **AAP** naming should really map to **Jenkins**.
    - Capture this in the design/change notes so there is a clean operating model going forward.
7. **Confirm container registry permissions before implementation**
    - Kubelet identities: pull
    - Cosign identities: pull
    - Pipeline SPs: push
    - Pipeline delete permission: confirm necessity before granting
8. **Validate whether old production CloudBees identities should remain**
    - At least one appears likely obsolete or incorrectly retained.
    - Do not remove immediately without confirmation.
9. **Exclude manual creation of workload Key Vault access identities**
    - Federated credential managed identities for pod/workload Key Vault access are created by code, so no manual SP work is needed here.
10. **Clarify M4 cluster scope with Maurice / Dan**

- Confirm whether scope is strictly the M4 clusters in PES subscriptions.
- Confirm whether EDB / Meniga / PFM cluster rebuilds are included or excluded.

1. **Clarify SQL dependency handling**

- If new clusters will still need to read from the same SQL resources, engage Liz later to replicate the kubelet/identity permissions.
- Treat this as a follow-on item because SQL is currently out of scope.

1. **Discuss Front Door / FEZ / Key Vault questions with Dan**

- Especially the regional management implications for global resources.

1. **Run the proposal past Maurice**

- Validate that the SP creation plan and scope assumptions align with what the M4 team expects.

1. **Raise a CRQ**

- Include peer review and tracker update before implementation.

### Confirmed non-actions / not needed now

1. **No manual creation of value stream Key Vault pull identities**
    - These are code-delivered federated identities.
2. **No concern over lab-only RBAC changes**
    - Frank confirmed change management is not needed for minor lab changes.
3. **Do not overcomplicate Log Analytics settings**
    - Managed identity sign-ins stay Event Hub only.
    - No need to force diagnostic setting consolidation.

* * *

## Suggested concise action list for your notes

- Write up Front Door RBAC limitation and workaround
- Open Microsoft case if needed
- Create Key Vault Jenkins SPs for in-scope SDC subscriptions
- Create CloudBees SPs for pre-prod
- Create/use Jenkins SPs for prod
- Standardise naming, especially AAP vs Jenkins
- Confirm ACR permissions: pull/push/delete as applicable
- Confirm whether legacy prod CloudBees SPs should be retired
- Exclude federated workload identities from manual work
- Confirm final scope with Maurice/Dan
- Follow up on SQL/kubelet permissions later with Liz if needed
- Raise CRQ and peer review before changes