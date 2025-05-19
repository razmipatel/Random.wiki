Change Title: Temporary Disablement of Defender for Servers to Mitigate Unexpected Cost Spike
CR Number / Reference ID: CR-ARC-20250519-DFS001
Requestor Name / Team: AIB Security Engineering
Change Owner: Cloud Security Operations Team
Environment: Production (sub-arc-prd-neu-001)

2. Change Description
Purpose of the Change:
To immediately halt accumulating charges caused by Defender for Servers activation under policy assignment, while Microsoft investigates unexpected onboarding behavior that led to daily cost increases.

Detailed Description:

Defender for Servers appears to have been unintentionally enabled across the subscription sub-arc-prd-neu-001.

Daily costs have spiked to nearly €1,000/day (~$1,000 USD), breaching forecast and budget thresholds.

Microsoft is actively investigating (Ref: Case ID 2505130050002017) and has acknowledged the issue is related to a broader onboarding bug.

This CR requests the temporary manual disablement of Defender for Servers to mitigate further financial impact until a Microsoft fix is in place.

Technologies Involved:

Microsoft Defender for Cloud – Defender for Servers Plan

Azure Policy (AIB-Defender-for-Cloud policy assignment)

Azure Cost Management and Budgeting

Subscription: sub-arc-prd-neu-001

Diagram/Reference:
See attached cost spike chart and email correspondence for supporting details.

3. Justification & Business Impact
Business Justification:
The subscription has experienced unplanned onboarding of Defender services, resulting in severe financial impact. Disabling the service mitigates ongoing losses while maintaining alignment with Microsoft’s root cause analysis timeline.

Security/Compliance Impact:
Minimal. This is a temporary rollback of an onboarding anomaly. Core Defender monitoring remains active in other unaffected subscriptions.

Risk of Not Implementing:

Continued financial loss (~€1,000/day)

Potential budget breach and operational concern

4. Risk Assessment
Change Risk Level: Medium
Potential Impacts:

Temporary reduction in server-level telemetry and threat protection on this subscription

No impact on other subscriptions or core production systems

Security Considerations:

Privileged access is required to disable Defender for Servers

All actions logged and reversible

5. Rollback Plan
Rollback Strategy:
Re-enable Defender for Servers using Defender for Cloud UI or Azure Policy reassignment.

Rollback Time Estimate: 15 minutes
Tested?: Yes – Defender services were manually disabled in similar context (see sub-mga-tst-neu-001) and can be reverted safely.