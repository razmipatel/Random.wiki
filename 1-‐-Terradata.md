Here's a structured preparation guide for your upcoming call, focusing on identity and security across the three Entra tenants in the context of SAS Viya, Teradata VC, and AIB Azure:

✅ Summary: What You Need to Be Ready With
Understand the authentication flow across three Entra tenants and the role of each system (SAS Viya, Teradata VC, AIB Azure).

Review trust models between tenants (B2B direct connect or cross-tenant access settings).

Assess token handling and claims—what claims are needed by Teradata VC to authorize access.

Be ready to validate the integration pattern from a security & conditional access perspective.

Clarify volume impact on authentication endpoints and potential throttling concerns.

🔐 Identity & Security Topics to Address
1. Authentication Flow Design
Confirm if SAS Viya initiates the flow and whether it authenticates users or apps.

Determine which identity is being used:

User-to-service (delegated access): Likely to involve interactive sign-in and conditional access policies.

App-to-app (client credentials): Requires app registrations and trust between tenants.

Understand how tokens are issued and consumed across Entra tenants:

Is Teradata VC validating AIB-issued tokens?

Is multi-tenant app registration being used, or cross-tenant trust + B2B user access?

2. Entra Cross-Tenant Configuration
Check whether cross-tenant access settings are in place:

Inbound: Who is allowed into AIB tenant?

Outbound: Can AIB-issued identities access SAS or Teradata VC?

Consider using B2B direct connect for streamlined collaboration if interactive user access is involved.

Ensure token compatibility between tenants and apps (claims transformation may be required).

3. Conditional Access & Security Controls
Define access conditions based on:

Location (trusted IP ranges for SAS/Teradata),

Device compliance (if user access is involved),

Session lifetime settings (important for high-volume integrations).

Discuss whether identity protection policies or MFA requirements will interfere or need exemptions.

4. Application Registration & Permissions
Identify all apps involved:

SAS Viya – is it registered in its own tenant or needs to access AIB Azure resources?

Teradata VC – is it a protected resource or an intermediary?

AIB Azure – is it issuing tokens or consuming them?

Check:

Multi-tenant app model vs. single tenant with delegated rights

Use of client secrets, certificates, or managed identity

5. Audit & Monitoring
Validate that sign-ins, token requests, and resource access are logged and monitored in all 3 tenants.

Plan for alerting thresholds or anomalies based on transaction volumes.

📊 Transaction Volumes & Throughput Requirements
Estimate how many authentications per minute/hour/day will occur.

Check if API rate limits (e.g. MSAL token acquisition, Entra ID throttling) might be a concern.

Review retry logic, failover design, and token caching strategies to optimize performance.

🛠 Recommended Tools and Docs
Microsoft Entra cross-tenant access documentation:
https://learn.microsoft.com/en-us/entra/external-id/cross-tenant-access-overview

Token decoding tools (e.g. jwt.ms or Fiddler with F12 dev tools)

Microsoft Graph Explorer to inspect user or app access tokens

Azure AD Sign-In Logs to trace token usage or auth failures

🧠 Suggested Strategic Questions to Ask During the Call
What is the identity boundary of trust between the three tenants?

Is SAS acting as a front-end for users or a backend service?

Will tokens flow from SAS to Teradata or are each of them independently authenticating?

Are there performance/security trade-offs in using B2B collaboration vs. multi-tenant apps?

Will AIB own the logging and monitoring or will each tenant manage its own?

Would you like a visual diagram of the token flow across these three systems/tenants? I can sketch that out as well for your stakeholder review.