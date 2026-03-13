The call focused first on **B2B guest lifecycle management in SailPoint**, with agreement that **Entra ID does not hold or enforce guest end dates**, so lifecycle controls must be handled by **SailPoint**. The team aligned on a simplified model: SailPoint will use the stored end date to send notifications, remove access, delete the Entra guest account, and clean up the SailPoint identity cube. Reactivation is **not** being designed as a special workflow for now; if access is needed again, the user should be requested again through the normal process.

The second part of the call shifted to **delivery status, ownership, and remaining effort**. The main concern is that only **around 70 hours remain** across the work, while scope has grown because items originally expected to be handled by iRequest now require custom SailPoint form and workflow development. Mike will estimate the effort for the B2B lifecycle requirements, and Brian/Simon will need to decide priorities next week.

* * *

# 1) SailPoint B2B call summary

## Main outcome

The team confirmed that **guest account lifecycle must be governed from SailPoint**, not Entra ID, because Entra guest accounts do not natively store or enforce the required end date in the way the project needs.

## Key decisions and discussion points

### 1. Lifecycle ownership

- **Entra ID will not manage expiry automatically** for these B2B guest accounts.
- The lifecycle will instead depend on **SailPoint using the end date held in the identity record**.
- Although Entra ID Governance could manage parts of guest lifecycle, the agreed direction is that **SailPoint remains the lifecycle authority** for this use case.

### 2. Leaver process

- The existing standard leaver process, which depends on source-system population changes, is **not suitable** for B2B users.
- A **new, separate leaver/lifecycle flow** will be created specifically for **TPG/B2B users**.
- This new flow will be based on the **end date stored in SailPoint**, rather than on HR feed removal logic.

### 3. End-date handling

- The end date is available in the **identity cube / SailPoint identity record**.
- SailPoint can use that date to trigger:

    - pre-expiry notifications
    - access removal
    - account deletion workflow actions

### 4. Notifications before expiry

- Mike proposed a notification model with alerts before the end date.
- The discussion referenced:

    - a **first notification**, potentially **30 days before expiry**
    - a **second notification**, potentially **closer to expiry** such as 10 days before
- Exact notification timings still need to be finalised in the requirements/design.

### 5. Time zone concern

- There was discussion about users working across geographies and time zones.
- Rather than overcomplicate the design now, the practical suggestion was to **allow an extra day buffer at request time** where needed.
- Time zone edge cases were acknowledged but **deferred as a secondary concern**, not a blocker for the initial design.

### 6. What happens on the end date

The intended simplified approach is:

- On the end date, SailPoint will:

    - remove roles / entitlements
    - remove access
    - send the delete action for the Entra guest account
    - clean up the SailPoint identity cube

Important point:

- **Role removal must happen before or as part of deletion**, otherwise SailPoint could try to re-provision the account.

### 7. Reactivation

- The team discussed whether a dedicated **reactivation workflow** is needed.
- Agreed direction: **no dedicated reactivation path for now**.
- If the account has expired and been removed, the user should simply go through a **new request process**.
- This keeps the design simpler and avoids unnecessary complexity around partially deleted or disabled states.

### 8. Entra deleted users container

- Once SailPoint deletes the guest account in Entra ID, Entra will handle its own deleted-user retention behaviour.
- That retention behaviour is considered **an Entra-side concern**, not something SailPoint needs to manage further.
- From SailPoint’s perspective, once the account is deleted and access is removed, the lifecycle action is complete.

### 9. Identity cube cleanup

- The SailPoint identity cube should also be removed.
- Mike indicated this can be handled either:

    - by an out-of-box task that deletes identities without accounts, or
    - by custom logic if needed
- This is an important part of ensuring no residual artefacts remain.

### 10. Updating manager / owner

- The team clarified some confusion around “manager”.
- It appears the workflow does **not need a separate manager-update process** for this B2B lifecycle design.
- Changes to actual manager relationships should continue to flow from **SAP / normal upstream processes**, not from a dedicated B2B workflow.

### 11. Approval model for B2B onboarding

