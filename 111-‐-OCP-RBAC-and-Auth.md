# AIB OpenShift – Identity Provider, Authentication & RBAC Workshop

**Meeting summary | 4 November 2026**

## 1. Executive summary

The workshop focused on designing authentication and authorisation for AIB's OpenShift estate, covering management, virtualisation and workload clusters.

The discussion concentrated on three areas:

1. **Identity Provider (IdP):** Entra ID as the primary authentication provider, with ADFS potentially providing fallback authentication during an Entra outage.
2. **Privileged access:** How to comply with AIB's security standards requiring separate privileged accounts when the existing AZZ, ADM and AD group synchronisation models have limitations.
3. **Authorisation and RBAC:** How OpenShift should determine user permissions using AD security groups, LDAP group synchronisation and Kubernetes/OpenShift role bindings.

**Key outcome:** No final architecture was approved. The team agreed to investigate the existing configuration, conduct a proof of concept (PoC) and reconvene next week.

The most promising technical approach discussed was to **separate authentication from authorisation**, using OIDC for authentication and potentially LDAP/AD group synchronisation for OpenShift RBAC.

* * *

## 2. Identity Provider architecture

### Proposed authentication model

Conceptual dual-IdP model discussed in the workshop. The ADFS fallback and cross-provider identity mapping remain subject to testing and approval.

The team discussed three operational scenarios:

| Scenario | Proposed behaviour |
| --- | --- |
| Normal operation | Authenticate using Entra ID, benefiting from Conditional Access and MFA |
| Entra outage | Authenticate using ADFS as a secondary OIDC provider |
| Emergency recovery | Use OpenShift break-glass accounts to recover administrative control |

Jordan explained that the existing HLD favours Entra ID, but an alternative IdP could reduce cloud dependency and improve operational resilience.

**Important considerations:**

- Entra ID is already configured for OpenShift.
- ADFS OIDC integration still needs to be tested.
- OpenShift's identity mapping configuration must correctly associate the same person across both providers.
- Staff ID was proposed as the common identity attribute.
- The team must ensure that different IdPs do not create duplicate identities or unintended permissions.

The dual-IdP approach will require an architecture decision through the appropriate design governance forum.

## 3. Privileged access – major security concern

This was the most significant issue raised during the workshop.

AIB's current security standard requires privileged access to use accounts separate from standard user accounts.

### Current account model

| Account | Purpose | Consideration |
| --- | --- | --- |
| Standard staff account | Normal user access | Available through Entra ID |
| AZZ | Azure privileged access | Managed through CyberArk and PIM |
| ADM / APP | On-premises privileged access | Not generally synchronised to Entra ID |
| Break-glass | Emergency platform recovery | Separate recovery controls required |

### Identified problem

The proposed OpenShift security groups use the existing on-premises AD group naming and synchronisation model.

However:

- AZZ privileged accounts cannot currently be used with the proposed synchronised group membership model as assumed in the design.
- ADM accounts are not synchronised to Entra ID.
- Using standard staff accounts for cluster administration would conflict with AIB's privileged account segregation requirements.
- OpenShift RBAC provides persistent permissions unless access is changed or removed; it does not natively deliver the equivalent of Entra PIM activation.

Consequently, assigning permanent OpenShift cluster-admin permissions to standard accounts introduces both compliance and standing-privilege concerns.

### Options discussed

**Option A – AZZ accounts with cloud-only groups**

Use existing AZZ accounts with cloud-only Entra security groups for privileged access.

This may resolve the Entra-side group membership issue, but fallback authorisation through ADFS would need separate consideration.

**Option B – AD groups with LDAP synchronisation**

Maintain the relevant group memberships in on-premises AD and synchronise them into OpenShift independently of Entra ID.

This could potentially support both standard and privileged identities, provided the account identifiers and directory integration work correctly.

**Option C – Standard accounts with compensating controls**

Use standard accounts with stronger MFA and other controls, subject to explicit Security Architecture approval and any necessary standards exception.

The team acknowledged that modern MFA can provide stronger authentication assurance than password-only privileged accounts, but this does not automatically satisfy the existing AIB security standard.

**No option was formally selected.**

* * *

## 4. OpenShift authorisation and RBAC

Kareem presented an initial persona-based permissions matrix.

The intention is to map teams and responsibilities to OpenShift groups, cluster roles and namespace-level permissions.

### Initial proposed access model

| Persona | Management / virtualisation | Workload clusters |
| --- | --- | --- |
| Infrastructure engineering | Cluster Admin | No access |
| Platform engineering | View | Cluster Admin |
| Tribe leads / service owners | No routine access proposed | Namespace administration |
| Developers / support | No routine access proposed | Edit in non-production; production access subject to restrictions |
| Security | View | View; elevated ACS permissions where required |
| Other stakeholders | View as required | View as required |

This remains a draft matrix.

Several security considerations were raised:

- Production and non-production access must be segregated.
- Developers should not automatically receive production access.
- Production administration requires privileged access.
- Tribe leads and application support personnel may require different permissions.
- Read-only access should be distinguished from permissions that can modify, restart or deploy workloads.
- GitOps should be the preferred mechanism for configuration changes rather than routine interactive administration.

The team also discussed whether the term *developer* should be replaced with *support* for certain production-facing roles to avoid conflicting with existing segregation-of-duties requirements.

