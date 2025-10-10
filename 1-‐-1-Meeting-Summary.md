### **Key Updates**

- **Team Changes**:

    - Mohammed is on extended sick leave.
    - **Kailas** and **Vinod** introduced to the team. Both bring strong Databricks and cloud/infra experience.
- **HLD/LLD Progress**:

    - Several team members (Raj, Sachin, Pratik, Rasmi, Satyendra) are updating HLDs/LLDs, storage account documentation, and network diagrams.
    - Work ongoing to align formats and validate security controls.
- **Storage & Identity Discussions**:

    - Open question on **where to place Unity Catalog & WebAuth workspace** (Identity subscription vs workload subscription).
    - Alignment suggested with how **Purview** is positioned (governance service → Identity subscription). Further review needed at CFDF.
- **Networking/Deployment**:

    - Network addresses sorted, private endpoints configured.
    - Missing items: WebAuth workspace & Unity Catalog storage in the Identity subscription.
    - Deployment checks underway.
- **Security**:

    - Security controls (esp. ADLS & storage policies) under review; ~40 controls need validation.
    - SCIM vs new Databricks auto identity management clarified—no SCIM required.
- **Next Steps**:

    - Call next week to align on HLD/LLD.
    - Short paper needed on storage account/ADLS integration with Medano architecture.
    - Security team to review placement of Unity Catalog/WebAuth.
    - Follow-up call with **Chris** today (though unwell, will join briefly).
    - Due diligence call with **Camille** later today, similar to previous Databricks review.

* * *

### **Tone & General Observations**

- Positive feedback: Stakeholders now see the team as “on the ball” after initial bumps.
- Collaboration across architecture, engineering, and security teams improving.
- Open discussions on governance and future-proofing decisions.

* * *

✅ **Overall Position**: Team progressing well on HLD/LLD updates, security validations, and addressing missing pieces (Unity Catalog/WebAuth). Next calls with Chris and Camille expected to solidify design choices and prevent gaps.