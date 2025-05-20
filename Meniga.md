Observability
Stick to what’s currently in place, until AIB define a strategic position on observability and monitoring.

SQL MI
No major concerns, but the baseline Security recommendations will need to be agreed and accepted by Meniga, with any risks documented.

Are there SQL MI setup, configuration and management requirements from the Meniga side?

Is there performance and capacity guidance from Meniga to inform the SQL MI design and build?

Additional Points:

Confirm Entra ID integration does not interfere with SQL MI deployment or the use of managed identities already in use.

Validate that there is no requirement to grant Entra users direct database-level access or assign the Directory Reader role in Entra for SQL MI operations.

Define SQL Admin and DB Owner groups in line with Azure SQL standards and ensure these groups are managed via Entra ID PIM for JIT access control and auditability.

Documentation
Can the Meniga documentation be shared with AIB?

Are there Meniga naming conventions we need to adopt?

Kafka
Confirm Kafka <-> Confluent connectivity requirements.

Istio
Outline the Istio service mesh settings to facilitate the AIB requirement.

Cilium
Outline the Cilium observability settings to facilitate AIB requirements.

Connectivity
Clarify exactly what’s being accessed from EDB. Traffic, networks, firewall, UDR, IAM, on-prem, internet.

AKS
New Section

Identify if any permissions are granted at the AKS cluster level (data plane). Validate principle of least privilege at both control plane and data plane levels.

Review the use of Kubernetes RBAC and ensure role assignments align with workload security and compliance.

Confirm workload identity adoption or managed identity binding requirements for pods.

ACR Pull/Push
New Section

Define cross-subscription requirements and constraints for pulling and pushing images between Azure Container Registries.

Clarify identity model: use of managed identity vs. workload identity or federated identity.

Validate firewall, network rules, and role assignments (e.g., ACR Pull role or AcrPush role) in target subscriptions.

Key Vault Access
New Section

Define cross-subscription access scenarios—what service principals, managed identities, or federated identities require access to secrets/keys/certificates.

Confirm if access is needed from external pipelines (e.g., GitHub Actions, Azure DevOps) and validate authentication methods (OIDC federation, SPN with secret/certificate).

Apply least privilege and consider access via PIM-enabled Entra ID groups where feasible.

Federated Credentials
New Section

Explore options for Meniga workload identity using federated credentials:

GitHub Actions: Use OpenID Connect (OIDC) federation with Entra ID.

Azure DevOps: Use workload identity federation (preview/GA depending on region).

3rd-party CI/CD platforms: Confirm compatibility with Entra ID workload identity federation.

Define a standard policy for federated credential setup: scopes, issuer restrictions, subject claim format.

Next Steps
Workshop outputs will inform the AIB Thursday TDA presentation.

