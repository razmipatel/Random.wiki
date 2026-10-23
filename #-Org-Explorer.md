# Meeting Summary – People Finder Decommissioning & Org Explorer Rollout

22 October 2026 | AIB | Identity & Microsoft 365

## Executive Summary

The meeting focused on agreeing the approach, responsibilities, governance requirements and timelines for **decommissioning the legacy People Finder application** and transitioning users to Microsoft 365's existing people-search capabilities, supplemented by **Microsoft Org Explorer**.

The objective is to retire the legacy infrastructure, including two Windows Server 2008 virtual machines, without introducing new servers or applications requiring custom development.

The target is to complete the transition **before the end of 2026**, ideally before Razmi's current contract ends around 17 December.

The proposed approach is to enable Org Explorer, communicate the changes, allow users to transition and subsequently decommission People Finder.

## 1. Current People Finder Service

People Finder is a legacy, internally hosted application that provides:

- Employee directory searches against GDS.
- Organisation charts and reporting relationships.
- Employee information, including cost centre and branch code.
- Searches for employees belonging to a particular cost centre.
- A means for HR teams to validate employee onboarding and attribute changes.

**Current infrastructure**

- Hosted on two Windows Server 2008 VMs.
- Uses legacy Apache/JBoss and Novell Identity Manager components.
- No dedicated test environment exists.
- Application changes are considered high risk due to its age and complexity.
- Accessible internally through `peoplefinder.aib.pri/IDM`.

Retiring the service will eliminate the need to maintain these legacy servers.

## 2. Proposed Replacement – Microsoft Org Explorer

Agreed direction

Rather than developing a direct replacement, AIB will use existing Microsoft 365 functionality.

| Capability | Proposed solution |
| --- | --- |
| Employee directory search | Microsoft Teams / Outlook |
| Organisation hierarchy | Microsoft Org Explorer |
| Employee profile information | Microsoft 365 profile cards |
| Cost centre lookup | Custom attribute displayed in profile card |
| Search employees by cost centre | Not currently supported |
| HR onboarding validation | SailPoint IdentityIQ (proposed) |

Org Explorer is already available in the tenant and has been enabled for a limited number of users.

It can be accessed through Microsoft Teams and the web, although the web URL may require a user-friendly shortcut.

**Razmi has already investigated how to expose the cost centre attribute in the Microsoft 365 profile card**, addressing one of the main functional gaps previously preventing migration.

## 3. Technical Considerations

### Cost centre functionality

The existing People Finder application allows users both to retrieve an individual's cost centre and search for employees by cost centre.

The new approach will support displaying the cost centre on an employee's profile card.

However, reverse searching by cost centre will not be available through the proposed solution. This limitation was acknowledged and considered potentially acceptable, subject to stakeholder agreement.

### User provisioning and synchronisation

A concern was raised about the time required for newly onboarded employees to appear in Microsoft 365.

The current process was described as:

Key observations:

- Provisioning through SailPoint may take approximately two hours.
- Microsoft 365 licensing is assigned through dynamic Entra ID groups.
- Group rules include account-enabled status and UPN format, with exclusions.
- The exact delay between provisioning and visibility in Microsoft 365 needs to be tested.
- HR currently uses People Finder to validate onboarding and attribute updates.

**Proposed improvement:** HR should validate provisioning through SailPoint IdentityIQ rather than relying on a directory-search application.

This requires further discussion with Ian.

## 4. Governance and Delivery Framework

Although Org Explorer uses existing Microsoft 365 services, the team agreed that the change should receive appropriate governance and service-readiness consideration.

Areas requiring confirmation:

| Area | Requirement |
| --- | --- |
| Delivery Framework | Confirm whether formal project governance is required |
| Security review | Determine whether security engagement is necessary |
| Architecture Review Board | Confirm whether ARB assessment is required for the cloud enablement or service decommissioning |
| Service readiness | Prepare Service Desk for changes and user enquiries |
| Communications | Agree organisation-wide communications with Nicola |
| Infrastructure retirement | Plan decommissioning of both legacy VMs |

There was general agreement that governance should be proportionate, given that no new infrastructure or bespoke cloud service is being introduced.

## 5. Rollout and Decommissioning Approach

The proposed phased approach is:

1. **Enable Org Explorer**

    Complete configuration, cost centre integration and technical validation.
2. **Communicate the new experience**

    Work with Nicola to explain how users can access Org Explorer and existing Microsoft 365 people-search functionality.
3. **Allow a transition period**

    Keep People Finder available while employees become familiar with the replacement capabilities.
4. **Prepare for retirement**

    Remove People Finder links from the intranet, MVP splash page and other entry points. Prepare the Service Desk and HR teams.
5. **Decommission People Finder**

    Retire the legacy application and its two Windows Server 2008 VMs following appropriate approvals.

A suggestion was made to display a retirement banner directly in People Finder. However, this was considered risky because the legacy application is difficult to modify and has no test environment.

The preferred approach is to communicate through existing corporate channels rather than modifying the legacy application.

## 6. Actions and Owners

| Action | Owner | Timing |
| --- | --- | --- |
| Arrange meeting with Nicola to agree communications and rollout | Kieran / meeting organiser | Early next week |
| Confirm Delivery Framework requirements with Ruth | Kieran / delivery team | Early next week |
| Confirm whether ARB or security review is necessary | Delivery / architecture teams | TBD |
| Complete Org Explorer configuration and cost centre display | Razmi | Before rollout |
| Test employee visibility and synchronisation delays | Razmi / Identity team | Before rollout |
| Discuss HR onboarding validation through SailPoint | Shay / Ian | TBD |
| Identify and remove People Finder links | Relevant application owners | Before retirement |
| Prepare Service Desk communications and readiness | Delivery / Service Desk | Before retirement |
| Plan legacy application and VM decommissioning | Shay / Infrastructure team | Before end of 2026 |

Owners reflect the discussion where identifiable; some responsibilities remain to be formally assigned.

## 7. Key Risks and Outstanding Decisions

| Risk / consideration | Recommended mitigation |
| --- | --- |
| Users cannot search by cost centre | Confirm business acceptance and identify affected teams |
| Newly onboarded users may not appear immediately | Test synchronisation and licensing delays |
| HR loses its existing validation method | Agree SailPoint-based process |
| Employees continue using old bookmarks | Provide clear communications and redirect guidance |
| Service Desk receives unexpected incidents | Complete service-readiness activities |
| Legacy application modification causes disruption | Avoid changes to existing application code |
| Delivery exceeds Razmi's availability | Prioritise technical configuration and handover documentation |

## 8. Immediate Next Steps

The next important milestone is the meeting with **Nicola**, expected during the week commencing 26 October 2026.

That meeting should establish agreement on the replacement experience, communications strategy, rollout dates and responsibilities.

In parallel, the delivery team will clarify governance requirements, including whether an ARB assessment or formal Service Readiness process is necessary.

### Specific priorities for Razmi

From a technical delivery perspective, I would prioritise three activities:

1. **Finalise cost centre integration** into the Microsoft 365 profile card, including validation against the source attribute in Entra ID.
2. **Validate Org Explorer functionality** using representative employees, including reporting hierarchies, newly onboarded users and licence assignment.
3. **Prepare a concise technical handover** documenting the configuration, dependencies, known limitations, deployment steps and support ownership.

**Overall outcome:** The team supports replacing People Finder with existing Microsoft 365 capabilities and Org Explorer. The technical direction is broadly agreed, but the rollout, governance, communications and retirement dates still require formal confirmation.