# SailPoint – Entra ID Integration via iRequest

## Low-Level Design (LLD)

* * *

## 1. Introduction

### 1.1 Purpose

This Low-Level Design (LLD) describes the implementation of the SailPoint IdentityIQ (IIQ) integration with Microsoft Entra ID using iRequest (BMC Remedy) as the request and approval front-end.

It details:

- Entra ID connector configuration in SailPoint
- Entra ID app registrations and Graph permissions
- Secret management in CyberArk
- SailPoint application and identity configuration (including plugin-specific details)
- REST APIs exposed by the SailPoint EntraID User & Group Management plugin
- iRequest → SailPoint integration
- Oracle entitlement catalogue for form lookups
- Quarterly access review and certification design

The design is aligned with the approved HLD and requirements for SailPoint–Entra ID integration via iRequest and the EntraID User and Group Management Plugin.

### 1.2 Scope

In scope:

- B2B guest identity lifecycle in Entra ID (create, update, delete) via SailPoint.
- PIM-based Azure RBAC group access for standard, privileged (AZZ) and B2B users.
- Entra ID built-in role management (PIM-eligible assignments). <button class="ms-1 flex h-[25px] text-[10px] leading-[13px] rounded-xl corner-superellipse/1.1 items-center justify-center gap-1 px-2 relative text-token-text-secondary! hover:text-token-text-primary! hover:bg-token-bg-secondary dark:bg-token-main-surface-secondary dark:hover:bg-token-bg-secondary bg-[#f4f4f4] "><svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-[16px] w-[16px] object-contain text-token-text-primary! flex-none icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M11.2598 2.25191C11.8396 2.25191 12.2381 2.24808 12.6201 2.33981L12.8594 2.40719C13.0957 2.48399 13.3228 2.5886 13.5352 2.71871L13.6582 2.79879C13.9416 2.99641 14.1998 3.25938 14.5586 3.61813L15.5488 4.60836L15.833 4.89449C16.0955 5.16136 16.2943 5.38072 16.4482 5.6318L16.5703 5.84957C16.6829 6.07074 16.7691 6.30495 16.8271 6.54684L16.8574 6.69137C16.918 7.0314 16.915 7.39998 16.915 7.90719V13.0839C16.915 13.7728 16.9157 14.3301 16.8789 14.7802C16.8461 15.1808 16.781 15.5417 16.6367 15.8779L16.5703 16.0205C16.3049 16.5413 15.9008 16.9772 15.4053 17.2812L15.1865 17.4033C14.8099 17.5951 14.4041 17.6745 13.9463 17.7119C13.4961 17.7487 12.9391 17.749 12.25 17.749H7.75C7.06092 17.749 6.50395 17.7487 6.05371 17.7119C5.65317 17.6791 5.29227 17.6148 4.95606 17.4707L4.81348 17.4033C4.29235 17.1378 3.85586 16.7341 3.55176 16.2382L3.42969 16.0205C3.23787 15.6439 3.15854 15.2379 3.12109 14.7802C3.08432 14.3301 3.08496 13.7728 3.08496 13.0839V6.91695C3.08496 6.228 3.08433 5.67086 3.12109 5.22066C3.1585 4.76296 3.23797 4.35698 3.42969 3.98043C3.73311 3.38494 4.218 2.90008 4.81348 2.59664C5.19009 2.40484 5.59593 2.32546 6.05371 2.28805C6.50395 2.25126 7.06091 2.25191 7.75 2.25191H11.2598ZM7.75 3.58199C7.03896 3.58199 6.54563 3.58288 6.16211 3.61422C5.78642 3.64492 5.575 3.70168 5.41699 3.78219C5.0718 3.95811 4.79114 4.23874 4.61524 4.58395C4.53479 4.74193 4.47795 4.95354 4.44727 5.32906C4.41595 5.71254 4.41504 6.20609 4.41504 6.91695V13.0839C4.41504 13.7947 4.41594 14.2884 4.44727 14.6718C4.47798 15.0472 4.53477 15.259 4.61524 15.417L4.68555 15.5429C4.86186 15.8304 5.11487 16.0648 5.41699 16.2187L5.54688 16.2744C5.69065 16.3258 5.88016 16.3636 6.16211 16.3867C6.54563 16.418 7.03898 16.4189 7.75 16.4189H12.25C12.961 16.4189 13.4544 16.418 13.8379 16.3867C14.2135 16.356 14.425 16.2992 14.583 16.2187L14.709 16.1474C14.9963 15.9712 15.2308 15.7189 15.3848 15.417L15.4414 15.2861C15.4927 15.1425 15.5297 14.953 15.5527 14.6718C15.5841 14.2884 15.585 13.7947 15.585 13.0839V8.55758L13.3506 8.30953C12.2572 8.18804 11.3976 7.31827 11.2881 6.22359L11.0234 3.58199H7.75ZM12.6113 6.09176C12.6584 6.56193 13.0275 6.93498 13.4971 6.98727L15.5762 7.21871C15.5727 7.13752 15.5686 7.07109 15.5615 7.01266L15.5342 6.85738C15.5005 6.7171 15.4501 6.58135 15.3848 6.45309L15.3145 6.32711C15.2625 6.24233 15.1995 6.16135 15.0928 6.04488L14.6084 5.54879L13.6182 4.55856C13.2769 4.21733 13.1049 4.04904 12.9688 3.94234L12.8398 3.8525C12.7167 3.77705 12.5853 3.71637 12.4482 3.67184L12.3672 3.6484L12.6113 6.09176Z"></path></svg><p class="not-prose mt-0! mb-0! flex-auto truncate">HLD Appendix - SailPoint and En…</p></button>
- M365/Compliance roles exposed via Entra/role groups, where technically feasible.
- iRequest integration via custom SailPoint REST APIs.
- Quarterly attestation for:

    - B2B identities
    - Azure RBAC cloud-only groups (AZZ-RBAC)
    - Entra PIM roles
    - M365 role groups

Out of scope:

- Creation of privileged AZZ accounts and CyberArk account onboarding. <button class="ms-1 flex h-[25px] text-[10px] leading-[13px] rounded-xl corner-superellipse/1.1 items-center justify-center gap-1 px-2 relative text-token-text-secondary! hover:text-token-text-primary! hover:bg-token-bg-secondary dark:bg-token-main-surface-secondary dark:hover:bg-token-bg-secondary bg-[#f4f4f4] "><svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-[16px] w-[16px] object-contain text-token-text-primary! flex-none icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M11.2598 2.25191C11.8396 2.25191 12.2381 2.24808 12.6201 2.33981L12.8594 2.40719C13.0957 2.48399 13.3228 2.5886 13.5352 2.71871L13.6582 2.79879C13.9416 2.99641 14.1998 3.25938 14.5586 3.61813L15.5488 4.60836L15.833 4.89449C16.0955 5.16136 16.2943 5.38072 16.4482 5.6318L16.5703 5.84957C16.6829 6.07074 16.7691 6.30495 16.8271 6.54684L16.8574 6.69137C16.918 7.0314 16.915 7.39998 16.915 7.90719V13.0839C16.915 13.7728 16.9157 14.3301 16.8789 14.7802C16.8461 15.1808 16.781 15.5417 16.6367 15.8779L16.5703 16.0205C16.3049 16.5413 15.9008 16.9772 15.4053 17.2812L15.1865 17.4033C14.8099 17.5951 14.4041 17.6745 13.9463 17.7119C13.4961 17.7487 12.9391 17.749 12.25 17.749H7.75C7.06092 17.749 6.50395 17.7487 6.05371 17.7119C5.65317 17.6791 5.29227 17.6148 4.95606 17.4707L4.81348 17.4033C4.29235 17.1378 3.85586 16.7341 3.55176 16.2382L3.42969 16.0205C3.23787 15.6439 3.15854 15.2379 3.12109 14.7802C3.08432 14.3301 3.08496 13.7728 3.08496 13.0839V6.91695C3.08496 6.228 3.08433 5.67086 3.12109 5.22066C3.1585 4.76296 3.23797 4.35698 3.42969 3.98043C3.73311 3.38494 4.218 2.90008 4.81348 2.59664C5.19009 2.40484 5.59593 2.32546 6.05371 2.28805C6.50395 2.25126 7.06091 2.25191 7.75 2.25191H11.2598ZM7.75 3.58199C7.03896 3.58199 6.54563 3.58288 6.16211 3.61422C5.78642 3.64492 5.575 3.70168 5.41699 3.78219C5.0718 3.95811 4.79114 4.23874 4.61524 4.58395C4.53479 4.74193 4.47795 4.95354 4.44727 5.32906C4.41595 5.71254 4.41504 6.20609 4.41504 6.91695V13.0839C4.41504 13.7947 4.41594 14.2884 4.44727 14.6718C4.47798 15.0472 4.53477 15.259 4.61524 15.417L4.68555 15.5429C4.86186 15.8304 5.11487 16.0648 5.41699 16.2187L5.54688 16.2744C5.69065 16.3258 5.88016 16.3636 6.16211 16.3867C6.54563 16.418 7.03898 16.4189 7.75 16.4189H12.25C12.961 16.4189 13.4544 16.418 13.8379 16.3867C14.2135 16.356 14.425 16.2992 14.583 16.2187L14.709 16.1474C14.9963 15.9712 15.2308 15.7189 15.3848 15.417L15.4414 15.2861C15.4927 15.1425 15.5297 14.953 15.5527 14.6718C15.5841 14.2884 15.585 13.7947 15.585 13.0839V8.55758L13.3506 8.30953C12.2572 8.18804 11.3976 7.31827 11.2881 6.22359L11.0234 3.58199H7.75ZM12.6113 6.09176C12.6584 6.56193 13.0275 6.93498 13.4971 6.98727L15.5762 7.21871C15.5727 7.13752 15.5686 7.07109 15.5615 7.01266L15.5342 6.85738C15.5005 6.7171 15.4501 6.58135 15.3848 6.45309L15.3145 6.32711C15.2625 6.24233 15.1995 6.16135 15.0928 6.04488L14.6084 5.54879L13.6182 4.55856C13.2769 4.21733 13.1049 4.04904 12.9688 3.94234L12.8398 3.8525C12.7167 3.77705 12.5853 3.71637 12.4482 3.67184L12.3672 3.6484L12.6113 6.09176Z"></path></svg><p class="not-prose mt-0! mb-0! flex-auto truncate">HLD Appendix - SailPoint and En…</p></button>
- Non-Entra workloads not explicitly listed in the HLD.

