<head></head>
# People Finder Replacement – Meeting Summary

30 October 2026 | AIB Identity / Org Explorer Deployment

## Executive Summary

The meeting focused on progressing the replacement of the legacy People Finder application with **Microsoft Teams Org Explorer and the Microsoft 365 Profile Card**, with the objective of completing deployment before the upcoming change freeze.

The team agreed to proceed with the existing functionality, implement the Cost Centre attribute synchronisation, and handle legacy People Finder functionality such as job title updates through a separate process.

**Overall assessment:** Deployment remains achievable before the change freeze, subject to confirmation of governance requirements, completion of the production Entra Connect change, and coordination with Nicola and Killian.

## 1. Key discussion points and decisions

### 1.1 Org Explorer deployment

- Org Explorer functionality already exists in Microsoft 365; the deployment is primarily about enabling access rather than introducing a new application.
- Nicola and Killian need to confirm the remaining deployment, security, data protection and communications requirements.
- A short follow-up meeting was agreed for Tuesday, 3 November.
- The team expressed confidence that deployment could be completed before the change freeze.

**Decision:** Proceed with the existing functionality and avoid expanding the scope unnecessarily.

### 1.2 Cost Centre attribute synchronisation

The Cost Centre attribute needs to be synchronised from on-premises Active Directory into Microsoft Entra ID so it can be displayed in the Microsoft 365 Profile Card.

The technical approach was reviewed:

- A new custom Entra Connect synchronisation rule was successfully tested in the test environment.
- No modification to existing built-in synchronisation rules is required.
- The production implementation should follow the same approach as the tested configuration.
- Changes to Entra Connect are expected to require a Level 3 CRQ and potentially a weekend implementation.
- Frank is on leave for two weeks, but the team discussed progressing with Shay rather than waiting.

**Agreed deployment safeguards:**

1. Rehearse the change again in the test environment.
2. Create and validate the new rule on the passive/staging Entra Connect server.
3. Inspect the connector space and pending exports before enabling production synchronisation.
4. Apply the validated change to the active server.
5. Verify attribute synchronisation and confirm that no unintended object changes occur.

The CRQ must address the worst-case risk of unintended changes to Entra ID objects, potentially affecting user access and mailboxes.

### 1.3 Job title updates – replacement process

People Finder currently allows users to modify their own *Role* field, which maps to the Title attribute in GDS/AD.

The team confirmed:

- Job title self-service will **not be included in the initial Org Explorer deployment**.
- Title values do not appear to originate directly from the authoritative HR feed.
- SailPoint attribute mappings indicate GDS and PRD as sources for Title, although the full synchronisation path requires confirmation.
- An I-Request form could provide a replacement mechanism.
- Initially, users could email the Identity Management mailbox to request manual changes.
- A longer-term solution could automate updates through a PowerShell script taking a username and new title as inputs.

The team also discussed checking historical title changes to understand how frequently the People Finder self-service functionality is actually used.

**Decision:** Investigate an I-Request solution separately; it is not a prerequisite for Org Explorer deployment.

### 1.4 Additional attributes and IP Phone synchronisation

The team reviewed whether other AD attributes should be included while changing the Entra Connect configuration.

- No additional business attributes were identified as necessary.
- A termination/leave date was considered, but this information is not currently available through the existing HR/AD feeds.
- Shay raised a potential issue involving an IP Phone-related attribute.
- A logon script reportedly updates an AD attribute when users log into their workstations, potentially triggering unnecessary Entra Connect synchronisation activity.
- Shay will investigate whether this attribute is still synchronised and whether disabling its synchronisation would reduce overhead.

**Decision:** No additional attributes will be included in the Org Explorer scope. Investigate the IP Phone issue separately.

### 1.5 Architecture governance and ARB requirements

The team questioned whether the replacement and decommissioning of People Finder require an Architecture Review Board submission.

- Initial review of the ARB decision tree suggested that a full submission might not be necessary.
- The replacement primarily enables functionality already available in Microsoft 365.
- However, the team still needs confirmation of the relevant governance and delivery framework requirements.
- Karen Parley was mentioned as a possible contact for clarification.

**Status:** Pending confirmation.

### 1.6 Legacy People Finder decommissioning

The team identified several dependencies associated with retiring People Finder.

**MVP splash page**

- A demand form must be submitted to remove the existing People Finder splash-page link.
- The implementation date must be coordinated with the Org Explorer deployment.
- The team must ensure the link is not removed prematurely.

**Intranet and Quick Links**

- Existing People Finder links must be identified and removed or redirected.
- Brendan McNally was identified as a possible owner of the intranet Quick Links component.
- Kevin will contact Brendan to establish the process.
- A separate general demand request may be necessary.

