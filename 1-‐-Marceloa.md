## Current Activities & Status

1. **Enable Workload Identities**  
   - **Description:** Roll out security controls for ELZ developer pipelines—assign managed identities, enforce least-privilege.  
   - **Status / Blockers:** CA policies in audit mode; logging enabled in Log Analytics. SME sign-off pending.  
   - **Target Date:** End of June

2. **SPN Credential Segregation**  
   - **Description:** Segregate service-principal credentials per value-stream/environment for ELZ pipelines.  
   - **Status / Blockers:** Design under review; needs Security Architecture sign-off on isolation model.  
   - **Target Date:** End of July

3. **Secret Rotation & Credential Inventory**  
   - **Description:** Rotate secrets on a 30-day schedule (from current 12-month cadence) and build a central inventory for all workload identities.  
   - **Status / Blockers:** Tooling evaluation in progress; Ops coordination for agent deployment is constrained.  
   - **Target Date:** End of July

4. **Deployment Automation for ELZ**  
   - **Description:** Validate production automation by running a test deployment on a new value stream (e.g., Meniga, Payments); build Terraform pipelines/templates.  
   - **Status / Blockers:** DevOps bandwidth limited; test-slot provisioning needed.  
   - **Target Date:** Mid-July

5. **Automated Quarterly Attestation**  
   - **Description:** Automate ELZ access reviews via SailPoint → iRequest/BMC integration: group management, external B2B invites, attestation workflows.  
   - **Status / Blockers:** Workflow design agreed; needs detailed requirements and connector build (SailPoint API).  
   - **Target Date:** End of September

6. **ELZ Q2 Attestation Handover**  
   - **Description:** Handover of Q2 attestation workflow to Cloud Foundations team for processing.  
   - **Status / Blockers:** Reviews delayed by limited reviewer capacity; follow-up sessions scheduled.  
   - **Target Date:** Complete by end of week

7. **Service Transition to BAU**  
   - **Description:** Onboard Identity Mgmt into ELZ operations—collect SOPs/runbooks and build knowledge base.  
   - **Status / Blockers:** Draft documentation in progress; risk if approval cycles slip.  
   - **Target Date:** Ongoing

8. **SailPoint Integration (HLD)**  
   - **Description:** High-level design for entitlement mapping (PUR form) completed; agreed to consolidate all iRequest-related tasks.  
   - **Status / Blockers:** Final connector build and LAB testing required (~3 weeks); dependency on InfoSys SME availability.  
   - **Target Date:** Early July (R2)


## Known Deliverables (Next Quarter)

- Full production roll-out of Workload Identities (enforce CA policies, 30-day rotations)  
- SPN Credential Segregation solution live across all ELZ developer pipelines  
- Secret Rotation & Inventory tooling deployed with inventory reporting  
- Terraform-based deployment automation validated via Meniga/Payments test deployments  
- SailPoint → iRequest/BMC connector built, tested & operational for quarterly attestations  
- Scheduled & automated ELZ Q3 attestation via SailPoint workflows  
- Finalized BAU runbooks & SOPs published to the team knowledge base  
