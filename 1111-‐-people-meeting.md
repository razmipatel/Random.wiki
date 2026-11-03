# People Finder Replacement – Meeting Summary

3 November 2026 | Org Explorer Deployment and People Finder Decommissioning

## 1. Executive Summary

The meeting confirmed the deployment approach for **Microsoft Org Explorer as the replacement for People Finder**, with a phased rollout starting on **10 November** and targeting full deployment by **17 November 2026**, ahead of Service Protection (SVP) beginning around 20 November.

The deployment is relatively straightforward because Org Explorer is already available in the Microsoft 365 environment. The primary requirement is to assign users to the existing Teams application.

Key decisions:

- **DWP Messaging (HCL)** will implement the deployment through the Microsoft 365 admin centre.
- Deployment will use three phases: POC users, Business Champions and all users.
- Org Explorer will be available in Teams but **will not be automatically pinned**.
- The Cost Centre field will be enabled in the profile card, with attribute synchronisation implemented separately.
- Nicola's Workplace Technology team will manage user communications.
- People Finder will remain operational alongside Org Explorer until its eventual decommissioning, likely after SVP.
- Job Title updates will initially use a manual request process, with an iRequest workflow considered longer term.

## 2. Agreed Deployment Schedule

1. **10 November – POC deployment** (Planned)

    Enable Org Explorer for approximately 25 users in the existing laptop POC group. Validate access, application functionality and profile information.
2. **13 November – Business Champions**

    Expand to approximately 200 Business Champions following successful POC testing. Collect feedback and identify any significant issues.
3. **17 November – Organisation-wide rollout**

    Make Org Explorer available to all users, subject to successful testing and change approval.
4. **20 November – SVP begins**

    Target completion of the rollout before Service Protection restrictions take effect.

Killian confirmed that a lengthy deployment-ring process is unnecessary because this is an existing Microsoft Teams application rather than a new application installation.

**Change management:** Three separate CRQs are expected, although Razmi will confirm whether a single change with multiple implementation tasks is acceptable. Level 3 change classification was discussed but not definitively confirmed.

## 3. Technical Deployment Requirements

| Area | Agreed approach |
| --- | --- |
| Application | Microsoft Org Explorer in Teams |
| Deployment team | DWP Messaging / HCL |
| Configuration | Assign existing deployed application to target user groups |
| Teams pinning | Optional; users can pin it themselves |
| Cost Centre | Enable visibility in the Microsoft 365 profile card |
| Attribute synchronisation | Separate Entra Connect change |
| Prerequisites | No additional deployment prerequisites identified |
| Privacy | No new concerns identified during discussion |
| User communications | Nicola's Workplace Technology team |

### Cost Centre attribute

The team agreed to enable the Cost Centre property as part of the initial configuration.

- The field will only display when populated.
- The application deployment does not depend on the Cost Centre synchronisation being completed.
- Razmi and Shay will complete lab testing of the Entra Connect synchronisation rule.
- A separate CRQ will be raised for the synchronisation change.

This separates the **Org Explorer rollout from the identity attribute enhancement**, reducing dependencies before SVP.

## 4. People Finder Decommissioning

People Finder will not be switched off immediately when Org Explorer becomes available.

The agreed approach is to run both solutions in parallel, allowing users to familiarise themselves with Org Explorer and compare profile information.

Two existing People Finder references require removal:

| Location | Action | Timing |
| --- | --- | --- |
| MVP splash page | Raise a demand request to remove People Finder | May extend beyond SVP |
| Intranet quick links | Raise a change to remove the existing link | To be scheduled |

The team agreed **not to embed Org Explorer into the intranet**, as this would introduce unnecessary additional work and is outside the immediate replacement scope.

A link to user guidance or communications could be considered instead.

The Service Desk should also be informed of the transition. Killian offered to contact Keith Byrne to ensure awareness.

The actual People Finder decommissioning date remains unconfirmed, with January 2027 mentioned as a possibility.

## 5. Job Title Management

The discussion revisited how users will update their Job Title once People Finder is retired.

### Current position

- The relevant source attribute and update location have been identified.
- There is no existing automated or self-service replacement process.
- People Finder currently allows users to update their own Job Title.
- Job Title information is visible across Teams, Outlook and other Microsoft 365 experiences.

### Proposed approach

**Short term:** Users requiring Job Title changes can submit requests through the existing Identity Management mailbox, potentially routed via the Workplace Experience team.

**Long term:** Introduce an iRequest form with appropriate approval controls, potentially requiring line-manager approval.

The team raised concerns about unrestricted self-service changes, particularly where users could assign themselves misleading senior titles.

No final decision was made about the request-routing model or the future iRequest implementation.

Importantly, **Job Title management is not a blocker for the Org Explorer rollout**.

## 6. Action Tracker

| # | Action | Owner | Target |
| --- | --- | --- | --- |
| 1 | Raise initial Org Explorer deployment CRQ | Razmi | 3 Nov |
| 2 | Confirm POC and Business Champions group details | Killian | Before CRQ approval |
| 3 | Review implementation steps with DWP Messaging/HCL | Razmi / HCL | This week |
| 4 | Confirm CRQ structure and approval requirements | Razmi | This week |
| 5 | Deploy to 25 POC users | HCL | 10 Nov |
| 6 | Validate POC feedback and approve next phase | Killian / team | 11–12 Nov |
| 7 | Deploy to 200 Business Champions | HCL | 13 Nov |
| 8 | Complete organisation-wide rollout | HCL | 17 Nov |
| 9 | Prepare and distribute user communications | Nicola's team | Before wider rollout |
| 10 | Raise demand/change requests to remove People Finder links | Workplace Technology / relevant owners | TBD |
| 11 | Notify Service Desk / Keith Byrne | Killian | Before rollout |
| 12 | Complete Cost Centre sync-rule testing with Shay | Razmi / Shay | TBD |
| 13 | Raise separate Cost Centre synchronisation CRQ | Razmi | After testing |
| 14 | Agree interim Job Title request process | Identity / Workplace Technology | TBD |
| 15 | Arrange follow-up deployment checkpoint | Meeting organiser | Next week |

## 7. Outstanding Decisions and Risks

**Change approvals:** Confirm whether three separate Level 3 CRQs are required. This is the most immediate administrative dependency for meeting the rollout dates.

**User communications:** Nicola's team owns communications, including how to find and pin Org Explorer and the eventual retirement of People Finder. The decommissioning date should not be communicated as confirmed.

**Cost Centre synchronisation:** Testing and the production change remain outstanding, but neither should delay the application rollout.

**Job Title governance:** The future approval and update mechanism needs to be defined, particularly to prevent unauthorised changes to organisational titles.

**Legacy application retirement:** People Finder infrastructure, intranet links and the MVP splash-page reference will require a coordinated decommissioning plan after the new application is established.

* * *

## 8. Your Immediate Priorities

Based on the discussion, I would concentrate on three activities this week:

1. **Get the first CRQ submitted** for 10 November, including HCL implementation steps, pilot group assignments and Cost Centre profile-card visibility.
2. **Agree the subsequent deployment CRQs** for 13 and 17 November, ensuring the approvals can be completed ahead of SVP.
3. **Arrange the lab session with Shay** to validate the Cost Centre synchronisation rule and prepare the separate production change.

The main outcome is that **Org Explorer can now proceed independently of both Cost Centre synchronisation and the Job Title process**. This should allow the replacement application to be made available to all users before SVP, while the remaining identity enhancements and People Finder decommissioning are managed separately.