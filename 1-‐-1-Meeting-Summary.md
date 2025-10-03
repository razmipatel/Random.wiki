### **Purpose of the Call**

- Prep session to clarify requirements for an upcoming deeper workshop on Databricks CI/CD ("Dabs").
- Goal: Understand current environment, challenges, and expectations to tailor next session.

* * *

### **Key Points Discussed**

1. **Current Setup & Tools**

    - Team currently uses **Bitbucket** as Git provider.
    - Previous experience in **Azure DevOps**, but not used in this project.
    - **Terraform** is used for infrastructure provisioning.
    - CI/CD pipelines leverage **Jenkins (on-prem)** and **CloudBees (AWS SaaS)**.
    - Networking: CloudBees already VPN-connected into tenant.
2. **Use Cases**

    - Focus on **MLOps (model productionisation)** and **Data Engineering pipelines**.
    - Need guidance on best practices for **moving files/models across environments** with Databricks.
    - Propensity models currently deployed; not fraud models.
3. **Requirements & Gaps**

    - Clarification needed on **Terraform vs Databricks capabilities**:

        - What is provisioned via Terraform (e.g., workspace creation) vs what can be managed directly in Databricks.
    - Best practices for **multiple workspaces**:

        - Service Principal setup (Entra ID vs Databricks-specific).
    - Understanding differences between **infra pipelines vs ML pipelines**.
    - Clarification of **two Jenkins instances** in use and future standardisation (likely CloudBees).
    - Future concern: connectivity for **serverless compute/model serving** (not in current scope, but flagged for later phases).
4. **Training Needs**

    - Some team members (e.g., Junior) lack prior exposure to Databricks CI/CD.
    - Action: complete **Databricks CI/CD training** before next session.
    - This will help make follow-up sessions more effective and specific.

* * *

### **Next Steps / Actions**

- **Junior** to complete Databricks CI/CD training this week.
- **Follow-up workshop** scheduled for **Friday next week (around 11–12pm)**, focused on:

    - Databricks CI/CD overview.
    - Terraform vs Databricks scope clarification.
    - Service Principal best practices across multiple workspaces.
    - MLOps pipeline considerations.
- Infrastructure team to prepare guidance on:

    - “What is possible via Terraform vs Databricks UI.”
    - Networking/Service Principal requirements.

* * *

✅ **In summary**: The team is at an early stage with Databricks CI/CD. They use Bitbucket, Terraform, and CloudBees but need clarity on workspace/service principal setup, Terraform boundaries, and Databricks-specific CI/CD best practices. Training will be completed this week, and a follow-up workshop is booked to dive deeper into implementation.