# AIB – Entra Connect Cost Centre Synchronisation

Meeting summary | 5 November 2026

## Executive Summary

The meeting focused on configuring and testing **Microsoft Entra Connect synchronisation of employee cost centre information from on-premises Active Directory into Microsoft Entra ID**, supporting the Org Explorer / People Finder replacement.

The team identified that the outbound synchronisation rule already exists, but the inbound rule needed to populate the metaverse attribute was missing on one of the Entra Connect servers.

A new inbound synchronisation rule was created in the test environment, and a full synchronisation was initiated.

**Key decisions:**

- Implement the change on the passive Entra Connect server first.
- Validate the synchronisation results and pending exports before allowing changes into Entra ID.
- Test switching between active and passive servers, including rollback.
- Target a weekend implementation before the service protection period beginning 20 November.
- Arrange another technical session tomorrow to complete testing.

## 1. Cost Centre Attribute Mapping

The objective is to populate the Entra ID employee cost centre attribute using the existing AD `departmentNumber` attribute.

PROPOSED ATTRIBUTE FLOW

**Active Directory**

`departmentNumber`

**Entra Connect Metaverse**

`employeeOrgData.costCenter`

**Microsoft Entra ID**

Employee organisational data – Cost Centre

### Inbound synchronisation rule

The following configuration was reviewed and created in test.

| Setting | Configuration |
| --- | --- |
| Rule name | In from AD – Cost Centre |
| Direction | Inbound |
| Connected system | Test AD connector |
| Connected object type | User |
| Metaverse object type | Person |
| Scoping filter | `departmentNumber ISNOTNULL` |
| Transformation | Direct |
| Source attribute | `departmentNumber` |
| Target attribute | `employeeOrgData.costCenter` |
| Precedence | Approximately 90 in test; confirm final value |

The team confirmed that the existing outbound rule should handle the metaverse-to-Entra ID mapping without requiring another custom outbound rule.

**Important consideration:** The `ISNOTNULL` scoping filter means that if a user's department number is subsequently removed, the rule may no longer apply. The team acknowledged this but considered it acceptable because employees are expected to have the attribute populated. The deletion behaviour should nevertheless be tested.

## 2. Testing Performed

The team investigated both Entra Connect servers to understand their existing configuration.

**Findings:**

- The inbound cost centre rule existed on one server but was absent from the other.
- The server configurations were not fully aligned.
- The outbound employee organisational data mapping was already enabled.
- The test environment contained relatively few users, making it suitable for initial validation.

A new inbound rule was created in test, and a full synchronisation cycle was started.

However, the full synchronisation was still running when the meeting ended.

**Therefore, the end-to-end synchronisation was not confirmed as successful during the call.**

The team agreed to validate the populated metaverse values and review connector-space changes once synchronisation completes.

## 3. Production Deployment Strategy

The team agreed on a controlled approach using the existing active/passive Entra Connect configuration.

1. **Configure the passive server**

    Create the new inbound rule on the Entra Connect server that currently has exports disabled.
2. **Run full synchronisation**

    Allow the server to process the changes and populate the metaverse.
3. **Validate pending exports**

    Inspect the proposed changes before enabling exports, paying particular attention to unexpected attribute modifications and deletions.
4. **Switch active/passive roles**

    Place the current exporting server into staging mode and enable exports on the updated server.
5. **Execute and validate exports**

    Confirm that employee cost centre values are populated correctly in Entra ID and that no unintended changes occur.
6. **Verify rollback**

    Test switching back to the original server configuration if the change causes problems.

The team recognised that full synchronisation could take several hours because of the number of objects, including devices, processed by Entra Connect.

A weekend deployment was preferred to minimise concurrent directory changes and reduce the risk of synchronisation delays.

One technical point to verify: switching back to the original server is not automatically a complete rollback of attributes already exported. A rollback procedure should explicitly address restoring previous values if required.

## 4. IP Phone Attribute – Additional Improvement

The discussion also covered an existing synchronisation rule involving the AD `ipPhone` attribute.

### Current behaviour

- A legacy Windows logon script records the user's logon IP address and timestamp in the AD `ipPhone` attribute.
- The information was historically used by the Service Desk to identify the workstation or location from which a user logged on.
- This functionality is largely obsolete following the move to virtual desktops.
- Changes to the attribute continue to generate synchronisation activity.

### Findings

The team observed that:

- Test has a rule blocking IP phone updates.
- Production does not appear to have the equivalent restriction.
- The attribute continues to change as users log on.
- These changes may be generating unnecessary synchronisation traffic.

**Proposed improvement:** Stop the legacy attribute from flowing into Entra Connect, potentially filtering it before it reaches the metaverse.

The team agreed not to include this in the immediate cost centre implementation. It should be treated as a separate optimisation once the cost centre change is complete.

## 5. Change Management and Scheduling

The team discussed raising a formal CRQ for the production deployment.

| Item | Outcome |
| --- | --- |
| Technical test | Continue tomorrow, 6 November |
| Production CRQ | Prepare for next week |
| Preferred deployment | Weekend of 14–15 November, subject to approval |
| Alternative discussed | Monday 16 November |
| Service protection | Begins 20 November |
| Frank Boylan | Involve in deployment review if available |

The team also discussed the outstanding CRQ for initial Teams Org Explorer enablement, which was intended to be submitted shortly.

## 6. Actions and Owners

| Priority | Action | Owner |
| --- | --- | --- |
| High | Complete test synchronisation and verify cost centre values in the metaverse | Entra Connect engineer |
| High | Validate outbound mappings and pending export operations | Entra Connect engineer |
| High | Test active/passive server switchover and rollback | Entra Connect engineer / Identity team |
| High | Prepare production CRQ with configuration screenshots, validation and rollback steps | Razmi |
| High | Schedule follow-up technical session for 6 November, afternoon | Razmi |
| Medium | Confirm production implementation window and Frank Boylan's availability | Identity team |
| Medium | Complete separate Org Explorer Teams enablement CRQ | Razmi |
| Medium | Investigate removing legacy `ipPhone` synchronisation in production | Identity team |
| Low | Resolve access to the shared OneNote technical documentation | Entra Connect engineer / Razmi |

## 7. Risks and Considerations

| Risk | Mitigation |
| --- | --- |
| Unexpected attribute exports | Inspect pending exports before enabling the updated server |
| Synchronisation delays | Schedule during a low-activity weekend |
| Incorrect rule precedence | Verify no conflicts with existing inbound rules |
| Missing cost centre values | Validate the AD source and metaverse before exporting |
| Attribute removal not propagated | Test behaviour when `departmentNumber` becomes null |
| Active/passive configuration drift | Compare rules and settings across both servers |
| Incomplete rollback | Document how exported values would be restored |

## Recommended Next Steps

The immediate priority is to complete the test validation and document the production procedure.

For the CRQ, I would recommend explicitly including **the expected number of modified users and a zero-tolerance threshold for unexpected deletions** before exports are enabled.

This is particularly important because the team intends to update a large number of employee objects through a full synchronisation.

The key outstanding question is whether the test confirms that the cost centre value reaches Entra ID correctly without triggering unrelated attribute changes.

Once that is verified, the production implementation should be relatively straightforward, provided the staging-server switchover and rollback procedures have been tested successfully.