**User communications**

- Nicola and Killian need to coordinate deployment communications and user guidance.
- Instructions should explain how to update job titles and profile photographs after People Finder is retired.

* * *

## 2. Action tracker

Owners reflect the meeting discussion. Where ownership was not explicit, this is indicated.

| # | Action | Owner | Priority |
| --- | --- | --- | --- |
| 1 | Email Nicola and Killian with outstanding Org Explorer deployment questions and mention the proposed I-Request solution for Title updates | Razmi | High |
| 2 | Arrange a 15-minute follow-up with Nicola, Killian and relevant Identity team members for Tuesday 3 November | Meeting organiser / Razmi to confirm | High |
| 3 | Rehearse the Cost Centre synchronisation rule in the test Entra Connect environment | Razmi / Shay | High |
| 4 | Prepare the Level 3 CRQ for production Cost Centre synchronisation, including risks, validation and rollback | Razmi / Shay | High |
| 5 | Implement and validate the production synchronisation change, beginning on the staging server | Shay / Razmi | High |
| 6 | Confirm whether ARB approval or another governance submission is required | Meeting lead, with Karen Parley | High |
| 7 | Submit the demand form for removal of the People Finder MVP splash-page link | Meeting lead, owner to confirm | High |
| 8 | Contact Brendan McNally about intranet and Quick Links removal | Kevin | Medium |
| 9 | Investigate the proposed I-Request workflow for job title changes and possible automation with Penny | Identity team / Shay | Medium |
| 10 | Check historical People Finder Title changes and confirm the underlying attribute update process | Identity team / Shay | Medium |
| 11 | Investigate the IP Phone attribute synchronisation and possible unnecessary Entra Connect traffic | Shay | Medium |
| 12 | Agree user communications and guidance for job title and profile photograph updates | Nicola / Killian | Medium |

## 3. Immediate priorities for Razmi

**1. Send the follow-up email to Nicola and Killian**

Confirm the deployment requirements, communications, user readiness and any governance dependencies. Explain that job title updates will be addressed separately through a proposed I-Request process.

* * *

**2. Confirm the Tuesday 3 November meeting**

A 15-minute session was discussed for 10:00, although Shay had a potential conflict. The meeting time needs to be confirmed.

* * *

**3. Prepare the production Entra Connect CRQ**

Work with Shay to document the new Cost Centre synchronisation rule, staging-server validation, production implementation, rollback and post-change checks.

* * *

**4. Track the decommissioning dependencies**

Ensure the MVP splash page, intranet links and user communications are coordinated with the Org Explorer go-live date.

## 4. Key risks and dependencies

| Risk / dependency | Impact | Mitigation |
| --- | --- | --- |
| Change freeze approaching | Deployment could slip | Prioritise CRQ and governance confirmation |
| Frank unavailable for two weeks | Reduced implementation support | Rehearse with Shay and use established procedures |
| Entra Connect configuration error | Potential impact on synchronised Entra objects | Staging validation, export review and rollback |
| Job title self-service unavailable | Users lose an existing capability | Interim manual Identity request, followed by I-Request |
| Legacy links removed too early | Users lose access before replacement is ready | Coordinate removal with confirmed go-live |
| Governance requirements unclear | Potential approval delays | Confirm with Nicola and architecture governance |

## 5. Recommended deployment sequence

1. **Confirm requirements** — Nicola and Killian validate the deployment, communications and governance approach.
2. **Prepare production change** — Rehearse the Entra Connect rule and submit the Level 3 CRQ.
3. **Implement Cost Centre synchronisation** — Validate on staging, deploy to production and verify attribute values.
4. **Enable Org Explorer** — Confirm user access, profile visibility and expected functionality.
5. **Communicate the change** — Publish instructions covering Org Explorer, profile photographs and job title requests.
6. **Retire People Finder** — Remove legacy links and decommission the underlying application and servers through the agreed change process.

## 6. Important observation

There are two distinct workstreams that should remain separate:

**Workstream A – Org Explorer deployment (time-critical):** Cost Centre synchronisation, deployment approval, communications and replacement of legacy links.

**Workstream B – Functional improvements (non-blocking):** Job title self-service through I-Request, potential PowerShell automation, and IP Phone attribute synchronisation optimisation.

Keeping these separate should reduce the risk of delaying the Org Explorer rollout.

**Bottom line:** The team is aligned on moving forward. The most important next steps are the Nicola/Killian follow-up and the production Entra Connect CRQ. Neither job title automation nor additional attribute synchronisation should hold up the initial deployment.