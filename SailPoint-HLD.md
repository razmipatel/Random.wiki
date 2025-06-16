# High-Level Design (HLD): Integration of iRequest, SailPoint, and CyberArk

---

## 1. Solution Design Summary

This High-Level Design outlines the architecture and integration between **iRequest**, **SailPoint**, and **CyberArk** to automate the full lifecycle of privileged identities and ensure robust access controls for both personal and non-personal accounts.

The objective is to eliminate manual provisioning and lifecycle processes by leveraging APIs and automation, while ensuring compliance, auditability, and alignment with AIB's Identity Governance and Privileged Access Management strategy.

> _This design focuses on enhancing the PUR (Privileged User Request) form and related workflows._

---

## 2. Solution Overview

The integrated solution will deliver:

- Automated request-to-fulfilment capabilities across iRequest, SailPoint, and CyberArk
- Auditable approval workflows (multi-stage capable) via iRequest
- REST API-based integration for seamless fulfilment of provisioning
- CyberArk integration for privileged account safekeeping and management
- Real-time updates and state tracking across identity repositories
- Lifecycle event visibility (Joiner/Mover/Leaver) across all privileged accounts

### Scope
- Infrastructure privileged access (non-Tier 2)
- B2B and standard user lifecycle for privileged groups (AZZ, ADM, etc.)
- Centralised logging of all actions via iRequest and SailPoint
- Integration domains: PRD, TST, ADC, TEST, Dealers

### Out of Scope
- DR environment
- Tier 2 privileged access

---

## 3. Architecture Diagram

> _Add a component diagram here illustrating data flow between:_
> - Users
> - iRequest
> - SailPoint
> - CyberArk
> - Target Systems (e.g. AD, Azure AD)

---

## 4. Business Requirements (BR)

- **BR01**: Standardise privileged access request handling
- **BR02**: Support flexible approval workflows (single/multi-stage)
- **BR03**: Tag privileged assets and entitlements appropriately
- **BR04**: Provide comprehensive audit logs and ownership tracking
- **BR05**: Centralise user request logs for privileged access
- **BR06**: Ensure security-aligned onboarding to PAM systems

---

## 5. Technical Requirements (TR)

- **TR01**: Bi-directional integration between ITSM (iRequest) and IGA (SailPoint)
- **TR02**: PAM integration for provisioning, attestation, and decommissioning (CyberArk)
- **TR03**: Support provisioning across all target systems
- **TR04**: Custom connectors for non-standard environments
- **TR05**: Secure, standards-based API integration

---

## 6. Functional Requirements (FR)

- **FR01**: Support privileged account request workflows via iRequest
- **FR02**: Automate provisioning of privileged accounts via SailPoint and CyberArk
- **FR03**: Provide consistent and policy-based privilege decisions
- **FR04**: Entitlement mapping and enforcement
- **FR05**: Real-time attestation and removal logic

---

## 7. Non-Functional Requirements (NFR)

- **NFR01**: System availability (99.9%)
- **NFR02**: Data protection and encryption at rest and in transit
- **NFR03**: Response time for requests (<5s SLA)
- **NFR04**: Compliance with internal IT Security Standards

---

## 8. Integration Scenario (Example)

1. User raises request in iRequest (e.g. domain admin access)
2. iRequest routes to appropriate approvers
3. Upon approval, iRequest triggers a SailPoint API workflow
4. SailPoint provisions access to the target system and notifies CyberArk
5. CyberArk finalises provisioning, sets vault and safe access controls

---

## 9. Dependencies & Risks

- **DEP01**: CyberArk SCIM capability is confirmed and available
- **DEP02**: All stakeholder teams (SailPoint, iRequest, CyberArk) are engaged
- **DEP03**: Risk of out-of-band account creation processes

---

## 10. Assumptions

- All requests will use the updated PUR form
- Existing manual processes will be decommissioned post-deployment
- iRequest remains the system of record for audit
- All privileged groups will be managed under PIM

---

## Next Steps

- Finalise LLD per environment and user type
- Develop integration scripts/connectors
- Validate request and fulfilment logic in UAT
- Define rollback and exception processes
