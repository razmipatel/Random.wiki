Meeting Minutes – SailPoint to Entra ID Integration Project
Discussion Points
1. B2B User ID Requirements
A naming convention for B2B usernames must be defined at the time of user creation.

Username format proposal:

Username = Firstname Lastname (<Partner Name>)

Display Name = Firstname Lastname (<Partner Name>)

Baseline Group = AZZ-RBAC-B2B-<Partner Name>

2. Mandatory Attributes for Identity Cubes
Need to define and understand required attributes for user creation in identity cubes.

3. API Development
Bhavna is progressing with initial stages of API development.

4. Attestation Process
Current state: Manual group assignments for attestation.

Bhavna will explore automation feasibility and provide updates.

5. User Creation Workflow
User creation

Assignment of roles to appropriate groups

Implementation of a "fire and forget" workflow (Bhavna to propose details)

6. iReport Integration
Explore fetching reports from iReport Azure or iReport Entra ID.

Bhavna has requested expedited access to AIB environment for testing.

7. iRequest Form Data Mapping
iRequest form currently provides:

Firstname, Lastname

Email Address

Partner (dropdown selection)

Need to:

Confirm B2B user type and value

Ian to provide a list of user type values for Bhavna

8. Group Naming Convention
Group names will depend on the selected partner name.

Partner name will be sourced from the iRequest form.

9. iRequest Form Finalisation
Collaboration required with iRequest team to finalise form content and logic.

10. Joiner/Leaver Process
Joiner process: Not required.

Leaver process:

Should auto-trigger identity deletion when the user is no longer present.

11. AD Group Synchronization
Decision pending on whether the default AD group should be stored.

AD group should ideally be synchronised with Entra ID.

12. Group Management Considerations
Purview and Defender groups not handled by Entra ID connector.

File Access Manager integration to be explored for managing these groups.

Defined Identity Structure for B2B Users
Identity Type: B2BUser

Start/End Date: Required

Email Address: Required

Username Format: Firstname Lastname (<Partner Name>)

Display Name Format: Firstname Lastname (<Partner Name>)

Baseline Group: AZZ-RBAC-B2B-<Partner Name>

Next Steps
 Bhavna to assess and report on attestation automation.

 Ian to provide user type values list.

 iRequest team to finalise form structure and attribute mapping.

 Further exploration on Purview/Defender group management via File Access Manager.

Let me know if you'd like a formatted document (Word/PDF) or a version with action owners and due dates.