## 5. LDAP group synchronisation – potential solution

A significant part of the discussion explored whether OpenShift can use LDAP group synchronisation independently of its authentication provider.

The proposed model would work as follows:

    <svg viewBox="0 0 340 248" width="100%" xmlns="http://www.w3.org/2000/svg"><rect x="94" y="5" width="152" height="33" rx="6" fill="#dceafe" stroke="#94a3b8" /><text x="170" y="26" font-size="12" text-anchor="middle" fill="#172b4d">Entra ID / ADFS</text><rect x="94" y="75" width="152" height="34" rx="6" fill="#dceafe" stroke="#94a3b8" /><text x="170" y="96" font-size="12" text-anchor="middle" fill="#172b4d">OpenShift OAuth</text><rect x="94" y="154" width="152" height="35" rx="6" fill="#dcfce7" stroke="#94a3b8" /><text x="170" y="175" font-size="12" text-anchor="middle" fill="#172b4d">OpenShift RBAC</text><rect x="4" y="112" width="82" height="41" rx="6" fill="#fef0d5" stroke="#94a3b8" /><text x="45" y="129" font-size="11" text-anchor="middle" fill="#172b4d">On-prem AD</text><text x="45" y="142" font-size="10" text-anchor="middle" fill="#475569">LDAP groups</text><g stroke="currentColor" stroke-width="1.4" fill="none" opacity=".75"><path d="M170 38 V75" /><path d="M170 109 V154" /><path d="M86 133 H120 V154" /><path d="M170 189 V211" /></g><rect x="75" y="211" width="190" height="32" rx="6" fill="#e2e8f0" stroke="#94a3b8" /><text x="170" y="231" font-size="11" text-anchor="middle" fill="#172b4d">Cluster / Namespace roles</text><text x="180" y="56" font-size="9" fill="currentColor">OIDC</text><text x="6" y="170" font-size="9" fill="currentColor">Scheduled group sync</text></svg>

Conceptual separation of OIDC authentication and AD-based group synchronisation for OpenShift authorisation.

In this approach:

1. A user authenticates through Entra ID or ADFS using OIDC.
2. OpenShift associates the authenticated identity with its internal user.
3. An LDAP group synchronisation process imports AD group memberships.
4. OpenShift RBAC role bindings determine the user's effective permissions.

This could eliminate the need to include all security group memberships in the OIDC token.

### Benefits identified

- Common AD-based group management.
- Less dependency on Entra group claims for authorisation.
- Potential support for multiple identity providers.
- Reuse of an established approach believed to exist in the current OpenShift estate.

### Outstanding questions

The team must confirm:

- Whether LDAP group synchronisation can be combined with OIDC authentication in the required configuration.
- Whether staff ID or another unique identifier can consistently match the authenticated user to the synchronised directory identity.
- Whether privileged accounts from the different AD domains can be resolved.
- Whether the group synchronisation operator is installed in the lab.
- Whether the existing implementation uses scheduled LDAP synchronisation or OIDC group claims.
- What synchronisation delay exists when memberships change or access is revoked.

**Architectural consideration:** Group synchronisation is promising, but the team needs to validate identity matching and authorisation behaviour before assuming it solves the privileged access problem.

* * *

## 6. Agreed actions and owners

**Action tracker** Proposed ownership from discussion

of marked complete [Reset]

The owners above reflect the people involved or likely responsible; not every action was explicitly assigned during the meeting.

## 7. Key architectural decisions outstanding

| Decision | Status |
| --- | --- |
| Entra ID as primary IdP | Proposed / already integrated |
| ADFS as fallback IdP | Requires PoC and design approval |
| Staff ID for identity matching | Proposed; requires validation |
| LDAP synchronisation for RBAC | Promising; requires investigation |
| AZZ accounts for privileged access | Preferred alignment with current standards; integration unresolved |
| Cloud-only privileged groups | Option under consideration |
| Privileged access elevation / JIT | Unresolved |
| Final OpenShift persona matrix | Draft |

## 8. Next steps

A follow-up workshop is expected next week, once the team has investigated the existing OIDC integration and completed initial testing.

The immediate priority is to determine whether **OIDC authentication can operate independently of LDAP-based group authorisation**, while still meeting AIB's privileged access requirements.

### My assessment – Identity Architecture

There are three issues I would prioritise before progressing the design.

**1. Establish a single authoritative identity mapping strategy.** Staff ID may work for standard users, but AZZ and ADM accounts must be tested separately. A shared identifier must not accidentally merge standard and privileged identities into the same effective OpenShift permissions.

**2. Avoid permanent cluster-admin access.** Even if LDAP group synchronisation works, it does not resolve standing privilege. A time-bound group membership or an approved privileged access workflow should be considered, with clear revocation and synchronisation SLAs.

**3. Validate the entire fallback authentication chain.** ADFS availability alone is insufficient. The design must demonstrate that CyberArk access, privileged account authentication, group resolution, network connectivity and OpenShift RBAC all continue to function during an Entra outage.

**Overall conclusion:** The architecture is technically feasible in principle, but the critical design challenge is not simply integrating two identity providers. It is ensuring consistent, secure and compliant privileged authorisation across both authentication paths without introducing duplicate identities or persistent excessive permissions.