The group refined the approval logic for the B2B request form:

- **Any AIB staff member** can potentially raise the B2B request
- **First approval**: the **requestor’s line manager**
- **Second approval**: a **partner relationship manager / governance workgroup**
- That second approval group should be:

    - maintained in **AD**
    - surfaced in SailPoint via a **workgroup sourced from AD**
- This keeps governance scalable and avoids hardcoding individuals into workflows

### 12. Form data model

The team moved toward simplifying the form.

The B2B form should primarily capture:

- first name
- last name
- email address
- partner/company
- start date
- end date

The **partner/company value** becomes critical because it will drive:

- which approval workgroup is used
- who receives lifecycle notifications
- which partner relationship configuration applies

### 13. Configuration approach

A strong idea discussed was to use a **central configuration/custom object** per partner, storing:

- partner name
- associated approval / relationship manager group
- related workflow settings

That would allow onboarding a new partner by:

- creating the partner config
- creating the supporting AD group
- letting the workflow consume that configuration

### 14. Extension of end date

- The relationship manager / responsible approver should be able to **extend the end date**.
- Agreed principle:

    - initial onboarding max = **6 months**
    - extension max = **6 months at a time**
- There was no appetite to over-engineer restrictions on how often this can happen; governance and approvals should provide the control.

## B2B next steps

- Mike to produce a **requirements summary** and update the **design documentation**
- Mike to estimate the **implementation effort**
- Brian and Simon to confirm final sign-off decisions on:

    - who owns the account lifecycle notifications
    - final approval chain
    - notification model
    - any remaining governance choices

* * *

# 2) Weekly / status call summary

## Main outcome

The status portion focused on **scope, hours, ownership, and prioritisation**. The key message was that **remaining hours are tight**, and the move away from iRequest has introduced extra SailPoint development effort that must now be estimated and prioritised.

## Key points

### 1. Remaining hours are limited

- The team has **around 70 remaining hours in total**
- This is not just for one item; it appears to be across the relevant remaining work

### 2. Scope has increased

- Work that was originally expected to sit with **iRequest** is now being absorbed into:

    - SailPoint forms
    - SailPoint workflow logic
    - lifecycle automation
- As a result, effort is higher than originally anticipated

### 3. Need for updated task list and ownership

- Razmi’s existing task list was called out as very useful
- It needs to be kept updated with:

    - current owners
    - any cross-team support activity
    - clear accountability
- The goal is to avoid consuming unplanned hours from the wrong resource pool

### 4. Mike to estimate B2B lifecycle work

- Before any prioritisation decision can be made, Mike needs to estimate the effort for:

    - the B2B lifecycle requirements discussed earlier
    - associated workflow/design changes

### 5. Prioritisation deferred until next week

- The group agreed this cannot really be finalised until **Brian is back**
- Brian is expected to be the person who decides:

    - priorities
    - what fits within budget/hours
    - whether items move ahead now or later

### 6. Communications need to be centralised

- A request was made to ensure key stakeholders are copied into emails and meetings so they do not miss important updates
- There is a need for more **centralised communication and visibility**

### 7. Entra connector / migration topic

There was also discussion about the Entra connector and migration work:

- A **new Entra ID connector/application** is needed for B2B invitation and provisioning capability
- In dev, the team has already deployed a **new connector**
- A future decision is required on whether to:

    - extend the existing connector, or
    - continue with the new connector and eventually retire the older approach
- This is not just a SailPoint technical decision; it needs **AIB-side direction** from Brian and Simon

### 8. Access package support

- The connector/workflow direction also needs to support:

    - B2B invite provisioning
    - extension actions
    - eventual handling of access package-related functionality

## Weekly/status next steps

- Mike to estimate the effort for the B2B lifecycle work
- Razmi’s task list to be updated with clearer ownership
- Brian/Simon to review priorities once back
- Follow-up likely **next week**, probably no earlier than **Wednesday**, given holiday/availability constraints
- Decision still needed on:

    - connector direction
    - migration effort
    - what can realistically be delivered within remaining hours