### 1.3 Reference Documents

- **HLD** – *HLD Appendix – SailPoint and Entra ID Integration via iRequest* <button class="ms-1 flex h-[25px] text-[10px] leading-[13px] rounded-xl corner-superellipse/1.1 items-center justify-center gap-1 px-2 relative text-token-text-secondary! hover:text-token-text-primary! hover:bg-token-bg-secondary dark:bg-token-main-surface-secondary dark:hover:bg-token-bg-secondary bg-[#f4f4f4] "><svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-[16px] w-[16px] object-contain text-token-text-primary! flex-none icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M11.2598 2.25191C11.8396 2.25191 12.2381 2.24808 12.6201 2.33981L12.8594 2.40719C13.0957 2.48399 13.3228 2.5886 13.5352 2.71871L13.6582 2.79879C13.9416 2.99641 14.1998 3.25938 14.5586 3.61813L15.5488 4.60836L15.833 4.89449C16.0955 5.16136 16.2943 5.38072 16.4482 5.6318L16.5703 5.84957C16.6829 6.07074 16.7691 6.30495 16.8271 6.54684L16.8574 6.69137C16.918 7.0314 16.915 7.39998 16.915 7.90719V13.0839C16.915 13.7728 16.9157 14.3301 16.8789 14.7802C16.8461 15.1808 16.781 15.5417 16.6367 15.8779L16.5703 16.0205C16.3049 16.5413 15.9008 16.9772 15.4053 17.2812L15.1865 17.4033C14.8099 17.5951 14.4041 17.6745 13.9463 17.7119C13.4961 17.7487 12.9391 17.749 12.25 17.749H7.75C7.06092 17.749 6.50395 17.7487 6.05371 17.7119C5.65317 17.6791 5.29227 17.6148 4.95606 17.4707L4.81348 17.4033C4.29235 17.1378 3.85586 16.7341 3.55176 16.2382L3.42969 16.0205C3.23787 15.6439 3.15854 15.2379 3.12109 14.7802C3.08432 14.3301 3.08496 13.7728 3.08496 13.0839V6.91695C3.08496 6.228 3.08433 5.67086 3.12109 5.22066C3.1585 4.76296 3.23797 4.35698 3.42969 3.98043C3.73311 3.38494 4.218 2.90008 4.81348 2.59664C5.19009 2.40484 5.59593 2.32546 6.05371 2.28805C6.50395 2.25126 7.06091 2.25191 7.75 2.25191H11.2598ZM7.75 3.58199C7.03896 3.58199 6.54563 3.58288 6.16211 3.61422C5.78642 3.64492 5.575 3.70168 5.41699 3.78219C5.0718 3.95811 4.79114 4.23874 4.61524 4.58395C4.53479 4.74193 4.47795 4.95354 4.44727 5.32906C4.41595 5.71254 4.41504 6.20609 4.41504 6.91695V13.0839C4.41504 13.7947 4.41594 14.2884 4.44727 14.6718C4.47798 15.0472 4.53477 15.259 4.61524 15.417L4.68555 15.5429C4.86186 15.8304 5.11487 16.0648 5.41699 16.2187L5.54688 16.2744C5.69065 16.3258 5.88016 16.3636 6.16211 16.3867C6.54563 16.418 7.03898 16.4189 7.75 16.4189H12.25C12.961 16.4189 13.4544 16.418 13.8379 16.3867C14.2135 16.356 14.425 16.2992 14.583 16.2187L14.709 16.1474C14.9963 15.9712 15.2308 15.7189 15.3848 15.417L15.4414 15.2861C15.4927 15.1425 15.5297 14.953 15.5527 14.6718C15.5841 14.2884 15.585 13.7947 15.585 13.0839V8.55758L13.3506 8.30953C12.2572 8.18804 11.3976 7.31827 11.2881 6.22359L11.0234 3.58199H7.75ZM12.6113 6.09176C12.6584 6.56193 13.0275 6.93498 13.4971 6.98727L15.5762 7.21871C15.5727 7.13752 15.5686 7.07109 15.5615 7.01266L15.5342 6.85738C15.5005 6.7171 15.4501 6.58135 15.3848 6.45309L15.3145 6.32711C15.2625 6.24233 15.1995 6.16135 15.0928 6.04488L14.6084 5.54879L13.6182 4.55856C13.2769 4.21733 13.1049 4.04904 12.9688 3.94234L12.8398 3.8525C12.7167 3.77705 12.5853 3.71637 12.4482 3.67184L12.3672 3.6484L12.6113 6.09176Z"></path></svg><p class="not-prose mt-0! mb-0! flex-auto truncate">HLD Appendix - SailPoint and En…</p></button>
- **Requirements** – *Requirements – SailPoint Entra ID iRequest Form Development* <button class="ms-1 flex h-[25px] text-[10px] leading-[13px] rounded-xl corner-superellipse/1.1 items-center justify-center gap-1 px-2 relative text-token-text-secondary! hover:text-token-text-primary! hover:bg-token-bg-secondary dark:bg-token-main-surface-secondary dark:hover:bg-token-bg-secondary bg-[#f4f4f4] "><svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-[16px] w-[16px] object-contain text-token-text-primary! flex-none icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M11.2598 2.25191C11.8396 2.25191 12.2381 2.24808 12.6201 2.33981L12.8594 2.40719C13.0957 2.48399 13.3228 2.5886 13.5352 2.71871L13.6582 2.79879C13.9416 2.99641 14.1998 3.25938 14.5586 3.61813L15.5488 4.60836L15.833 4.89449C16.0955 5.16136 16.2943 5.38072 16.4482 5.6318L16.5703 5.84957C16.6829 6.07074 16.7691 6.30495 16.8271 6.54684L16.8574 6.69137C16.918 7.0314 16.915 7.39998 16.915 7.90719V13.0839C16.915 13.7728 16.9157 14.3301 16.8789 14.7802C16.8461 15.1808 16.781 15.5417 16.6367 15.8779L16.5703 16.0205C16.3049 16.5413 15.9008 16.9772 15.4053 17.2812L15.1865 17.4033C14.8099 17.5951 14.4041 17.6745 13.9463 17.7119C13.4961 17.7487 12.9391 17.749 12.25 17.749H7.75C7.06092 17.749 6.50395 17.7487 6.05371 17.7119C5.65317 17.6791 5.29227 17.6148 4.95606 17.4707L4.81348 17.4033C4.29235 17.1378 3.85586 16.7341 3.55176 16.2382L3.42969 16.0205C3.23787 15.6439 3.15854 15.2379 3.12109 14.7802C3.08432 14.3301 3.08496 13.7728 3.08496 13.0839V6.91695C3.08496 6.228 3.08433 5.67086 3.12109 5.22066C3.1585 4.76296 3.23797 4.35698 3.42969 3.98043C3.73311 3.38494 4.218 2.90008 4.81348 2.59664C5.19009 2.40484 5.59593 2.32546 6.05371 2.28805C6.50395 2.25126 7.06091 2.25191 7.75 2.25191H11.2598ZM7.75 3.58199C7.03896 3.58199 6.54563 3.58288 6.16211 3.61422C5.78642 3.64492 5.575 3.70168 5.41699 3.78219C5.0718 3.95811 4.79114 4.23874 4.61524 4.58395C4.53479 4.74193 4.47795 4.95354 4.44727 5.32906C4.41595 5.71254 4.41504 6.20609 4.41504 6.91695V13.0839C4.41504 13.7947 4.41594 14.2884 4.44727 14.6718C4.47798 15.0472 4.53477 15.259 4.61524 15.417L4.68555 15.5429C4.86186 15.8304 5.11487 16.0648 5.41699 16.2187L5.54688 16.2744C5.69065 16.3258 5.88016 16.3636 6.16211 16.3867C6.54563 16.418 7.03898 16.4189 7.75 16.4189H12.25C12.961 16.4189 13.4544 16.418 13.8379 16.3867C14.2135 16.356 14.425 16.2992 14.583 16.2187L14.709 16.1474C14.9963 15.9712 15.2308 15.7189 15.3848 15.417L15.4414 15.2861C15.4927 15.1425 15.5297 14.953 15.5527 14.6718C15.5841 14.2884 15.585 13.7947 15.585 13.0839V8.55758L13.3506 8.30953C12.2572 8.18804 11.3976 7.31827 11.2881 6.22359L11.0234 3.58199H7.75ZM12.6113 6.09176C12.6584 6.56193 13.0275 6.93498 13.4971 6.98727L15.5762 7.21871C15.5727 7.13752 15.5686 7.07109 15.5615 7.01266L15.5342 6.85738C15.5005 6.7171 15.4501 6.58135 15.3848 6.45309L15.3145 6.32711C15.2625 6.24233 15.1995 6.16135 15.0928 6.04488L14.6084 5.54879L13.6182 4.55856C13.2769 4.21733 13.1049 4.04904 12.9688 3.94234L12.8398 3.8525C12.7167 3.77705 12.5853 3.71637 12.4482 3.67184L12.3672 3.6484L12.6113 6.09176Z"></path></svg><p class="not-prose mt-0! mb-0! flex-auto truncate">Requirements - SailPoint Entra …</p></button>
- **Plugin Design** – *IdentityIQ–EntraID User and Group Management Plugin Design Document*

* * *

## 2. Solution Overview

The solution automates:

- B2B user creation/deletion and lifecycle management in Entra ID via SailPoint.
- Azure RBAC cloud-only group access (AZZ-RBAC) using PIM eligibility for staff, AZZ and B2B accounts.
- Entra built-in roles and M365 role assignments via updated PUR forms.
- Quarterly access reviews for B2B, groups and roles.

Key components:

- **iRequest (BMC Remedy)** – Access request & approval engine (TPAA, AELZ, PUR forms).
- **SailPoint IdentityIQ** – Identity governance platform, hosting:

    - Entra ID application & connector
    - EntraID User & Group Management plugin (custom REST APIs)
    - IIQ rules for PowerShell-based PIM group operations
- **Microsoft Entra ID** – Identity platform and Graph API endpoint.
- **CyberArk** – Secret storage for connector/service principal credentials.
- **Oracle DB** – Entitlement catalogue for iRequest form lookups.

* * *

## 3. Technical Architecture

### 3.1 Logical Components

- **iRequest (TPAA / AELZ / PUR)**

    - Captures business requests for:

        - B2B onboarding/leavers (TPAA)
        - Non-privileged AZZ-RBAC access (AELZ)
        - Privileged AZZ-RBAC, Entra built-in roles & M365 roles (PUR)
- **API Broker (e.g. Jitterbit / iPaaS)**

    - Handles REST calls from iRequest to SailPoint.
    - Implements routing, transformation and error handling.
- **SailPoint IdentityIQ**

    - Hosts Entra ID application and connector.
    - Hosts EntraID User & Group Management plugin with REST endpoints.
    - Executes provisioning via connector/PowerShell.
    - Manages campaigns and attestation.
- **Microsoft Entra ID**

    - Single Azure tenant used by ELZ and Entra identity.
    - Exposed via Graph API for user, group, role and PIM operations.
- **CyberArk**

    - Safes for connector and PowerShell client credentials.
- **Oracle Entitlement DB**

    - Stores flattened entitlement catalogues for iRequest dropdowns.

### 3.2 High-Level Data Flow

See Section 11 for detailed flow descriptions and diagram guidance.

* * *

## 4. Entra ID Connector & App Registrations

### 4.1 Entra ID Connector in SailPoint

- **Application Name**: `EntraID-Prod` (pattern `EntraID-<Env>`).
- **Connector type**: SailPoint Entra ID connector (successor to legacy Azure AD connector).
- **Tenant**: AIB production Entra tenant.
- **Authentication**: OAuth2 client credentials via Entra app registration (Section 4.2).
- **Usage**:

    - Aggregation of users, groups and built-in roles (native support).
    - Provisioning of B2B guest users (invite), group membership and role assignments where supported.

#### 4.1.1 Aggregation

- **Full aggregation** – Daily load of:

    - All users (`userType = Member` and `Guest`).
    - All relevant groups (incl. `AZZ-RBAC-*` patterns).
    - All Entra built-in roles.
- **Incremental aggregation** – Intra-day deltas using connector delta support (where available).

#### 4.1.2 Connector Limitations (handled via PowerShell)

- Built-in role aggregation is supported natively; M365 role groups and PIM group eligibility are not.
- PowerShell is retained for: <button class="ms-1 flex h-[25px] text-[10px] leading-[13px] rounded-xl corner-superellipse/1.1 items-center justify-center gap-1 px-2 relative text-token-text-secondary! hover:text-token-text-primary! hover:bg-token-bg-secondary dark:bg-token-main-surface-secondary dark:hover:bg-token-bg-secondary bg-[#f4f4f4] "><svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-[16px] w-[16px] object-contain text-token-text-primary! flex-none icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M11.2598 2.25191C11.8396 2.25191 12.2381 2.24808 12.6201 2.33981L12.8594 2.40719C13.0957 2.48399 13.3228 2.5886 13.5352 2.71871L13.6582 2.79879C13.9416 2.99641 14.1998 3.25938 14.5586 3.61813L15.5488 4.60836L15.833 4.89449C16.0955 5.16136 16.2943 5.38072 16.4482 5.6318L16.5703 5.84957C16.6829 6.07074 16.7691 6.30495 16.8271 6.54684L16.8574 6.69137C16.918 7.0314 16.915 7.39998 16.915 7.90719V13.0839C16.915 13.7728 16.9157 14.3301 16.8789 14.7802C16.8461 15.1808 16.781 15.5417 16.6367 15.8779L16.5703 16.0205C16.3049 16.5413 15.9008 16.9772 15.4053 17.2812L15.1865 17.4033C14.8099 17.5951 14.4041 17.6745 13.9463 17.7119C13.4961 17.7487 12.9391 17.749 12.25 17.749H7.75C7.06092 17.749 6.50395 17.7487 6.05371 17.7119C5.65317 17.6791 5.29227 17.6148 4.95606 17.4707L4.81348 17.4033C4.29235 17.1378 3.85586 16.7341 3.55176 16.2382L3.42969 16.0205C3.23787 15.6439 3.15854 15.2379 3.12109 14.7802C3.08432 14.3301 3.08496 13.7728 3.08496 13.0839V6.91695C3.08496 6.228 3.08433 5.67086 3.12109 5.22066C3.1585 4.76296 3.23797 4.35698 3.42969 3.98043C3.73311 3.38494 4.218 2.90008 4.81348 2.59664C5.19009 2.40484 5.59593 2.32546 6.05371 2.28805C6.50395 2.25126 7.06091 2.25191 7.75 2.25191H11.2598ZM7.75 3.58199C7.03896 3.58199 6.54563 3.58288 6.16211 3.61422C5.78642 3.64492 5.575 3.70168 5.41699 3.78219C5.0718 3.95811 4.79114 4.23874 4.61524 4.58395C4.53479 4.74193 4.47795 4.95354 4.44727 5.32906C4.41595 5.71254 4.41504 6.20609 4.41504 6.91695V13.0839C4.41504 13.7947 4.41594 14.2884 4.44727 14.6718C4.47798 15.0472 4.53477 15.259 4.61524 15.417L4.68555 15.5429C4.86186 15.8304 5.11487 16.0648 5.41699 16.2187L5.54688 16.2744C5.69065 16.3258 5.88016 16.3636 6.16211 16.3867C6.54563 16.418 7.03898 16.4189 7.75 16.4189H12.25C12.961 16.4189 13.4544 16.418 13.8379 16.3867C14.2135 16.356 14.425 16.2992 14.583 16.2187L14.709 16.1474C14.9963 15.9712 15.2308 15.7189 15.3848 15.417L15.4414 15.2861C15.4927 15.1425 15.5297 14.953 15.5527 14.6718C15.5841 14.2884 15.585 13.7947 15.585 13.0839V8.55758L13.3506 8.30953C12.2572 8.18804 11.3976 7.31827 11.2881 6.22359L11.0234 3.58199H7.75ZM12.6113 6.09176C12.6584 6.56193 13.0275 6.93498 13.4971 6.98727L15.5762 7.21871C15.5727 7.13752 15.5686 7.07109 15.5615 7.01266L15.5342 6.85738C15.5005 6.7171 15.4501 6.58135 15.3848 6.45309L15.3145 6.32711C15.2625 6.24233 15.1995 6.16135 15.0928 6.04488L14.6084 5.54879L13.6182 4.55856C13.2769 4.21733 13.1049 4.04904 12.9688 3.94234L12.8398 3.8525C12.7167 3.77705 12.5853 3.71637 12.4482 3.67184L12.3672 3.6484L12.6113 6.09176Z"></path></svg><p class="not-prose mt-0! mb-0! flex-auto truncate">HLD Appendix - SailPoint and En…</p></button>

    - Aggregating M365 compliance/admin role groups.
    - Managing PIM-eligible membership for Entra groups.

### 4.2 Entra ID App Registration – Connector

A dedicated Service Principal is used for the EntraID connector.

- **Example Name**: `spn-sailpoint-entra-connector-prod`.
- **Audience**: Single-tenant (AIB).
- **Auth**: Client credentials (client ID + secret).

**Graph Application Permissions** (minimum):

- `User.Read.All`, `User.Invite.All` – B2B invites & user read.
- `Group.Read.All`, `Group.ReadWrite.All` – group management.
- `Directory.Read.All`, `Directory.ReadWrite.All` – directory objects and role assignment where needed.
- `RoleManagement.Read.Directory`, `RoleManagement.ReadWrite.Directory` – PIM/built-in role assignments.

### 4.3 Entra ID App Registration – PIM PowerShell Client

For Fire-and-Forget PIM group operations, a separate client is used by the PowerShell rules.

Required Graph permissions:

- `Group.ReadWrite.All`
- `GroupMember.ReadWrite.All`
- `PrivilegedEligibilitySchedule.Read.AzureADGroup`
- `PrivilegedEligibilitySchedule.ReadWrite.AzureADGroup`
- `PrivilegedEligibilitySchedule.Remove.AzureADGroup`
- `User.Read`

### 4.4 CyberArk Secret Management

- Connector and PowerShell client secrets are stored in dedicated CyberArk safes (e.g. `SAFE_SailPoint_Entra_Connector_Prod`).
- SailPoint retrieves credentials at runtime via CyberArk integration:

    - IdentityIQ/IQService uses SPAdmin or application identity to call CyberArk.
    - Secrets are not stored in clear text in IIQ configuration, XML or rules.

* * *

## 5. SailPoint IdentityIQ Configuration

### 5.1 EntraID Application – Account Schema

The EntraID application in IIQ is configured with extended account schema attributes to support PIM roles.

| Attribute | Description | Multi-valued | Entitlement | Managed | Schema Object Type |
| --- | --- | --- | --- | --- | --- |
| `azureEligibleRoles` | List of Azure Eligible Roles | Yes | Yes | Yes | `azureEligibleRole` |
| `azureActiveRoles` | List of Azure Active Roles | Yes | Yes | Yes | `azureActiveRole` |
| `azureADEligibleRoles` | List of Entra ID Eligible Roles | Yes | Yes | Yes | `azureADEligibleRole` |
| `azureADActiveRoles` | List of Entra ID Active Roles | Yes | Yes | Yes | `azureADActiveRole` |

