Summary of Required Actions for Confluent Cloud Pre-Production Integration
To support the Meniiga deployment of Confluent Cloud in the Pre-Production environment, the following changes are requested:

🔁 Changes to Existing Service Principal
1. Rename Existing SP:

Current Name: AIB-SP-KafkaClient

New Name: AIB-SP-KafkaDevClient

This change helps to clearly delineate usage between Development and Pre-Production environments.

➕ Create New Service Principal for Pre-Prod
2. Create a new SP:

Name: AIB-SP-KafkaSysTestClient

3. Generate a new client secret:

Ensure:

Expiration aligns with your secret rotation policy (e.g. 12 or 24 months).

Store the secret securely in Azure Key Vault or equivalent.

🔐 Configure API Permissions
4. Replicate permissions from AIB-SP-KafkaDevClient
Based on the screenshot, the required permission is:

API: dev.digitalisio.clusterlink

Permission type: Application

Scope/Description: Development Environment Scope

Admin consent: Required and Granted

✅ Ensure "Grant admin consent" is executed for the new SP.

🔧 Notes
The warning “Some actions may be disabled due to your permissions…” implies that you may need Owner or Application Administrator roles to perform renaming or grant admin consent. If you don’t have it, raise a request via your governance or identity management process.

Use consistent naming conventions for clear environment separation (Dev, SysTest, Prod).

