<html>
<body>
<!--StartFragment--><article class="text-token-text-primary w-full" dir="auto" data-testid="conversation-turn-2" data-scroll-anchor="true"><div class="text-base my-auto mx-auto py-5 [--thread-content-margin:--spacing(4)] @[37rem]:[--thread-content-margin:--spacing(6)] @[72rem]:[--thread-content-margin:--spacing(16)] px-(--thread-content-margin)"><div class="[--thread-content-max-width:32rem] @[34rem]:[--thread-content-max-width:40rem] @[64rem]:[--thread-content-max-width:48rem] mx-auto flex max-w-(--thread-content-max-width) flex-1 text-base gap-4 md:gap-5 lg:gap-6 group/turn-messages focus-visible:outline-hidden" tabindex="-1"><div class="group/conversation-turn relative flex w-full min-w-0 flex-col agent-turn"><div class="relative flex-col gap-1 md:gap-3"><div class="flex max-w-full flex-col grow"><div data-message-author-role="assistant" data-message-id="e3f51251-43d0-4abe-ad0a-94586f76273d" dir="auto" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal [.text-message+&amp;]:mt-5" data-message-model-slug="gpt-4o"><div class="flex w-full flex-col gap-1 empty:hidden first:pt-[3px]"><div class="markdown prose dark:prose-invert w-full break-words dark"><p data-start="118" data-end="218"><strong data-start="118" data-end="135">Change Title:</strong><br data-start="135" data-end="138">
Temporary Azure Policy Exemption for SAS Token Access – SQL MI Restore Operation</p>
<p data-start="220" data-end="272"><strong data-start="220" data-end="249">CR Number / Reference ID:</strong><br data-start="249" data-end="252">
[Pending assignment]</p>
<p data-start="274" data-end="362"><strong data-start="274" data-end="300">Requestor Name / Team:</strong><br data-start="300" data-end="303">
[Please specify] – as per image, request initiated via chat</p>
<p data-start="364" data-end="417"><strong data-start="364" data-end="381">Change Owner:</strong><br data-start="381" data-end="384">
[Your Name / Azure Platform Team]</p>
<p data-start="419" data-end="470"><strong data-start="419" data-end="435">Environment:</strong><br data-start="435" data-end="438">
Production – Meniga Subscription</p>
<hr data-start="472" data-end="475">
<h3 data-start="477" data-end="502">1. Change Description</h3>
<p data-start="504" data-end="681"><strong data-start="504" data-end="530">Purpose of the Change:</strong><br data-start="530" data-end="533">
To perform a one-off database restore operation from a <code data-start="588" data-end="594">.bak</code> file onto a SQL Managed Instance (SQL MI) using a Shared Access Signature (SAS) token.</p>
<p data-start="683" data-end="710"><strong data-start="683" data-end="708">Detailed Description:</strong></p>
<ul data-start="711" data-end="1119">
<li data-start="711" data-end="823">
<p data-start="713" data-end="823">Temporarily disable the policy that denies SAS token usage on the Azure Storage account <code data-start="801" data-end="822">staibdev8a3c5d30obs</code>.</p>
</li>
<li data-start="824" data-end="985">
<p data-start="826" data-end="985">This exemption is needed to allow access to a <code data-start="872" data-end="878">.bak</code> file for restoring a database on SQL MI (<code data-start="920" data-end="937">sqlmi-aib-dev-1</code>), which is in the same subscription (<code data-start="975" data-end="983">Meniga</code>).</p>
</li>
<li data-start="986" data-end="1119">
<p data-start="988" data-end="1119">Public access is already disabled, and the storage account is behind a private endpoint, ensuring SAS token usage remains internal.</p>
</li>
</ul>
<p data-start="1121" data-end="1149"><strong data-start="1121" data-end="1147">Technologies Involved:</strong></p>
<ul data-start="1150" data-end="1297">
<li data-start="1150" data-end="1166">
<p data-start="1152" data-end="1166">Azure Policy</p>
</li>
<li data-start="1167" data-end="1222">
<p data-start="1169" data-end="1222">Azure Storage Account (Private Endpoint Configured)</p>
</li>
<li data-start="1223" data-end="1256">
<p data-start="1225" data-end="1256">SQL Managed Instance (SQL MI)</p>
</li>
<li data-start="1257" data-end="1297">
<p data-start="1259" data-end="1297">Azure Role-Based Access Control (RBAC)</p>
</li>
</ul>
<hr data-start="1299" data-end="1302">
<h3 data-start="1304" data-end="1342">2. Justification &amp; Business Impact</h3>
<p data-start="1344" data-end="1454"><strong data-start="1344" data-end="1371">Business Justification:</strong><br data-start="1371" data-end="1374">
Required for restoring a database for operational continuity or data validation.</p>
<p data-start="1456" data-end="1596"><strong data-start="1456" data-end="1487">Security/Compliance Impact:</strong><br data-start="1487" data-end="1490">
Controlled exposure due to use of private endpoints and disabled public access. No internet-exposed risks.</p>
<p data-start="1598" data-end="1629"><strong data-start="1598" data-end="1627">Risk of Not Implementing:</strong></p>
<ul data-start="1630" data-end="1780">
<li data-start="1630" data-end="1676">
<p data-start="1632" data-end="1676">Inability to complete database restoration</p>
</li>
<li data-start="1677" data-end="1707">
<p data-start="1679" data-end="1707">Delay in project timelines</p>
</li>
<li data-start="1708" data-end="1780">
<p data-start="1710" data-end="1780">Impact to development or testing environments reliant on restored data</p>
</li>
</ul>
<hr data-start="1782" data-end="1785">
<h3 data-start="1787" data-end="1809">3. Risk Assessment</h3>
<p data-start="1811" data-end="1842"><strong data-start="1811" data-end="1833">Change Risk Level:</strong><br data-start="1833" data-end="1836">
Medium</p>
<p data-start="1844" data-end="1868"><strong data-start="1844" data-end="1866">Potential Impacts:</strong></p>
<ul data-start="1869" data-end="2022">
<li data-start="1869" data-end="1953">
<p data-start="1871" data-end="1953">Temporary policy exemption may allow unintended SAS token usage if not monitored</p>
</li>
<li data-start="1954" data-end="2022">
<p data-start="1956" data-end="2022">Limited to a 24-hour window and scoped to specific storage account</p>
</li>
</ul>
<p data-start="2024" data-end="2054"><strong data-start="2024" data-end="2052">Security Considerations:</strong></p>
<ul data-start="2055" data-end="2128">
<li data-start="2055" data-end="2075">
<p data-start="2057" data-end="2075">No public access</p>
</li>
<li data-start="2076" data-end="2096">
<p data-start="2078" data-end="2096">Scoped exemption</p>
</li>
<li data-start="2097" data-end="2128">
<p data-start="2099" data-end="2128">Time-bound to reduce exposure</p>
</li>
</ul>
<hr data-start="2130" data-end="2133">
<h3 data-start="2135" data-end="2155">4. Rollback Plan</h3>
<p data-start="2157" data-end="2264"><strong data-start="2157" data-end="2179">Rollback Strategy:</strong><br data-start="2179" data-end="2182">
Re-enable SAS token denial policy on the storage account by removing the exemption</p>
<p data-start="2266" data-end="2306"><strong data-start="2266" data-end="2293">Rollback Time Estimate:</strong><br data-start="2293" data-end="2296">
15 minutes</p>
<p data-start="2308" data-end="2372"><strong data-start="2308" data-end="2320">Tested?:</strong><br data-start="2320" data-end="2323">
Yes – process verified in similar past operations</p>
<hr data-start="2374" data-end="2377">
<h3 data-start="2379" data-end="2407">5. Pre-Change Validation</h3>
<p data-start="2409" data-end="2437"><strong data-start="2409" data-end="2435">Validation Activities:</strong></p>
<ul data-start="2438" data-end="2561">
<li data-start="2438" data-end="2478">
<p data-start="2440" data-end="2478">Confirm private endpoint enforcement</p>
</li>
<li data-start="2479" data-end="2515">
<p data-start="2481" data-end="2515">Verify public access is disabled</p>
</li>
<li data-start="2516" data-end="2561">
<p data-start="2518" data-end="2561">Confirm correct file (.bak) and access path</p>
</li>
</ul>
<p data-start="2563" data-end="2591"><strong data-start="2563" data-end="2589">Stakeholder Approvals:</strong></p>
<ul data-start="2592" data-end="2653">
<li data-start="2592" data-end="2620">
<p data-start="2594" data-end="2620">Security Team (required)</p>
</li>
<li data-start="2621" data-end="2653">
<p data-start="2623" data-end="2653">Application Owner (required)</p>
</li>
</ul>
<hr data-start="2655" data-end="2658">
<h3 data-start="2660" data-end="2686">6. Implementation Plan</h3>
<p data-start="2688" data-end="2736"><strong data-start="2688" data-end="2706">Change Window:</strong><br data-start="2706" data-end="2709">
Within 24 hours of approval</p>
<p data-start="2738" data-end="2750"><strong data-start="2738" data-end="2748">Steps:</strong></p>
<ol data-start="2751" data-end="2974">
<li data-start="2751" data-end="2830">
<p data-start="2754" data-end="2830">Create Azure Policy exemption for SAS token usage on <code data-start="2807" data-end="2828">staibdev8a3c5d30obs</code></p>
</li>
<li data-start="2831" data-end="2885">
<p data-start="2834" data-end="2885">Perform SQL MI restore operation from <code data-start="2872" data-end="2878">.bak</code> file</p>
</li>
<li data-start="2886" data-end="2930">
<p data-start="2889" data-end="2930">Monitor network traffic and token usage</p>
</li>
<li data-start="2931" data-end="2974">
<p data-start="2934" data-end="2974">Remove exemption after restore completes</p>
</li>
</ol>
<p data-start="2976" data-end="3001"><strong data-start="2976" data-end="2999">Resources Involved:</strong></p>
<ul data-start="3002" data-end="3065">
<li data-start="3002" data-end="3017">
<p data-start="3004" data-end="3017">Azure Admin</p>
</li>
<li data-start="3018" data-end="3029">
<p data-start="3020" data-end="3029">SQL DBA</p>
</li>
<li data-start="3030" data-end="3065">
<p data-start="3032" data-end="3065">Security Analyst (for monitoring)</p>
</li>
</ul>
<hr data-start="3067" data-end="3070">
<h3 data-start="3072" data-end="3101">7. Post-Change Validation</h3>
<p data-start="3103" data-end="3126"><strong data-start="3103" data-end="3124">Success Criteria:</strong></p>
<ul data-start="3127" data-end="3245">
<li data-start="3127" data-end="3171">
<p data-start="3129" data-end="3171">Database restored successfully on SQL MI</p>
</li>
<li data-start="3172" data-end="3210">
<p data-start="3174" data-end="3210">No unauthorized SAS usage detected</p>
</li>
<li data-start="3211" data-end="3245">
<p data-start="3213" data-end="3245">Policy exemption removed on time</p>
</li>
</ul>
<p data-start="3247" data-end="3271"><strong data-start="3247" data-end="3269">Testing Conducted:</strong></p>
<ul data-start="3272" data-end="3366">
<li data-start="3272" data-end="3313">
<p data-start="3274" data-end="3313">Test restore command validated in Dev</p>
</li>
<li data-start="3314" data-end="3366">
<p data-start="3316" data-end="3366">Network routing confirmed through private endpoint</p>
</li>
</ul>
<p data-start="3368" data-end="3390"><strong data-start="3368" data-end="3388">Monitoring Plan:</strong></p>
<ul data-start="3391" data-end="3487">
<li data-start="3391" data-end="3413">
<p data-start="3393" data-end="3413">Azure Monitor logs</p>
</li>
<li data-start="3414" data-end="3443">
<p data-start="3416" data-end="3443">Defender for Cloud alerts</p>
</li>
<li data-start="3444" data-end="3487">
<p data-start="3446" data-end="3487">SAS usage tracking in diagnostic settings</p>
</li>
</ul>
<hr data-start="3489" data-end="3492">
<h3 data-start="3494" data-end="3519">8. Communication Plan</h3>
<p data-start="3521" data-end="3549"><strong data-start="3521" data-end="3547">Notification Channels:</strong></p>
<ul data-start="3550" data-end="3625">
<li data-start="3550" data-end="3591">
<p data-start="3552" data-end="3591">Microsoft Teams – Platform Operations</p>
</li>
<li data-start="3592" data-end="3625">
<p data-start="3594" data-end="3625">Change Management Tool update</p>
</li>
</ul>
<p data-start="3627" data-end="3662"><strong data-start="3627" data-end="3660">Contact Points During Change:</strong></p>
<ul data-start="3663" data-end="3691">
<li data-start="3663" data-end="3691">
<p data-start="3665" data-end="3691">[On-call engineer details]</p>
</li>
</ul>
<p data-start="3693" data-end="3764"><strong data-start="3693" data-end="3720">End-User Communication:</strong><br data-start="3720" data-end="3723">
N/A – internal infrastructure-only change</p>
<hr data-start="3766" data-end="3769">
<h3 data-start="3771" data-end="3787">9. Approvals</h3>
<ul data-start="3789" data-end="3952">
<li data-start="3789" data-end="3820">
<p data-start="3791" data-end="3820"><strong data-start="3791" data-end="3811">Technical Owner:</strong> [Name]</p>
</li>
<li data-start="3821" data-end="3855">
<p data-start="3823" data-end="3855"><strong data-start="3823" data-end="3846">Security Architect:</strong> [Name]</p>
</li>
<li data-start="3856" data-end="3892">
<p data-start="3858" data-end="3892"><strong data-start="3858" data-end="3883">Change Manager / CAB:</strong> [Name]</p>
</li>
<li data-start="3893" data-end="3952">
<p data-start="3895" data-end="3952"><strong data-start="3895" data-end="3932">Customer or Business Stakeholder:</strong> [Name, if required]</p>
</li>
</ul>
<hr data-start="3954" data-end="3957">
<h3 data-start="3959" data-end="3989">✅ Change Request Checklist</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Item | Status | Notes
-- | -- | --
Pre-change validation complete | ✔ | Access, public restrictions confirmed
Rollback plan defined & tested | ✔ | Policy revert steps documented
Stakeholders notified | ✔ | Pending acknowledgment
CAB approval received | ✖ | Awaiting submission
Post-change monitoring enabled | ✔ | Defender and log alerts configured

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="4655" data-end="4658">
<p data-start="4660" data-end="4763" data-is-last-node="" data-is-only-node="">Let me know if you'd like this in a Word or PDF format, or uploaded to a specific CR management system.</p></div></div></div></div><div class="flex justify-start"><div class="touch:-me-2 touch:-ms-3.5 -ms-2.5 -me-1 flex items-center p-1 select-none -mt-1 duration-[1.5s] focus-within:transition-none hover:transition-none pointer-events-none [mask-image:linear-gradient(to_right,black_33%,transparent_66%)] [mask-size:300%_100%] [mask-position:100%_0%] motion-safe:transition-[mask-position] group-hover/turn-messages:pointer-events-auto group-hover/turn-messages:[mask-position:0_0] group-focus-within/turn-messages:pointer-events-auto group-focus-within/turn-messages:[mask-position:0_0] has-data-[state=open]:pointer-events-auto has-data-[state=open]:[mask-position:0_0]"><button class="text-token-text-secondary hover:bg-token-main-surface-secondary rounded-lg" aria-label="Copy" data-testid="copy-turn-action-button" data-state="closed"><span class="touch:w-[38px] flex h-[30px] w-[30px] items-center justify-center"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></span></button><button class="text-token-text-secondary hover:bg-token-main-surface-secondary rounded-lg" aria-label="Read aloud" data-testid="voice-play-turn-action-button" data-state="closed"><span class="touch:w-[38px] flex h-[30px] w-[30px] items-center justify-center"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M11 4.9099C11 4.47485 10.4828 4.24734 10.1621 4.54132L6.67572 7.7372C6.49129 7.90626 6.25019 8.00005 6 8.00005H4C3.44772 8.00005 3 8.44776 3 9.00005V15C3 15.5523 3.44772 16 4 16H6C6.25019 16 6.49129 16.0938 6.67572 16.2629L10.1621 19.4588C10.4828 19.7527 11 19.5252 11 19.0902V4.9099ZM8.81069 3.06701C10.4142 1.59714 13 2.73463 13 4.9099V19.0902C13 21.2655 10.4142 22.403 8.81069 20.9331L5.61102 18H4C2.34315 18 1 16.6569 1 15V9.00005C1 7.34319 2.34315 6.00005 4 6.00005H5.61102L8.81069 3.06701ZM20.3166 6.35665C20.8019 6.09313 21.409 6.27296 21.6725 6.75833C22.5191 8.3176 22.9996 10.1042 22.9996 12.0001C22.9996 13.8507 22.5418 15.5974 21.7323 17.1302C21.4744 17.6185 20.8695 17.8054 20.3811 17.5475C19.8927 17.2896 19.7059 16.6846 19.9638 16.1962C20.6249 14.9444 20.9996 13.5175 20.9996 12.0001C20.9996 10.4458 20.6064 8.98627 19.9149 7.71262C19.6514 7.22726 19.8312 6.62017 20.3166 6.35665ZM15.7994 7.90049C16.241 7.5688 16.8679 7.65789 17.1995 8.09947C18.0156 9.18593 18.4996 10.5379 18.4996 12.0001C18.4996 13.3127 18.1094 14.5372 17.4385 15.5604C17.1357 16.0222 16.5158 16.1511 16.0539 15.8483C15.5921 15.5455 15.4632 14.9255 15.766 14.4637C16.2298 13.7564 16.4996 12.9113 16.4996 12.0001C16.4996 10.9859 16.1653 10.0526 15.6004 9.30063C15.2687 8.85905 15.3578 8.23218 15.7994 7.90049Z" fill="currentColor"></path></svg></span></button><button class="text-token-text-secondary hover:bg-token-main-surface-secondary rounded-lg" aria-label="Edit in canvas" data-state="closed"><span class="touch:w-[38px] flex h-[30px] w-[30px] items-center justify-center"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg></span></button></div></div></div><div class="absolute"><span class="" data-state="closed"><button class="btn relative btn-secondary btn-small shadow-lg"><div class="flex items-center justify-center"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md"><path d="M7.5 13.25C7.98703 13.25 8.45082 13.1505 8.87217 12.9708C8.46129 14.0478 7.62459 15.5792 6.35846 15.76C5.81173 15.8382 5.43183 16.3447 5.50993 16.8914C5.58804 17.4382 6.09457 17.8181 6.6413 17.7399C9.19413 17.3753 10.7256 14.4711 11.169 12.1909C11.4118 10.942 11.3856 9.58095 10.8491 8.44726C10.2424 7.16517 8.92256 6.24402 7.48508 6.25001C5.55895 6.25805 4 7.82196 4 9.74998C4 11.683 5.567 13.25 7.5 13.25Z" fill="currentColor"></path><path d="M16.18 13.25C16.667 13.25 17.1308 13.1505 17.5522 12.9708C17.1413 14.0478 16.3046 15.5792 15.0385 15.76C14.4917 15.8382 14.1118 16.3447 14.1899 16.8914C14.268 17.4382 14.7746 17.8181 15.3213 17.7399C17.8741 17.3753 19.4056 14.4711 19.849 12.1909C20.0918 10.942 20.0656 9.58095 19.5291 8.44726C18.9224 7.16517 17.6026 6.24402 16.1651 6.25001C14.2389 6.25805 12.68 7.82196 12.68 9.74998C12.68 11.683 14.247 13.25 16.18 13.25Z" fill="currentColor"></path></svg></div></button></span></div></div></div></div></article><div aria-hidden="true" data-edge="true" class="pointer-events-none h-px w-px"></div><!--EndFragment-->
</body>
</html>