These attributes support:

- Representation of PIM-eligible and active role assignments in the identity warehouse.
- Inclusion of these roles in quarterly access reviews.

### 5.2 Provisioning Policies

#### 5.2.1 Create Account – B2B Guest

The EntraID application’s **Create Account** provisioning policy includes the following Guest User B2B attributes:

| Policy Attribute Display Name | Attribute Name | Form Section | Type |
| --- | --- | --- | --- |
| `con_prov_policy_azure_ad_invitedUserEmailAddress` | `invitedUserEmailAddress` | Guest User B2B | string |
| `con_prov_policy_azure_ad_inviteRedirectUrl` | `inviteRedirectUrl` | Guest User B2B | string |
| `con_prov_policy_azure_ad_displayName` | `invitedUserDisplayName` | Guest User B2B | string |
| `con_prov_policy_azure_ad_sendInvitationMessage` | `sendInvitationMessage` | Guest User B2B | boolean |
| `con_prov_policy_azure_ad_usageLocation` | `invitedUserUsageLocation` | Guest User B2B | string |

These are populated from the plugin `createB2BUser` API payload and drive the Graph invitation.

#### 5.2.2 Delete Account – B2B Guest

The **Delete Account** policy uses: <button class="ms-1 flex h-[25px] text-[10px] leading-[13px] rounded-xl corner-superellipse/1.1 items-center justify-center gap-1 px-2 relative text-token-text-secondary! hover:text-token-text-primary! hover:bg-token-bg-secondary dark:bg-token-main-surface-secondary dark:hover:bg-token-bg-secondary bg-[#f4f4f4] "><svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-[16px] w-[16px] object-contain text-token-text-primary! flex-none icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M11.2598 2.25191C11.8396 2.25191 12.2381 2.24808 12.6201 2.33981L12.8594 2.40719C13.0957 2.48399 13.3228 2.5886 13.5352 2.71871L13.6582 2.79879C13.9416 2.99641 14.1998 3.25938 14.5586 3.61813L15.5488 4.60836L15.833 4.89449C16.0955 5.16136 16.2943 5.38072 16.4482 5.6318L16.5703 5.84957C16.6829 6.07074 16.7691 6.30495 16.8271 6.54684L16.8574 6.69137C16.918 7.0314 16.915 7.39998 16.915 7.90719V13.0839C16.915 13.7728 16.9157 14.3301 16.8789 14.7802C16.8461 15.1808 16.781 15.5417 16.6367 15.8779L16.5703 16.0205C16.3049 16.5413 15.9008 16.9772 15.4053 17.2812L15.1865 17.4033C14.8099 17.5951 14.4041 17.6745 13.9463 17.7119C13.4961 17.7487 12.9391 17.749 12.25 17.749H7.75C7.06092 17.749 6.50395 17.7487 6.05371 17.7119C5.65317 17.6791 5.29227 17.6148 4.95606 17.4707L4.81348 17.4033C4.29235 17.1378 3.85586 16.7341 3.55176 16.2382L3.42969 16.0205C3.23787 15.6439 3.15854 15.2379 3.12109 14.7802C3.08432 14.3301 3.08496 13.7728 3.08496 13.0839V6.91695C3.08496 6.228 3.08433 5.67086 3.12109 5.22066C3.1585 4.76296 3.23797 4.35698 3.42969 3.98043C3.73311 3.38494 4.218 2.90008 4.81348 2.59664C5.19009 2.40484 5.59593 2.32546 6.05371 2.28805C6.50395 2.25126 7.06091 2.25191 7.75 2.25191H11.2598ZM7.75 3.58199C7.03896 3.58199 6.54563 3.58288 6.16211 3.61422C5.78642 3.64492 5.575 3.70168 5.41699 3.78219C5.0718 3.95811 4.79114 4.23874 4.61524 4.58395C4.53479 4.74193 4.47795 4.95354 4.44727 5.32906C4.41595 5.71254 4.41504 6.20609 4.41504 6.91695V13.0839C4.41504 13.7947 4.41594 14.2884 4.44727 14.6718C4.47798 15.0472 4.53477 15.259 4.61524 15.417L4.68555 15.5429C4.86186 15.8304 5.11487 16.0648 5.41699 16.2187L5.54688 16.2744C5.69065 16.3258 5.88016 16.3636 6.16211 16.3867C6.54563 16.418 7.03898 16.4189 7.75 16.4189H12.25C12.961 16.4189 13.4544 16.418 13.8379 16.3867C14.2135 16.356 14.425 16.2992 14.583 16.2187L14.709 16.1474C14.9963 15.9712 15.2308 15.7189 15.3848 15.417L15.4414 15.2861C15.4927 15.1425 15.5297 14.953 15.5527 14.6718C15.5841 14.2884 15.585 13.7947 15.585 13.0839V8.55758L13.3506 8.30953C12.2572 8.18804 11.3976 7.31827 11.2881 6.22359L11.0234 3.58199H7.75ZM12.6113 6.09176C12.6584 6.56193 13.0275 6.93498 13.4971 6.98727L15.5762 7.21871C15.5727 7.13752 15.5686 7.07109 15.5615 7.01266L15.5342 6.85738C15.5005 6.7171 15.4501 6.58135 15.3848 6.45309L15.3145 6.32711C15.2625 6.24233 15.1995 6.16135 15.0928 6.04488L14.6084 5.54879L13.6182 4.55856C13.2769 4.21733 13.1049 4.04904 12.9688 3.94234L12.8398 3.8525C12.7167 3.77705 12.5853 3.71637 12.4482 3.67184L12.3672 3.6484L12.6113 6.09176Z"></path></svg><p class="not-prose mt-0! mb-0! flex-auto truncate">AIB-EntraIDPluginDesignDoc</p></button>

| Attribute Name | Type | Section |
| --- | --- | --- |
| `nativeIdentity` | string | Account |

The provisioning policy ensures that the correct Entra account is deleted when the corresponding B2B identity is removed.

### 5.3 B2B User Identity Type

A new identity type **`B2BUser`** is introduced in IIQ.

Configuration snippet in Identity Configuration (`identityTypeDefinitions`):

    <IdentityTypeDefinition displayName="B2B User" name="B2BUser"> <DisallowedAttributes> <String>softwareVersion</String> <String>administrator</String> <String>description</String> </DisallowedAttributes></IdentityTypeDefinition>

All B2B identities created via REST services:

- Must be of type `B2BUser`.
- Carry attributes: FirstName, LastName, UserName, Email, PartnerCompany, Manager, StartDate, EndDate, and optionally StaffID (for correlation with staff identity).

The UserName/displayName format is standardized as:

> 
> `FirstName LastName (Partner Company)` <button class="ms-1 flex h-[25px] text-[10px] leading-[13px] rounded-xl corner-superellipse/1.1 items-center justify-center gap-1 px-2 relative text-token-text-secondary! hover:text-token-text-primary! hover:bg-token-bg-secondary dark:bg-token-main-surface-secondary dark:hover:bg-token-bg-secondary bg-[#f4f4f4] "><svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-[16px] w-[16px] object-contain text-token-text-primary! flex-none icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M11.2598 2.25191C11.8396 2.25191 12.2381 2.24808 12.6201 2.33981L12.8594 2.40719C13.0957 2.48399 13.3228 2.5886 13.5352 2.71871L13.6582 2.79879C13.9416 2.99641 14.1998 3.25938 14.5586 3.61813L15.5488 4.60836L15.833 4.89449C16.0955 5.16136 16.2943 5.38072 16.4482 5.6318L16.5703 5.84957C16.6829 6.07074 16.7691 6.30495 16.8271 6.54684L16.8574 6.69137C16.918 7.0314 16.915 7.39998 16.915 7.90719V13.0839C16.915 13.7728 16.9157 14.3301 16.8789 14.7802C16.8461 15.1808 16.781 15.5417 16.6367 15.8779L16.5703 16.0205C16.3049 16.5413 15.9008 16.9772 15.4053 17.2812L15.1865 17.4033C14.8099 17.5951 14.4041 17.6745 13.9463 17.7119C13.4961 17.7487 12.9391 17.749 12.25 17.749H7.75C7.06092 17.749 6.50395 17.7487 6.05371 17.7119C5.65317 17.6791 5.29227 17.6148 4.95606 17.4707L4.81348 17.4033C4.29235 17.1378 3.85586 16.7341 3.55176 16.2382L3.42969 16.0205C3.23787 15.6439 3.15854 15.2379 3.12109 14.7802C3.08432 14.3301 3.08496 13.7728 3.08496 13.0839V6.91695C3.08496 6.228 3.08433 5.67086 3.12109 5.22066C3.1585 4.76296 3.23797 4.35698 3.42969 3.98043C3.73311 3.38494 4.218 2.90008 4.81348 2.59664C5.19009 2.40484 5.59593 2.32546 6.05371 2.28805C6.50395 2.25126 7.06091 2.25191 7.75 2.25191H11.2598ZM7.75 3.58199C7.03896 3.58199 6.54563 3.58288 6.16211 3.61422C5.78642 3.64492 5.575 3.70168 5.41699 3.78219C5.0718 3.95811 4.79114 4.23874 4.61524 4.58395C4.53479 4.74193 4.47795 4.95354 4.44727 5.32906C4.41595 5.71254 4.41504 6.20609 4.41504 6.91695V13.0839C4.41504 13.7947 4.41594 14.2884 4.44727 14.6718C4.47798 15.0472 4.53477 15.259 4.61524 15.417L4.68555 15.5429C4.86186 15.8304 5.11487 16.0648 5.41699 16.2187L5.54688 16.2744C5.69065 16.3258 5.88016 16.3636 6.16211 16.3867C6.54563 16.418 7.03898 16.4189 7.75 16.4189H12.25C12.961 16.4189 13.4544 16.418 13.8379 16.3867C14.2135 16.356 14.425 16.2992 14.583 16.2187L14.709 16.1474C14.9963 15.9712 15.2308 15.7189 15.3848 15.417L15.4414 15.2861C15.4927 15.1425 15.5297 14.953 15.5527 14.6718C15.5841 14.2884 15.585 13.7947 15.585 13.0839V8.55758L13.3506 8.30953C12.2572 8.18804 11.3976 7.31827 11.2881 6.22359L11.0234 3.58199H7.75ZM12.6113 6.09176C12.6584 6.56193 13.0275 6.93498 13.4971 6.98727L15.5762 7.21871C15.5727 7.13752 15.5686 7.07109 15.5615 7.01266L15.5342 6.85738C15.5005 6.7171 15.4501 6.58135 15.3848 6.45309L15.3145 6.32711C15.2625 6.24233 15.1995 6.16135 15.0928 6.04488L14.6084 5.54879L13.6182 4.55856C13.2769 4.21733 13.1049 4.04904 12.9688 3.94234L12.8398 3.8525C12.7167 3.77705 12.5853 3.71637 12.4482 3.67184L12.3672 3.6484L12.6113 6.09176Z"></path></svg><p class="not-prose mt-0! mb-0! flex-auto truncate">AIB-EntraIDPluginDesignDoc</p></button>

