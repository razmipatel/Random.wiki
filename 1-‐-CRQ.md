### **Key Discussion Points**

1. **Two Main Use Cases Identified**

    - **CloudBees (AWS) → Databricks (Azure)**

        - Requirement: CloudBees hosted in AWS must connect to Databricks in Azure.
        - Approach: Use an Entra ID Service Principal (configured in CloudBees) to authenticate and manage objects (e.g., notebooks, dashboards) in Databricks.
        - Clarification needed: Whether outbound connections from Databricks back to AWS are required, or if the flow is one-way.
        - Next step: Confirm networking pattern (internet → Azure AIB tenant) with the networking team.
    - **On-Prem → Azure Landing Zone → Databricks**

        - Requirement: On-prem team places files into a location → pipeline automatically copies to Azure Storage (separate Dev/Test/Prod containers) → Databricks consumes data.
        - Idea: Reuse or adapt an existing pipeline (pending confirmation from Paul Burke).
        - Service Principal options:

            - Either reuse existing build SPN, or
            - Create a dedicated least-privilege SPN for storage access.
2. **Alignment with Security & Governance**

    - Security approvals (from Bianca) are in place for the short term.
    - Longer-term strategy: introduce a background pattern to standardize CI/CD for Databricks.
3. **Jenkins / CloudBees Integration**

    - Flow: Developer pushes code from local dev (via Visual Studio/Tech VDI) → Bitbucket → triggers CloudBees Jenkins → updates Databricks notebooks.
    - CloudBees is already integrated with Bitbucket; no new connection required.
    - Service Principal already exists for CloudBees in the dev subscription. Similar setup expected for Databricks.
4. **Future Considerations**

    - Databricks recommends using **Databricks Asset Bundles** (wrapper over Terraform) for CI/CD integration with Jenkins.
    - This will be clarified further in tomorrow’s follow-up call with the ML engineer and Databricks team.
5. **Action Items**

    - Confirm if outbound Databricks → AWS traffic is required.
    - Networking team to validate existing patterns for AWS → Azure connectivity.
    - Check with Databricks whether Entra ID Service Principals should be directly created in Entra and assigned Databricks permissions.
    - Engage Ivano (responsible for CloudBees AIB setup) for connectivity details.
    - Confirm if an existing pipeline can be reused for the on-prem data copy (pending Paul Burke).

* * *

✅ **Summary in one line**:  
The call clarified two main requirements—(1) enabling CloudBees in AWS to integrate with Azure Databricks via service principals, and (2) setting up a pipeline to move on-prem data into Azure storage for Databricks processing—while aligning with security, exploring reuse of existing pipelines, and preparing for Databricks Asset Bundles integration.