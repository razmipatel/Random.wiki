Change Title:
Assign AcrPull Role on acrimglzdevneu001 to User-Assigned Managed Identity (manid-cos-pez-lz-dev-neu-001)

Change Description:
This change assigns the built-in AcrPull role on the new Azure Container Registry acrimglzdevneu001 to the existing User-Assigned Managed Identity manid-cos-pez-lz-dev-neu-001, enabling pull operations from AKS.

Reference: This follows on from Change CR000000707802, which created the UAMI and granted it AcrPull on acrpeslzdevneu001.

Key Details:

Subscription: sub-pes-dev-neu-001

Resource: acrimglzdevneu001 (Azure Container Registry)

Principal: User-Assigned Managed Identity manid-cos-pez-lz-dev-neu-001

Role: AcrPull (built-in)

Purpose:
Ensure the AKS federated identity scenario used for Cosign signature validation has pull permissions on the newly created ACR.

Environment: Development (PES value stream)

Risk Level: Low (standard RBAC assignment, no downtime)

Rollback Plan: Remove the AcrPull assignment from manid-cos-pez-lz-dev-neu-001 on acrimglzdevneu001 (test recovery in dev subscription).

—
Let me know if you need any additional fields or approvals added!