### 5.4 Rules – PIM Group Eligibility (PowerShell)

Due to connector limitations, PIM group eligibility is managed via a Fire-and-Forget pattern.

Two rules are implemented:

1. **`EntraId Powershell – Beanshell` (After Provisioning Rule)**

    - Runs on IQService.
    - Creates a synthetic account request for a “fake identity”.
    - Triggers provisioning for this fake account to execute the PowerShell rule with parameters:

        - `username`, `groupname`, `operation` (“Add”/“Remove”).
2. **`EntraId Powershell – PS Code` (PowerShell Rule)**

    - Executes PIM group add/remove operations via Graph PIM APIs using the PIM client app registration.
    - Updates PIM eligibility in Entra; the resulting PIM eligibility details are not fully aggregatable in IIQ.

The LLD explicitly records that **eligible PIM group memberships managed solely through this path cannot be fully validated via standard aggregation** and will require carefully designed review evidence.

### 5.5 API Authentication – OAuth & SP Rights

SailPoint APIs are secured using IIQ’s built-in OAuth client function and Service Provider (SP) rights.

- An OAuth client is created in IIQ (Global Settings → API Authentication).
- A **proxy user** is assigned which has the SP Right:

    - `EntraIDUserGroupManagementPluginRight`.
- The OAuth client’s **client ID** and **secret** are issued to the integration layer (iRequest / API Broker).

At runtime:

- API Broker calls IIQ token endpoint with client credentials.
- The access token is used in `Authorization: Bearer <token>` when calling plugin REST endpoints.
- IIQ validates:

    - Token authenticity and expiry.
    - Proxy user entitlement to `EntraIDUserGroupManagementPluginRight`.
- Failure to meet these conditions results in `403 Forbidden`.

* * *

## 6. Identity & Entitlement Model

### 6.1 Identity Types

From the HLD:

- **Standard AIB staff identity** – Source: SAP HR/On-prem AD; correlated via 5-digit staff ID.
- **Privileged AZZ identities** – Pattern `azz_<staffID>`; used for privileged administration (out of scope for creation here).
- **B2B Guest identities** – Type `B2BUser`; attributes include Username, Email, FirstName, LastName, PartnerCompany, Manager, StaffID (when present), Start/End dates.

One human may own multiple identities (staff + AZZ + B2B), linked via staff ID and correlation rules.

### 6.2 B2B Users

#### 6.2.1 Lifecycle

- **Create** – via TPAA form, plugin `createB2BUser` API, Entra invite, base group assignment.
- **Update** – attribute changes triggered by new TPAA submissions or upstream HR changes (manager, end date, partner).
- **Terminate** – via TPAA “Remove” or campaign-driven revocation:

    - Remove AZZ-RBAC and role memberships.
    - Disable and then delete guest account in Entra (Delete Account policy).

#### 6.2.2 Attribute Mapping (IIQ → Entra)

Example mapping for B2B user creation:

| IIQ Identity Attribute | Entra Attribute |
| --- | --- |
| `firstName` | `givenName` |
| `lastName` | `surname` |
| `userName` | `displayName` (FirstName LastName (Partner)) |
| `email` | `invitedUserEmailAddress` |
| `partnerCompany` | Extension / directory attribute |
| `manager` | Manager object ID resolved via staff ID |
| `startDate` / `endDate` | Entra extension attributes |

#### 6.2.3 B2B Base Group

- Pattern: `AZZ-RBAC-B2B-<Partner>` (e.g. `AZZ-RBAC-B2B-Globant`). <button class="ms-1 flex h-[25px] text-[10px] leading-[13px] rounded-xl corner-superellipse/1.1 items-center justify-center gap-1 px-2 relative text-token-text-secondary! hover:text-token-text-primary! hover:bg-token-bg-secondary dark:bg-token-main-surface-secondary dark:hover:bg-token-bg-secondary bg-[#f4f4f4] "><svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-[16px] w-[16px] object-contain text-token-text-primary! flex-none icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M11.2598 2.25191C11.8396 2.25191 12.2381 2.24808 12.6201 2.33981L12.8594 2.40719C13.0957 2.48399 13.3228 2.5886 13.5352 2.71871L13.6582 2.79879C13.9416 2.99641 14.1998 3.25938 14.5586 3.61813L15.5488 4.60836L15.833 4.89449C16.0955 5.16136 16.2943 5.38072 16.4482 5.6318L16.5703 5.84957C16.6829 6.07074 16.7691 6.30495 16.8271 6.54684L16.8574 6.69137C16.918 7.0314 16.915 7.39998 16.915 7.90719V13.0839C16.915 13.7728 16.9157 14.3301 16.8789 14.7802C16.8461 15.1808 16.781 15.5417 16.6367 15.8779L16.5703 16.0205C16.3049 16.5413 15.9008 16.9772 15.4053 17.2812L15.1865 17.4033C14.8099 17.5951 14.4041 17.6745 13.9463 17.7119C13.4961 17.7487 12.9391 17.749 12.25 17.749H7.75C7.06092 17.749 6.50395 17.7487 6.05371 17.7119C5.65317 17.6791 5.29227 17.6148 4.95606 17.4707L4.81348 17.4033C4.29235 17.1378 3.85586 16.7341 3.55176 16.2382L3.42969 16.0205C3.23787 15.6439 3.15854 15.2379 3.12109 14.7802C3.08432 14.3301 3.08496 13.7728 3.08496 13.0839V6.91695C3.08496 6.228 3.08433 5.67086 3.12109 5.22066C3.1585 4.76296 3.23797 4.35698 3.42969 3.98043C3.73311 3.38494 4.218 2.90008 4.81348 2.59664C5.19009 2.40484 5.59593 2.32546 6.05371 2.28805C6.50395 2.25126 7.06091 2.25191 7.75 2.25191H11.2598ZM7.75 3.58199C7.03896 3.58199 6.54563 3.58288 6.16211 3.61422C5.78642 3.64492 5.575 3.70168 5.41699 3.78219C5.0718 3.95811 4.79114 4.23874 4.61524 4.58395C4.53479 4.74193 4.47795 4.95354 4.44727 5.32906C4.41595 5.71254 4.41504 6.20609 4.41504 6.91695V13.0839C4.41504 13.7947 4.41594 14.2884 4.44727 14.6718C4.47798 15.0472 4.53477 15.259 4.61524 15.417L4.68555 15.5429C4.86186 15.8304 5.11487 16.0648 5.41699 16.2187L5.54688 16.2744C5.69065 16.3258 5.88016 16.3636 6.16211 16.3867C6.54563 16.418 7.03898 16.4189 7.75 16.4189H12.25C12.961 16.4189 13.4544 16.418 13.8379 16.3867C14.2135 16.356 14.425 16.2992 14.583 16.2187L14.709 16.1474C14.9963 15.9712 15.2308 15.7189 15.3848 15.417L15.4414 15.2861C15.4927 15.1425 15.5297 14.953 15.5527 14.6718C15.5841 14.2884 15.585 13.7947 15.585 13.0839V8.55758L13.3506 8.30953C12.2572 8.18804 11.3976 7.31827 11.2881 6.22359L11.0234 3.58199H7.75ZM12.6113 6.09176C12.6584 6.56193 13.0275 6.93498 13.4971 6.98727L15.5762 7.21871C15.5727 7.13752 15.5686 7.07109 15.5615 7.01266L15.5342 6.85738C15.5005 6.7171 15.4501 6.58135 15.3848 6.45309L15.3145 6.32711C15.2625 6.24233 15.1995 6.16135 15.0928 6.04488L14.6084 5.54879L13.6182 4.55856C13.2769 4.21733 13.1049 4.04904 12.9688 3.94234L12.8398 3.8525C12.7167 3.77705 12.5853 3.71637 12.4482 3.67184L12.3672 3.6484L12.6113 6.09176Z"></path></svg><p class="not-prose mt-0! mb-0! flex-auto truncate">HLD Appendix - SailPoint and En…</p></button>
- Auto-assigned during B2B creation (or flagged if group is missing).
- Used for:

    - Conditional Access scoping.
    - Visibility and reporting of B2B identities.

### 6.3 AZZ-RBAC Groups – Non-Privileged

- **Identification** via Entra group attributes maintained by IDM/Security:

    - `Privileged = N`.
    - `iRequest = Y` (request-able via AELZ).
    - `Owner = <staffID>` and `Deputy = <staffID>`.
- **Request Path**: AELZ form in iRequest.
- **Provisioning**:

    - iRequest → API Broker → plugin `addRemoveGroup` for Entra group membership.
    - For PIM-eligible non-privileged groups, optionally `addRemovePIMGroup` is also used (where appropriate).

### 6.4 AZZ-RBAC Groups – Privileged

- **Identification**:

    - `Privileged = Y`, `iRequest = Y`.
- **Principal**:

    - Only AZZ identities (`azz_<staffID>`) are permitted membership.
- **Request Path**:

    - Updated PUR form in iRequest.
- **Provisioning**:

    - `addRemovePIMGroup` for PIM-eligible group membership of AZZ account.
    - `addRemoveGroup` if backing static groups are also required.

### 6.5 Entra ID Built-In Roles

- Entra built-in roles are aggregated by the Entra connector and exposed as entitlements via `azureADEligibleRoles` / `azureADActiveRoles`.
- Requested via updated PUR form. <button class="ms-1 flex h-[25px] text-[10px] leading-[13px] rounded-xl corner-superellipse/1.1 items-center justify-center gap-1 px-2 relative text-token-text-secondary! hover:text-token-text-primary! hover:bg-token-bg-secondary dark:bg-token-main-surface-secondary dark:hover:bg-token-bg-secondary bg-[#f4f4f4] "><svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-[16px] w-[16px] object-contain text-token-text-primary! flex-none icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M11.2598 2.25191C11.8396 2.25191 12.2381 2.24808 12.6201 2.33981L12.8594 2.40719C13.0957 2.48399 13.3228 2.5886 13.5352 2.71871L13.6582 2.79879C13.9416 2.99641 14.1998 3.25938 14.5586 3.61813L15.5488 4.60836L15.833 4.89449C16.0955 5.16136 16.2943 5.38072 16.4482 5.6318L16.5703 5.84957C16.6829 6.07074 16.7691 6.30495 16.8271 6.54684L16.8574 6.69137C16.918 7.0314 16.915 7.39998 16.915 7.90719V13.0839C16.915 13.7728 16.9157 14.3301 16.8789 14.7802C16.8461 15.1808 16.781 15.5417 16.6367 15.8779L16.5703 16.0205C16.3049 16.5413 15.9008 16.9772 15.4053 17.2812L15.1865 17.4033C14.8099 17.5951 14.4041 17.6745 13.9463 17.7119C13.4961 17.7487 12.9391 17.749 12.25 17.749H7.75C7.06092 17.749 6.50395 17.7487 6.05371 17.7119C5.65317 17.6791 5.29227 17.6148 4.95606 17.4707L4.81348 17.4033C4.29235 17.1378 3.85586 16.7341 3.55176 16.2382L3.42969 16.0205C3.23787 15.6439 3.15854 15.2379 3.12109 14.7802C3.08432 14.3301 3.08496 13.7728 3.08496 13.0839V6.91695C3.08496 6.228 3.08433 5.67086 3.12109 5.22066C3.1585 4.76296 3.23797 4.35698 3.42969 3.98043C3.73311 3.38494 4.218 2.90008 4.81348 2.59664C5.19009 2.40484 5.59593 2.32546 6.05371 2.28805C6.50395 2.25126 7.06091 2.25191 7.75 2.25191H11.2598ZM7.75 3.58199C7.03896 3.58199 6.54563 3.58288 6.16211 3.61422C5.78642 3.64492 5.575 3.70168 5.41699 3.78219C5.0718 3.95811 4.79114 4.23874 4.61524 4.58395C4.53479 4.74193 4.47795 4.95354 4.44727 5.32906C4.41595 5.71254 4.41504 6.20609 4.41504 6.91695V13.0839C4.41504 13.7947 4.41594 14.2884 4.44727 14.6718C4.47798 15.0472 4.53477 15.259 4.61524 15.417L4.68555 15.5429C4.86186 15.8304 5.11487 16.0648 5.41699 16.2187L5.54688 16.2744C5.69065 16.3258 5.88016 16.3636 6.16211 16.3867C6.54563 16.418 7.03898 16.4189 7.75 16.4189H12.25C12.961 16.4189 13.4544 16.418 13.8379 16.3867C14.2135 16.356 14.425 16.2992 14.583 16.2187L14.709 16.1474C14.9963 15.9712 15.2308 15.7189 15.3848 15.417L15.4414 15.2861C15.4927 15.1425 15.5297 14.953 15.5527 14.6718C15.5841 14.2884 15.585 13.7947 15.585 13.0839V8.55758L13.3506 8.30953C12.2572 8.18804 11.3976 7.31827 11.2881 6.22359L11.0234 3.58199H7.75ZM12.6113 6.09176C12.6584 6.56193 13.0275 6.93498 13.4971 6.98727L15.5762 7.21871C15.5727 7.13752 15.5686 7.07109 15.5615 7.01266L15.5342 6.85738C15.5005 6.7171 15.4501 6.58135 15.3848 6.45309L15.3145 6.32711C15.2625 6.24233 15.1995 6.16135 15.0928 6.04488L14.6084 5.54879L13.6182 4.55856C13.2769 4.21733 13.1049 4.04904 12.9688 3.94234L12.8398 3.8525C12.7167 3.77705 12.5853 3.71637 12.4482 3.67184L12.3672 3.6484L12.6113 6.09176Z"></path></svg><p class="not-prose mt-0! mb-0! flex-auto truncate">HLD Appendix - SailPoint and En…</p></button>
- Assigned/removed via plugin `addRemoveEligibleRole`, producing PIM eligible role assignments in Entra.

### 6.6 M365 / Compliance Roles

- Represented as role groups in Entra/M365 (e.g. Defender, Exchange, Purview).
- Aggregated via PowerShell-based process (separate from standard connector aggregation).
- Requested via PUR form.
- Provisioned via:

    - `addRemoveGroup` for M365 role groups, and/or
    - `addRemovePIMGroup` where PIM-eligible role groups exist.

* * *

## 7. iRequest → SailPoint Integration

### 7.1 Connectivity & Security

- Transport: **HTTPS (TLS 1.2+)** end-to-end.
- Network: Internal AIB network between iRequest, API Broker and SailPoint.
- Authentication: IIQ OAuth client (Section 5.5).
- Authorisation: SP Right `EntraIDUserGroupManagementPluginRight` on proxy user.

### 7.2 Forms to API Mapping

Based on the HLD flows:

| iRequest Form | Use Case | Plugin API(s) |
| --- | --- | --- |
| TPAA | B2B Onboarding / Removal | `createB2BUser`, `deleteB2BUser` |
| AELZ | Non-privileged AZZ-RBAC group access | `addRemoveGroup` (optionally `addRemovePIMGroup`) |
| PUR | Privileged AZZ-RBAC groups | `addRemovePIMGroup`, `addRemoveGroup` |
| PUR | Entra built-in roles | `addRemoveEligibleRole` |
| PUR | M365 role groups | `addRemoveGroup` / `addRemovePIMGroup` |

### 7.3 Request/Response Pattern

- iRequest composes JSON payload according to plugin API contract (Section 8).
- API Broker:

    - Obtains OAuth token from IIQ.
    - Calls appropriate plugin endpoint with payload.
- Plugin:

    - Validates inputs, performs IIQ/Entra operations and returns:

        - `200 OK` with `"Success"` on success,
        - `400 Bad Request` with detailed error message, or
        - `403 Forbidden` if unauthorised.

* * *

## 8. SailPoint EntraID Plugin REST APIs

**Base Path**:

`/identityiq/plugin/rest/EntraIDUserGroupManager/…`

### 8.1 Common Behaviour

- **Auth**: OAuth2 bearer token associated to proxy user with SP Right `EntraIDUserGroupManagementPluginRight`.
- **Content Type**: `application/json`.
- **Response Codes**: <button class="ms-1 flex h-[25px] text-[10px] leading-[13px] rounded-xl corner-superellipse/1.1 items-center justify-center gap-1 px-2 relative text-token-text-secondary! hover:text-token-text-primary! hover:bg-token-bg-secondary dark:bg-token-main-surface-secondary dark:hover:bg-token-bg-secondary bg-[#f4f4f4] "><svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-[16px] w-[16px] object-contain text-token-text-primary! flex-none icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M11.2598 2.25191C11.8396 2.25191 12.2381 2.24808 12.6201 2.33981L12.8594 2.40719C13.0957 2.48399 13.3228 2.5886 13.5352 2.71871L13.6582 2.79879C13.9416 2.99641 14.1998 3.25938 14.5586 3.61813L15.5488 4.60836L15.833 4.89449C16.0955 5.16136 16.2943 5.38072 16.4482 5.6318L16.5703 5.84957C16.6829 6.07074 16.7691 6.30495 16.8271 6.54684L16.8574 6.69137C16.918 7.0314 16.915 7.39998 16.915 7.90719V13.0839C16.915 13.7728 16.9157 14.3301 16.8789 14.7802C16.8461 15.1808 16.781 15.5417 16.6367 15.8779L16.5703 16.0205C16.3049 16.5413 15.9008 16.9772 15.4053 17.2812L15.1865 17.4033C14.8099 17.5951 14.4041 17.6745 13.9463 17.7119C13.4961 17.7487 12.9391 17.749 12.25 17.749H7.75C7.06092 17.749 6.50395 17.7487 6.05371 17.7119C5.65317 17.6791 5.29227 17.6148 4.95606 17.4707L4.81348 17.4033C4.29235 17.1378 3.85586 16.7341 3.55176 16.2382L3.42969 16.0205C3.23787 15.6439 3.15854 15.2379 3.12109 14.7802C3.08432 14.3301 3.08496 13.7728 3.08496 13.0839V6.91695C3.08496 6.228 3.08433 5.67086 3.12109 5.22066C3.1585 4.76296 3.23797 4.35698 3.42969 3.98043C3.73311 3.38494 4.218 2.90008 4.81348 2.59664C5.19009 2.40484 5.59593 2.32546 6.05371 2.28805C6.50395 2.25126 7.06091 2.25191 7.75 2.25191H11.2598ZM7.75 3.58199C7.03896 3.58199 6.54563 3.58288 6.16211 3.61422C5.78642 3.64492 5.575 3.70168 5.41699 3.78219C5.0718 3.95811 4.79114 4.23874 4.61524 4.58395C4.53479 4.74193 4.47795 4.95354 4.44727 5.32906C4.41595 5.71254 4.41504 6.20609 4.41504 6.91695V13.0839C4.41504 13.7947 4.41594 14.2884 4.44727 14.6718C4.47798 15.0472 4.53477 15.259 4.61524 15.417L4.68555 15.5429C4.86186 15.8304 5.11487 16.0648 5.41699 16.2187L5.54688 16.2744C5.69065 16.3258 5.88016 16.3636 6.16211 16.3867C6.54563 16.418 7.03898 16.4189 7.75 16.4189H12.25C12.961 16.4189 13.4544 16.418 13.8379 16.3867C14.2135 16.356 14.425 16.2992 14.583 16.2187L14.709 16.1474C14.9963 15.9712 15.2308 15.7189 15.3848 15.417L15.4414 15.2861C15.4927 15.1425 15.5297 14.953 15.5527 14.6718C15.5841 14.2884 15.585 13.7947 15.585 13.0839V8.55758L13.3506 8.30953C12.2572 8.18804 11.3976 7.31827 11.2881 6.22359L11.0234 3.58199H7.75ZM12.6113 6.09176C12.6584 6.56193 13.0275 6.93498 13.4971 6.98727L15.5762 7.21871C15.5727 7.13752 15.5686 7.07109 15.5615 7.01266L15.5342 6.85738C15.5005 6.7171 15.4501 6.58135 15.3848 6.45309L15.3145 6.32711C15.2625 6.24233 15.1995 6.16135 15.0928 6.04488L14.6084 5.54879L13.6182 4.55856C13.2769 4.21733 13.1049 4.04904 12.9688 3.94234L12.8398 3.8525C12.7167 3.77705 12.5853 3.71637 12.4482 3.67184L12.3672 3.6484L12.6113 6.09176Z"></path></svg><p class="not-prose mt-0! mb-0! flex-auto truncate">AIB-EntraIDPluginDesignDoc</p></button>

    - `200 OK` – operation completed successfully.
    - `400 Bad Request` – validation / functional errors.
    - `403 Forbidden` – caller not authorised.

### 8.2 Endpoint: Create B2B User

- **Method**: `POST`
- **URL**: `/createB2BUser`
- **Function**:

    - Creates B2B identity in IIQ with identity type `B2BUser`.
    - Uses EntraID Create Account policy to invite guest user in Entra.
    - Assigns default partner base group if present.

**Input JSON**:

    { "firstname": "<FirstName>", "lastname": "<LastName>", "email": "<EmailAddress>", "partner": "<PartnerCompany>", "manager": "<ManagerUserNameInIIQ>", "startDate": "MM/DD/YYYY", "endDate": "MM/DD/YYYY"}

**Success**:

- HTTP 200, body: `"Success"`.

**Error Handling** (HTTP 400): <button class="ms-1 flex h-[25px] text-[10px] leading-[13px] rounded-xl corner-superellipse/1.1 items-center justify-center gap-1 px-2 relative text-token-text-secondary! hover:text-token-text-primary! hover:bg-token-bg-secondary dark:bg-token-main-surface-secondary dark:hover:bg-token-bg-secondary bg-[#f4f4f4] "><svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-[16px] w-[16px] object-contain text-token-text-primary! flex-none icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M11.2598 2.25191C11.8396 2.25191 12.2381 2.24808 12.6201 2.33981L12.8594 2.40719C13.0957 2.48399 13.3228 2.5886 13.5352 2.71871L13.6582 2.79879C13.9416 2.99641 14.1998 3.25938 14.5586 3.61813L15.5488 4.60836L15.833 4.89449C16.0955 5.16136 16.2943 5.38072 16.4482 5.6318L16.5703 5.84957C16.6829 6.07074 16.7691 6.30495 16.8271 6.54684L16.8574 6.69137C16.918 7.0314 16.915 7.39998 16.915 7.90719V13.0839C16.915 13.7728 16.9157 14.3301 16.8789 14.7802C16.8461 15.1808 16.781 15.5417 16.6367 15.8779L16.5703 16.0205C16.3049 16.5413 15.9008 16.9772 15.4053 17.2812L15.1865 17.4033C14.8099 17.5951 14.4041 17.6745 13.9463 17.7119C13.4961 17.7487 12.9391 17.749 12.25 17.749H7.75C7.06092 17.749 6.50395 17.7487 6.05371 17.7119C5.65317 17.6791 5.29227 17.6148 4.95606 17.4707L4.81348 17.4033C4.29235 17.1378 3.85586 16.7341 3.55176 16.2382L3.42969 16.0205C3.23787 15.6439 3.15854 15.2379 3.12109 14.7802C3.08432 14.3301 3.08496 13.7728 3.08496 13.0839V6.91695C3.08496 6.228 3.08433 5.67086 3.12109 5.22066C3.1585 4.76296 3.23797 4.35698 3.42969 3.98043C3.73311 3.38494 4.218 2.90008 4.81348 2.59664C5.19009 2.40484 5.59593 2.32546 6.05371 2.28805C6.50395 2.25126 7.06091 2.25191 7.75 2.25191H11.2598ZM7.75 3.58199C7.03896 3.58199 6.54563 3.58288 6.16211 3.61422C5.78642 3.64492 5.575 3.70168 5.41699 3.78219C5.0718 3.95811 4.79114 4.23874 4.61524 4.58395C4.53479 4.74193 4.47795 4.95354 4.44727 5.32906C4.41595 5.71254 4.41504 6.20609 4.41504 6.91695V13.0839C4.41504 13.7947 4.41594 14.2884 4.44727 14.6718C4.47798 15.0472 4.53477 15.259 4.61524 15.417L4.68555 15.5429C4.86186 15.8304 5.11487 16.0648 5.41699 16.2187L5.54688 16.2744C5.69065 16.3258 5.88016 16.3636 6.16211 16.3867C6.54563 16.418 7.03898 16.4189 7.75 16.4189H12.25C12.961 16.4189 13.4544 16.418 13.8379 16.3867C14.2135 16.356 14.425 16.2992 14.583 16.2187L14.709 16.1474C14.9963 15.9712 15.2308 15.7189 15.3848 15.417L15.4414 15.2861C15.4927 15.1425 15.5297 14.953 15.5527 14.6718C15.5841 14.2884 15.585 13.7947 15.585 13.0839V8.55758L13.3506 8.30953C12.2572 8.18804 11.3976 7.31827 11.2881 6.22359L11.0234 3.58199H7.75ZM12.6113 6.09176C12.6584 6.56193 13.0275 6.93498 13.4971 6.98727L15.5762 7.21871C15.5727 7.13752 15.5686 7.07109 15.5615 7.01266L15.5342 6.85738C15.5005 6.7171 15.4501 6.58135 15.3848 6.45309L15.3145 6.32711C15.2625 6.24233 15.1995 6.16135 15.0928 6.04488L14.6084 5.54879L13.6182 4.55856C13.2769 4.21733 13.1049 4.04904 12.9688 3.94234L12.8398 3.8525C12.7167 3.77705 12.5853 3.71637 12.4482 3.67184L12.3672 3.6484L12.6113 6.09176Z"></path></svg><p class="not-prose mt-0! mb-0! flex-auto truncate">AIB-EntraIDPluginDesignDoc</p></button>

- Manager not present in IIQ.
- Mandatory inputs missing.
- Default partner group missing – B2B user created but Entra account not created; message indicates partial failure.

### 8.3 Endpoint: Delete B2B User

- **Method**: `DELETE`
- **URL**: `/deleteB2BUser` <button class="ms-1 flex h-[25px] text-[10px] leading-[13px] rounded-xl corner-superellipse/1.1 items-center justify-center gap-1 px-2 relative text-token-text-secondary! hover:text-token-text-primary! hover:bg-token-bg-secondary dark:bg-token-main-surface-secondary dark:hover:bg-token-bg-secondary bg-[#f4f4f4] "><svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-[16px] w-[16px] object-contain text-token-text-primary! flex-none icon-sm"><path fill-rule="evenodd" clip-rule="evenodd" d="M11.2598 2.25191C11.8396 2.25191 12.2381 2.24808 12.6201 2.33981L12.8594 2.40719C13.0957 2.48399 13.3228 2.5886 13.5352 2.71871L13.6582 2.79879C13.9416 2.99641 14.1998 3.25938 14.5586 3.61813L15.5488 4.60836L15.833 4.89449C16.0955 5.16136 16.2943 5.38072 16.4482 5.6318L16.5703 5.84957C16.6829 6.07074 16.7691 6.30495 16.8271 6.54684L16.8574 6.69137C16.918 7.0314 16.915 7.39998 16.915 7.90719V13.0839C16.915 13.7728 16.9157 14.3301 16.8789 14.7802C16.8461 15.1808 16.781 15.5417 16.6367 15.8779L16.5703 16.0205C16.3049 16.5413 15.9008 16.9772 15.4053 17.2812L15.1865 17.4033C14.8099 17.5951 14.4041 17.6745 13.9463 17.7119C13.4961 17.7487 12.9391 17.749 12.25 17.749H7.75C7.06092 17.749 6.50395 17.7487 6.05371 17.7119C5.65317 17.6791 5.29227 17.6148 4.95606 17.4707L4.81348 17.4033C4.29235 17.1378 3.85586 16.7341 3.55176 16.2382L3.42969 16.0205C3.23787 15.6439 3.15854 15.2379 3.12109 14.7802C3.08432 14.3301 3.08496 13.7728 3.08496 13.0839V6.91695C3.08496 6.228 3.08433 5.67086 3.12109 5.22066C3.1585 4.76296 3.23797 4.35698 3.42969 3.98043C3.73311 3.38494 4.218 2.90008 4.81348 2.59664C5.19009 2.40484 5.59593 2.32546 6.05371 2.28805C6.50395 2.25126 7.06091 2.25191 7.75 2.25191H11.2598ZM7.75 3.58199C7.03896 3.58199 6.54563 3.58288 6.16211 3.61422C5.78642 3.64492 5.575 3.70168 5.41699 3.78219C5.0718 3.95811 4.79114 4.23874 4.61524 4.58395C4.53479 4.74193 4.47795 4.95354 4.44727 5.32906C4.41595 5.71254 4.41504 6.20609 4.41504 6.91695V13.0839C4.41504 13.7947 4.41594 14.2884 4.44727 14.6718C4.47798 15.0472 4.53477 15.259 4.61524 15.417L4.68555 15.5429C4.86186 15.8304 5.11487 16.0648 5.41699 16.2187L5.54688 16.2744C5.69065 16.3258 5.88016 16.3636 6.16211 16.3867C6.54563 16.418 7.03898 16.4189 7.75 16.4189H12.25C12.961 16.4189 13.4544 16.418 13.8379 16.3867C14.2135 16.356 14.425 16.2992 14.583 16.2187L14.709 16.1474C14.9963 15.9712 15.2308 15.7189 15.3848 15.417L15.4414 15.2861C15.4927 15.1425 15.5297 14.953 15.5527 14.6718C15.5841 14.2884 15.585 13.7947 15.585 13.0839V8.55758L13.3506 8.30953C12.2572 8.18804 11.3976 7.31827 11.2881 6.22359L11.0234 3.58199H7.75ZM12.6113 6.09176C12.6584 6.56193 13.0275 6.93498 13.4971 6.98727L15.5762 7.21871C15.5727 7.13752 15.5686 7.07109 15.5615 7.01266L15.5342 6.85738C15.5005 6.7171 15.4501 6.58135 15.3848 6.45309L15.3145 6.32711C15.2625 6.24233 15.1995 6.16135 15.0928 6.04488L14.6084 5.54879L13.6182 4.55856C13.2769 4.21733 13.1049 4.04904 12.9688 3.94234L12.8398 3.8525C12.7167 3.77705 12.5853 3.71637 12.4482 3.67184L12.3672 3.6484L12.6113 6.09176Z"></path></svg><p class="not-prose mt-0! mb-0! flex-auto truncate">AIB-EntraIDPluginDesignDoc</p></button>
- **Function**:

    - Deletes Entra guest account via Delete Account policy.
    - Deletes B2B identity in IIQ.

**Input JSON**: same structure as `createB2BUser`.

**Success**:

- HTTP 200, `"Success"`.

**Error Handling** (HTTP 400):

- Non-existent user in IIQ.
- Mandatory inputs missing.

### 8.4 Endpoint: Add/Remove EntraID PIM Group Eligibility

- **Method**: `POST`
- **URL**: `/addRemovePIMGroup`
- **Function**:

    - Fire-and-Forget: add/remove user as **PIM-eligible** member of an Entra group via PowerShell rules.

**Input JSON**:

    { "username": "<User Name>", "groupname": "<EntraID Role>", "operation": "Add/Remove"}

**Success**:

- HTTP 200, `"Success"` (no synchronous verification with Entra PIM).

**Error Handling** (HTTP 400):

- User not present in IIQ.
- Group not present in IIQ (requires Entra aggregation).
- Invalid `operation`.
- User has no Entra account.
- Mandatory inputs missing.

### 8.5 Endpoint: Add/Remove Users to EntraID Groups

- **Method**: `PUT`
- **URL**: `/addRemoveGroup`
- **Function**:

    - Add/remove standard Entra groups (e.g. AZZ-RBAC groups).

**Input JSON**:

    { "username": "<User Name>", "groupname": "<Group Name>", "operation": "Add/Remove"}

**Success**:

- HTTP 200, `"Success"`.

**Error Handling** (HTTP 400):

- User already a member when adding.
- User not present in IIQ.
- Group not present in IIQ (aggregation gap).
- Invalid `operation`.
- User without Entra account.
- Mandatory inputs missing.

### 8.6 Endpoint: Add/Remove EntraID Eligible Roles

- **Method**: `PUT`
- **URL**: `/addRemoveEligibleRole`
- **Function**:

    - Add/remove **Entra ID eligible roles** for users with Entra accounts (PIM roles).

**Input JSON**:

    { "username": "<User Name>", "rolename": "<EntraID Role>", "operation": "Add/Remove"}

**Success**:

- HTTP 200, `"Success"`.

**Error Handling** (HTTP 400):

- User not present in IIQ.
- Role not present in IIQ.
- Invalid `operation`.
- User without Entra account.
- User already has role (Add) or does not have role (Remove).
- Mandatory inputs missing.

* * *

## 9. Oracle Entitlement Catalogue

### 9.1 Purpose

iRequest forms require performant, filtered entitlement lookups (e.g. per tenant, value stream, entitlement type). These are served from an external Oracle database populated from SailPoint.

### 9.2 Logical Schema

**Table: `ENTITLEMENT_CATALOG`** (example)

| Column | Type | Description |
| --- | --- | --- |
| `ENT_ID` | VARCHAR2 | Unique entitlement identifier (IIQ object ID / name) |
| `ENT_CODE` | VARCHAR2 | Group or role name |
| `ENT_TYPE` | VARCHAR2 | `B2B_BASE`, `AZZ_RBAC_PRIV`, `AZZ_RBAC_NONPRIV`, `ENTRA_ROLE`, `M365_ROLE` |
| `TENANT` | VARCHAR2 | Azure tenant code |
| `VALUE_STREAM` | VARCHAR2 | ELZ value stream |
| `PRIVILEGED_FLAG` | CHAR(1) | `Y` / `N` |
| `IREQUEST_FLAG` | CHAR(1) | `Y` / `N` (request-able) |
| `OWNER_STAFF_ID` | VARCHAR2 | Primary owner |
| `DEPUTY_STAFF_ID` | VARCHAR2 | Deputy owner |
| `LAST_SYNC_TS` | DATE | Last synchronisation timestamp |

### 9.3 Synchronisation

- A SailPoint task/ETL process periodically exports:

    - Groups and roles where `iRequest = Y`.
- Integration (e.g. via iPaaS/SQL\*Loader) loads this into Oracle on a schedule (e.g. hourly).
- iRequest form logic queries Oracle with filters (tenant, value stream, entitlement type, privileged flag) to populate dropdowns.

Implementation details of the ETL job are explicitly **out of scope** of this project, but the logical contract is in scope.

* * *

## 10. Access Reviews & Certification

### 10.1 Campaign Scope

Quarterly campaigns are configured in SailPoint for:

1. **B2B Accounts** – All identities of type `B2BUser`.
2. **Azure RBAC Groups (AZZ-RBAC)** – Both non-privileged and privileged groups.
3. **Entra PIM Roles** – Based on `azureADEligibleRoles` / `azureADActiveRoles`.
4. **M365 Role Groups** – Where aggregatable via connector/PowerShell.

### 10.2 Reviewers & Routing

- **B2B** – Manager of B2B user and/or B2B sponsor/partner owner.
- **Groups/Roles** – Group/role Owner (`OwnerStaffId`) or Deputy.
- Fallback – Security or Platform owner for unassigned objects.

### 10.3 Actions & Revocation

- Review actions: `Keep`, `Remove`, `Reassign`, `Comment`.
- Revocations trigger:

    - B2B account disable/delete (Delete Account policy & plugin).
    - Group/role membership removal via the same plugin APIs (`addRemoveGroup`, `addRemovePIMGroup`, `addRemoveEligibleRole`).

### 10.4 Evidence & Audit

- Campaign results stored in IIQ and exportable for audit.
- Plugin APIs generate audit records for all operations:

    - `Create`, `Delete`, `EntitlementAdd`, `EntitlementRemove` with contextual attributes (identity, application, entitlement, native identity, message).

* * *

## 11. Diagrams (Implementation Guidance)

Below are textual descriptions you can use as a basis for draw.io/Visio diagrams.

### 11.1 EntraID Connector & CyberArk Sequence

**Elements:**

- SailPoint IdentityIQ

    - EntraID Application & Connector
    - EntraID User & Group Management Plugin
    - PowerShell Rules
- CyberArk Safe(s)
- Microsoft Entra ID (Graph)

**Flow:**

1. Connector initialises; retrieves client secret from CyberArk via SPAdmin service identity.
2. Connector obtains OAuth token from Entra using app registration.
3. Connector performs aggregation (users, groups, built-in roles).
4. Provisioning events (B2B create, group/role assignment) call Graph through connector.
5. For PIM group eligibility, IIQ rules trigger PowerShell script which uses a second app registration to call PIM APIs.

### 11.2 iRequest → SailPoint → Entra – Generic Pattern

**Elements:**

- User
- iRequest (TPAA / AELZ / PUR)
- API Broker (Jitterbit)
- SailPoint EntraID Plugin
- EntraID Connector / PowerShell
- Microsoft Entra ID

**Flow:**

1. User submits TPAA/AELZ/PUR form in iRequest.
2. iRequest runs approval workflow.
3. On approval, API Broker:

    - Gets IIQ OAuth token.
    - Calls appropriate plugin REST endpoint.
4. Plugin validates payload and:

    - For B2B: creates identity, invokes EntraID Create Account policy.
    - For groups: calls `addRemoveGroup` and optionally `addRemovePIMGroup`.
    - For roles: calls `addRemoveEligibleRole`.
5. Connector/PowerShell updates Entra/PIM.
6. Plugin returns success/error; API Broker updates Work Order/iRequest and surfaces status to requester.

### 11.3 Quarterly Attestation

**Elements:**

- SailPoint Campaign Engine
- Reviewer (Manager / Owner)
- Provisioning Engine
- Plugin APIs
- Entra/PIM

**Flow:**

1. Quarterly campaign launched for selected scopes.
2. Reviewer completes certification decisions.
3. Revocation decisions create provisioning tasks.
4. Provisioning engine calls plugin APIs to remove group/role membership or delete B2B accounts.
5. Entra/PIM state is updated; IIQ aggregation confirms final state.
6. Campaign closure generates evidence and reports.