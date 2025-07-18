<html>
<body>
<!--StartFragment--><article class="text-token-text-primary w-full" dir="auto" data-testid="conversation-turn-12" data-scroll-anchor="false"><div class="text-base my-auto mx-auto [--thread-content-margin:--spacing(4)] @[37rem]:[--thread-content-margin:--spacing(6)] @[72rem]:[--thread-content-margin:--spacing(16)] px-(--thread-content-margin)"><div class="[--thread-content-max-width:32rem] @[34rem]:[--thread-content-max-width:40rem] @[64rem]:[--thread-content-max-width:48rem] mx-auto flex max-w-(--thread-content-max-width) flex-1 text-base gap-4 md:gap-5 lg:gap-6 group/turn-messages focus-visible:outline-hidden" tabindex="-1"><div class="group/conversation-turn relative flex w-full min-w-0 flex-col agent-turn"><div class="relative flex-col gap-1 md:gap-3"><div class="flex max-w-full flex-col grow"><div data-message-author-role="assistant" data-message-id="09cd4bca-4fb0-4b39-9923-9f5368a9716d" dir="auto" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal [.text-message+&amp;]:mt-5" data-message-model-slug="gpt-4o"><div class="flex w-full flex-col gap-1 empty:hidden first:pt-[3px]"><div class="markdown prose dark:prose-invert w-full break-words dark"><p data-start="0" data-end="202">Here's a structured <strong data-start="20" data-end="41">preparation guide</strong> for your upcoming call, focusing on <strong data-start="78" data-end="103">identity and security</strong> across the three Entra tenants in the context of <strong data-start="153" data-end="165">SAS Viya</strong>, <strong data-start="167" data-end="182">Teradata VC</strong>, and <strong data-start="188" data-end="201">Azure</strong>:</p>
<hr data-start="204" data-end="207">
<h2 data-start="209" data-end="253">✅ Summary: What You Need to Be Ready With</h2>
<ul data-start="255" data-end="772">
<li data-start="255" data-end="386">
<p data-start="257" data-end="386"><strong data-start="257" data-end="295">Understand the authentication flow</strong> across three Entra tenants and the role of each system (SAS Viya, Teradata VC, Azure).</p>
</li>
<li data-start="387" data-end="482">
<p data-start="389" data-end="482"><strong data-start="389" data-end="412">Review trust models</strong> between tenants (B2B direct connect or cross-tenant access settings).</p>
</li>
<li data-start="483" data-end="580">
<p data-start="485" data-end="580"><strong data-start="485" data-end="521">Assess token handling and claims</strong>—what claims are needed by Teradata VC to authorize access.</p>
</li>
<li data-start="581" data-end="681">
<p data-start="583" data-end="681"><strong data-start="583" data-end="607">Be ready to validate</strong> the integration pattern from a security &amp; conditional access perspective.</p>
</li>
<li data-start="682" data-end="772">
<p data-start="684" data-end="772"><strong data-start="684" data-end="709">Clarify volume impact</strong> on authentication endpoints and potential throttling concerns.</p>
</li>
</ul>
<hr data-start="774" data-end="777">
<h2 data-start="779" data-end="822">🔐 Identity &amp; Security Topics to Address</h2>
<h3 data-start="824" data-end="861">1. <strong data-start="831" data-end="861">Authentication Flow Design</strong></h3>
<ul data-start="862" data-end="1415">
<li data-start="862" data-end="946">
<p data-start="864" data-end="946">Confirm if SAS Viya initiates the flow and whether it authenticates users or apps.</p>
</li>
<li data-start="947" data-end="1198">
<p data-start="949" data-end="988">Determine which identity is being used:</p>
<ul data-start="991" data-end="1198">
<li data-start="991" data-end="1103">
<p data-start="993" data-end="1103"><strong data-start="993" data-end="1031">User-to-service (delegated access)</strong>: Likely to involve interactive sign-in and conditional access policies.</p>
</li>
<li data-start="1106" data-end="1198">
<p data-start="1108" data-end="1198"><strong data-start="1108" data-end="1143">App-to-app (client credentials)</strong>: Requires app registrations and trust between tenants.</p>
</li>
</ul>
</li>
<li data-start="1199" data-end="1415">
<p data-start="1201" data-end="1268">Understand how tokens are issued and consumed across Entra tenants:</p>
<ul data-start="1271" data-end="1415">
<li data-start="1271" data-end="1317">
<p data-start="1273" data-end="1317">Is Teradata VC validating Azure-issued tokens?</p>
</li>
<li data-start="1320" data-end="1415">
<p data-start="1322" data-end="1415">Is <strong data-start="1325" data-end="1358">multi-tenant app registration</strong> being used, or <strong data-start="1374" data-end="1414">cross-tenant trust + B2B user access</strong>?</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="1417" data-end="1460">2. <strong data-start="1424" data-end="1460">Entra Cross-Tenant Configuration</strong></h3>
<ul data-start="1461" data-end="1852">
<li data-start="1461" data-end="1643">
<p data-start="1463" data-end="1523">Check whether <strong data-start="1477" data-end="1509">cross-tenant access settings</strong> are in place:</p>
<ul data-start="1526" data-end="1643">
<li data-start="1526" data-end="1572">
<p data-start="1528" data-end="1572"><strong data-start="1528" data-end="1539">Inbound</strong>: Who is allowed into private Azure tenant?</p>
</li>
<li data-start="1575" data-end="1643">
<p data-start="1577" data-end="1643"><strong data-start="1577" data-end="1589">Outbound</strong>: Can Private Azure-issued identities access SAS or Teradata VC?</p>
</li>
</ul>
</li>
<li data-start="1644" data-end="1753">
<p data-start="1646" data-end="1753">Consider using <strong data-start="1661" data-end="1683">B2B direct connect</strong> for streamlined collaboration if interactive user access is involved.</p>
</li>
<li data-start="1754" data-end="1852">
<p data-start="1756" data-end="1852">Ensure <strong data-start="1763" data-end="1786">token compatibility</strong> between tenants and apps (claims transformation may be required).</p>
</li>
</ul>
<h3 data-start="1854" data-end="1903">3. <strong data-start="1861" data-end="1903">Conditional Access &amp; Security Controls</strong></h3>
<ul data-start="1904" data-end="2237">
<li data-start="1904" data-end="2127">
<p data-start="1906" data-end="1940">Define access conditions based on:</p>
<ul data-start="1943" data-end="2127">
<li data-start="1943" data-end="1995">
<p data-start="1945" data-end="1995"><strong data-start="1945" data-end="1957">Location</strong> (trusted IP ranges for SAS/Teradata),</p>
</li>
<li data-start="1998" data-end="2051">
<p data-start="2000" data-end="2051"><strong data-start="2000" data-end="2021">Device compliance</strong> (if user access is involved),</p>
</li>
<li data-start="2054" data-end="2127">
<p data-start="2056" data-end="2127"><strong data-start="2056" data-end="2085">Session lifetime settings</strong> (important for high-volume integrations).</p>
</li>
</ul>
</li>
<li data-start="2128" data-end="2237">
<p data-start="2130" data-end="2237">Discuss whether <strong data-start="2146" data-end="2178">identity protection policies</strong> or <strong data-start="2182" data-end="2202">MFA requirements</strong> will interfere or need exemptions.</p>
</li>
</ul>
<h3 data-start="2239" data-end="2288">4. <strong data-start="2246" data-end="2288">Application Registration &amp; Permissions</strong></h3>
<ul data-start="2289" data-end="2682">
<li data-start="2289" data-end="2529">
<p data-start="2291" data-end="2318">Identify all apps involved:</p>
<ul data-start="2321" data-end="2529">
<li data-start="2321" data-end="2408">
<p data-start="2323" data-end="2408">SAS Viya – is it registered in its own tenant or needs to access Private Azure resources?</p>
</li>
<li data-start="2411" data-end="2473">
<p data-start="2413" data-end="2473">Teradata VC – is it a protected resource or an intermediary?</p>
</li>
<li data-start="2476" data-end="2529">
<p data-start="2478" data-end="2529">Private Azure – is it issuing tokens or consuming them?</p>
</li>
</ul>
</li>
<li data-start="2530" data-end="2682">
<p data-start="2532" data-end="2538">Check:</p>
<ul data-start="2541" data-end="2682">
<li data-start="2541" data-end="2609">
<p data-start="2543" data-end="2609"><strong data-start="2543" data-end="2609">Multi-tenant app model vs. single tenant with delegated rights</strong></p>
</li>
<li data-start="2612" data-end="2682">
<p data-start="2614" data-end="2682">Use of <strong data-start="2621" data-end="2639">client secrets</strong>, <strong data-start="2641" data-end="2657">certificates</strong>, or <strong data-start="2662" data-end="2682">managed identity</strong></p>
</li>
</ul>
</li>
</ul>
<h3 data-start="2684" data-end="2713">5. <strong data-start="2691" data-end="2713">Audit &amp; Monitoring</strong></h3>
<ul data-start="2714" data-end="2908">
<li data-start="2714" data-end="2830">
<p data-start="2716" data-end="2830">Validate that <strong data-start="2730" data-end="2742">sign-ins</strong>, <strong data-start="2744" data-end="2762">token requests</strong>, and <strong data-start="2768" data-end="2787">resource access</strong> are logged and monitored in all 3 tenants.</p>
</li>
<li data-start="2831" data-end="2908">
<p data-start="2833" data-end="2908">Plan for <strong data-start="2842" data-end="2865">alerting thresholds</strong> or anomalies based on transaction volumes.</p>
</li>
</ul>
<hr data-start="2910" data-end="2913">
<h2 data-start="2915" data-end="2966">📊 Transaction Volumes &amp; Throughput Requirements</h2>
<ul data-start="2967" data-end="3245">
<li data-start="2967" data-end="3038">
<p data-start="2969" data-end="3038">Estimate how many <strong data-start="2987" data-end="3026">authentications per minute/hour/day</strong> will occur.</p>
</li>
<li data-start="3039" data-end="3140">
<p data-start="3041" data-end="3140">Check if <strong data-start="3050" data-end="3069">API rate limits</strong> (e.g. MSAL token acquisition, Entra ID throttling) might be a concern.</p>
</li>
<li data-start="3141" data-end="3245">
<p data-start="3143" data-end="3245">Review <strong data-start="3150" data-end="3165">retry logic</strong>, <strong data-start="3167" data-end="3186">failover design</strong>, and token <strong data-start="3198" data-end="3209">caching</strong> strategies to optimize performance.</p>
</li>
</ul>
<hr data-start="3247" data-end="3250">
<h2 data-start="3252" data-end="3284">🛠 Recommended Tools and Docs</h2>
<ul data-start="3285" data-end="3715">
<li data-start="3285" data-end="3510">
<p data-start="3287" data-end="3510"><strong data-start="3287" data-end="3340">Microsoft Entra cross-tenant access documentation</strong>:<br data-start="3341" data-end="3344">
<a data-start="3346" data-end="3510" class="" rel="noopener" target="_new" href="https://learn.microsoft.com/en-us/entra/external-id/cross-tenant-access-overview">https://learn.microsoft.com/en-us/entra/external-id/cross-tenant-access-overview</a></p>
</li>
<li data-start="3511" data-end="3581">
<p data-start="3513" data-end="3581"><strong data-start="3513" data-end="3537">Token decoding tools</strong> (e.g. jwt.ms or Fiddler with F12 dev tools)</p>
</li>
<li data-start="3582" data-end="3649">
<p data-start="3584" data-end="3649"><strong data-start="3584" data-end="3612">Microsoft Graph Explorer</strong> to inspect user or app access tokens</p>
</li>
<li data-start="3650" data-end="3715">
<p data-start="3652" data-end="3715"><strong data-start="3652" data-end="3677">Azure AD Sign-In Logs</strong> to trace token usage or auth failures</p>
</li>
</ul>
<hr data-start="3717" data-end="3720">
<h2 data-start="3722" data-end="3780">🧠 Suggested Strategic Questions to Ask During the Call</h2>
<ol data-start="3781" data-end="4178">
<li data-start="3781" data-end="3849">
<p data-start="3784" data-end="3849">What is the identity boundary of trust between the three tenants?</p>
</li>
<li data-start="3850" data-end="3913">
<p data-start="3853" data-end="3913">Is SAS acting as a front-end for users or a backend service?</p>
</li>
<li data-start="3914" data-end="4004">
<p data-start="3917" data-end="4004">Will tokens flow from SAS to Teradata or are each of them independently authenticating?</p>
</li>
<li data-start="4005" data-end="4099">
<p data-start="4008" data-end="4099">Are there performance/security trade-offs in using B2B collaboration vs. multi-tenant apps?</p>
</li>
<li data-start="4100" data-end="4178">
<p data-start="4103" data-end="4178">Will Private own the logging and monitoring or will each tenant manage its own?</p>
</li>
</ol>
<hr data-start="4180" data-end="4183">
<p data-start="4185" data-end="4329" data-is-last-node="" data-is-only-node=""
<h3 data-start="471" data-end="519">✅ <strong data-start="110" data-end="131">What is SAS Viya?</strong></h3>
<p data-start="133" data-end="518"><strong data-start="133" data-end="145">SAS Viya</strong> is the next-generation, cloud-native analytics platform from SAS. It enables modern data science, machine learning, and AI capabilities at scale. Unlike traditional on-premise SAS platforms, <strong data-start="337" data-end="380">Viya is designed for cloud environments</strong>—like <strong data-start="386" data-end="405">Microsoft Azure</strong> in your case—and supports containerization, API integration, and open-source interoperability (e.g., Python, R).</p>
<hr data-start="520" data-end="523">
<h3 data-start="525" data-end="583">🧱 Key Characteristics of SAS Viya in Your Environment</h3>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
Aspect | Details
-- | --
Deployment Model | Hosted Managed Service (HMS) – deployed in Microsoft Azure
Migration Driver | On-prem SAS will reach end-of-life in early 2028
Timeline | Phased migration across 2026–2027; first go-live targeted for June 2025
Tenancy Model | SAS Viya is hosted in a separate Entra tenant managed by the vendor
Integration Needs | Email (SMTP), Git, Teradata EDW, and non-EDW file shares

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button aria-label="Copy Table" class="hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="1298" data-end="1301">
<h3 data-start="1303" data-end="1342">🔐 Identity &amp; Security Implications</h3>
<p data-start="1344" data-end="1391">Since SAS Viya runs in a separate Entra tenant:</p>
<ol data-start="1393" data-end="1784">
<li data-start="1393" data-end="1451">
<p data-start="1396" data-end="1451"><strong data-start="1396" data-end="1428">Cross-Tenant Access Controls</strong> need to be configured.</p>
</li>
<li data-start="1452" data-end="1643">
<p data-start="1455" data-end="1558"><strong data-start="1455" data-end="1487">Service Principal delegation</strong> or <strong data-start="1491" data-end="1512">B2B collaboration</strong> models will be required for SAS workloads to:</p>
<ul data-start="1562" data-end="1643">
<li data-start="1562" data-end="1599">
<p data-start="1564" data-end="1599">Connect securely to <strong data-start="1584" data-end="1599">Teradata VC</strong></p>
</li>
<li data-start="1603" data-end="1643">
<p data-start="1605" data-end="1643">Access <strong data-start="1612" data-end="1643">Private -managed Azure resources</strong></p>
</li>
</ul>
</li>
<li data-start="1644" data-end="1784">
<p data-start="1647" data-end="1784">SAS Viya will <strong data-start="1661" data-end="1689">not host user identities</strong> natively from Private , so <strong data-start="1712" data-end="1732">token-based auth</strong> with delegated or app-only flows will be essential.</p>
</li>
</ol>
<hr data-start="1786" data-end="1789">
<h3 data-start="1791" data-end="1823">🔄 Use Cases in This Project</h3>
<ol data-start="1825" data-end="2481">
<li data-start="1825" data-end="1992">
<p data-start="1828" data-end="1854"><strong data-start="1828" data-end="1851">Email Notifications</strong>:</p>
<ul data-start="1858" data-end="1992">
<li data-start="1858" data-end="1924">
<p data-start="1860" data-end="1924">SAS sends outbound notifications (only sends, no incoming mail).</p>
</li>
<li data-start="1928" data-end="1992">
<p data-start="1930" data-end="1992">Likely to use <strong data-start="1944" data-end="1982">Azure Communication Services (ACS)</strong> for SMTP.</p>
</li>
</ul>
</li>
<li data-start="1994" data-end="2142">
<p data-start="1997" data-end="2025"><strong data-start="1997" data-end="2022">SAS to Teradata (EDW)</strong>:</p>
<ul data-start="2029" data-end="2142">
<li data-start="2029" data-end="2079">
<p data-start="2031" data-end="2079">Requires <strong data-start="2040" data-end="2057">bidirectional</strong> secure communication.</p>
</li>
<li data-start="2083" data-end="2142">
<p data-start="2085" data-end="2142">Needs authentication + transport security across tenants.</p>
</li>
</ul>
</li>
<li data-start="2144" data-end="2356">
<p data-start="2147" data-end="2187"><strong data-start="2147" data-end="2184">SAS to File Shares (non-EDW data)</strong>:</p>
<ul data-start="2191" data-end="2356">
<li data-start="2191" data-end="2267">
<p data-start="2193" data-end="2267">Integration with <strong data-start="2210" data-end="2236">Private-hosted file shares</strong> over approved secure channels.</p>
</li>
<li data-start="2271" data-end="2356">
<p data-start="2273" data-end="2356">Security-led design is pending—likely to involve service identities or secure APIs.</p>
</li>
</ul>
</li>
<li data-start="2358" data-end="2481">
<p data-start="2361" data-end="2383"><strong data-start="2361" data-end="2380">Git Integration</strong>:</p>
<ul data-start="2387" data-end="2481">
<li data-start="2387" data-end="2425">
<p data-start="2389" data-end="2425">Uses existing on-prem <strong data-start="2411" data-end="2424">Bitbucket</strong>.</p>
</li>
<li data-start="2429" data-end="2481">
<p data-start="2431" data-end="2481">Requires secure access from SAS Viya environments.</p>
</li>
</ul>
</li>
</ol>
<hr data-start="2483" data-end="2486">
<h3 data-start="2488" data-end="2502">💬 Summary</h3>
<p data-start="2504" data-end="2885">SAS Viya will become the <strong data-start="2529" data-end="2556">core analytics platform</strong>, replacing legacy on-prem SAS. It is <strong data-start="2594" data-end="2610">cloud-native</strong>, <strong data-start="2612" data-end="2626">API-driven</strong>, and hosted in <strong data-start="2642" data-end="2651">Azure</strong>, requiring <strong data-start="2663" data-end="2697">cross-tenant security controls</strong> and <strong data-start="2702" data-end="2731">federated identity models</strong> to integrate with Private’s ecosystem. Security and identity architecture must ensure compliance, traceability, and minimal friction across all interactions.</p>
<hr data-start="2887" data-end="2890">
<p data-start="2892" data-end="3036" data-is-last-node="" data-is-only-node="">Would you like me to create a one-pager or visual slide summarizing SAS Viya's architecture and integration points for stakeholder presentation?</p></div></div></div></div><div class="mx-[var(--mini-thread-content-inset)]"><div class="flex min-h-[46px] justify-start"><div class="touch:-me-2 touch:-ms-3.5 -ms-2.5 -me-1 flex flex-wrap items-center gap-y-4 p-1 select-none touch:w-[calc(100%+--spacing(3.5))] -mt-1 w-[calc(100%+--spacing(2.5))] duration-[1.5s] focus-within:transition-none hover:transition-none pointer-events-none [mask-image:linear-gradient(to_right,black_33%,transparent_66%)] [mask-size:300%_100%] [mask-position:100%_0%] motion-safe:transition-[mask-position] group-hover/turn-messages:pointer-events-auto group-hover/turn-messages:[mask-position:0_0] group-focus-within/turn-messages:pointer-events-auto group-focus-within/turn-messages:[mask-position:0_0] has-data-[state=open]:pointer-events-auto has-data-[state=open]:[mask-position:0_0]"><button class="text-token-text-secondary hover:bg-token-bg-secondary rounded-lg" aria-label="Copy" aria-selected="false" data-testid="copy-turn-action-button" data-state="closed"><span class="touch:w-10 flex h-8 w-8 items-center justify-center"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></span></button><button class="text-token-text-secondary hover:bg-token-bg-secondary rounded-lg" aria-label="Read aloud" aria-selected="false" data-testid="voice-play-turn-action-button" data-state="closed"><span class="touch:w-10 flex h-8 w-8 items-center justify-center"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M9.75122 4.09203C9.75122 3.61482 9.21964 3.35044 8.84399 3.60277L8.77173 3.66039L6.55396 5.69262C6.05931 6.14604 5.43173 6.42255 4.7688 6.48461L4.48267 6.49828C3.52474 6.49851 2.74829 7.27565 2.74829 8.23363V11.7668C2.74829 12.7248 3.52474 13.501 4.48267 13.5012C5.24935 13.5012 5.98874 13.7889 6.55396 14.3069L8.77173 16.3401L8.84399 16.3967C9.21966 16.6493 9.75122 16.3858 9.75122 15.9084V4.09203ZM17.2483 10.0002C17.2483 8.67623 16.9128 7.43233 16.3235 6.34691L17.4924 5.71215C18.1849 6.9875 18.5784 8.4491 18.5784 10.0002C18.5783 11.5143 18.2033 12.9429 17.5413 14.1965C17.3697 14.5212 16.9675 14.6453 16.6428 14.4739C16.3182 14.3023 16.194 13.9001 16.3655 13.5754C16.9288 12.5086 17.2483 11.2927 17.2483 10.0002ZM13.9182 10.0002C13.9182 9.1174 13.6268 8.30445 13.135 7.64965L14.1985 6.85082C14.8574 7.72804 15.2483 8.81952 15.2483 10.0002L15.2336 10.3938C15.166 11.3044 14.8657 12.1515 14.3918 12.8743L14.3069 12.9797C14.0889 13.199 13.7396 13.2418 13.4709 13.0657C13.164 12.8643 13.0784 12.4528 13.2795 12.1457L13.4231 11.9084C13.6935 11.4246 13.8643 10.8776 13.9075 10.2942L13.9182 10.0002ZM13.2678 6.71801C13.5615 6.49772 13.978 6.55727 14.1985 6.85082L13.135 7.64965C12.9144 7.35599 12.9742 6.93858 13.2678 6.71801ZM16.5911 5.44555C16.9138 5.27033 17.3171 5.38949 17.4924 5.71215L16.3235 6.34691C16.1483 6.02419 16.2684 5.62081 16.5911 5.44555ZM11.0813 15.9084C11.0813 17.5226 9.22237 18.3912 7.9895 17.4202L7.87231 17.3205L5.65552 15.2873C5.33557 14.9941 4.91667 14.8313 4.48267 14.8313C2.7902 14.8311 1.41821 13.4594 1.41821 11.7668V8.23363C1.41821 6.54111 2.7902 5.16843 4.48267 5.1682L4.64478 5.16039C5.02003 5.12526 5.37552 4.96881 5.65552 4.71215L7.87231 2.67992L7.9895 2.58031C9.22237 1.60902 11.0813 2.47773 11.0813 4.09203V15.9084Z"></path></svg></span></button><span class="" data-state="closed"><button class="cursor-pointer text-token-text-secondary hover:bg-token-bg-secondary touch:px-2.5 h-[30px] rounded-md px-1.5" aria-label="Switch model" type="button" id="radix-«r11h»" aria-haspopup="menu" aria-expanded="false" data-state="closed"><div class="flex items-center"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M3.502 16.6663V13.3333C3.502 12.9661 3.79977 12.6683 4.16704 12.6683H7.50004L7.63383 12.682C7.93691 12.7439 8.16508 13.0119 8.16508 13.3333C8.16508 13.6547 7.93691 13.9227 7.63383 13.9847L7.50004 13.9984H5.47465C6.58682 15.2249 8.21842 16.0013 10 16.0013C13.06 16.0012 15.5859 13.711 15.9551 10.7513L15.9854 10.6195C16.0845 10.3266 16.3785 10.1334 16.6973 10.1732C17.0617 10.2186 17.3198 10.551 17.2745 10.9154L17.2247 11.2523C16.6301 14.7051 13.6224 17.3313 10 17.3314C8.01103 17.3314 6.17188 16.5383 4.83208 15.2474V16.6663C4.83208 17.0335 4.53411 17.3311 4.16704 17.3314C3.79977 17.3314 3.502 17.0336 3.502 16.6663ZM4.04497 9.24935C3.99936 9.61353 3.66701 9.87178 3.30278 9.8265C2.93833 9.78105 2.67921 9.44876 2.72465 9.08431L4.04497 9.24935ZM10 2.66829C11.9939 2.66833 13.8372 3.46551 15.1778 4.76204V3.33333C15.1778 2.96616 15.4757 2.66844 15.8428 2.66829C16.2101 2.66829 16.5079 2.96606 16.5079 3.33333V6.66634C16.5079 7.03361 16.2101 7.33138 15.8428 7.33138H12.5098C12.1425 7.33138 11.8448 7.03361 11.8448 6.66634C11.8449 6.29922 12.1426 6.0013 12.5098 6.0013H14.5254C13.4133 4.77488 11.7816 3.99841 10 3.99837C6.93998 3.99837 4.41406 6.28947 4.04497 9.24935L3.38481 9.16634L2.72465 9.08431C3.17574 5.46702 6.26076 2.66829 10 2.66829Z"></path></svg><svg width="16" height="16" viewBox="0 0 16 16" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon-sm"><path d="M12.1338 5.94433C12.3919 5.77382 12.7434 5.80202 12.9707 6.02929C13.1979 6.25656 13.2261 6.60807 13.0556 6.8662L12.9707 6.9707L8.47067 11.4707C8.21097 11.7304 7.78896 11.7304 7.52926 11.4707L3.02926 6.9707L2.9443 6.8662C2.77379 6.60807 2.80199 6.25656 3.02926 6.02929C3.25653 5.80202 3.60804 5.77382 3.86617 5.94433L3.97067 6.02929L7.99996 10.0586L12.0293 6.02929L12.1338 5.94433Z"></path></svg></div></button></span></div></div></div></div></div></div></div></article><div aria-hidden="true" data-edge="true" class="pointer-events-none h-px w-px"></div><!--EndFragment-->
</body>

<html>
<body>
<!--StartFragment--><h2 data-start="218" data-end="299">🎯 <strong data-start="224" data-end="299">SAS Viya – Cloud-Native Analytics Platform: Architecture Overview Slide</strong></h2>
<hr data-start="301" data-end="304">
<h3 data-start="306" data-end="331">🟣 <strong data-start="313" data-end="329">Slide Title:</strong></h3>
<p data-start="332" data-end="380"><strong data-start="332" data-end="380">SAS Viya Integration &amp; Security Architecture</strong></p>
<hr data-start="382" data-end="385">
<h3 data-start="387" data-end="426">🧱 <strong data-start="394" data-end="426">Section 1: What is SAS Viya?</strong></h3>
<ul data-start="427" data-end="711">
<li data-start="427" data-end="514">
<p data-start="429" data-end="514"><strong data-start="429" data-end="464">Cloud-native analytics platform</strong> hosted in Microsoft Azure (SAS-managed tenant).</p>
</li>
<li data-start="515" data-end="555">
<p data-start="517" data-end="555">Replaces legacy on-prem SAS by 2028.</p>
</li>
<li data-start="556" data-end="628">
<p data-start="558" data-end="628">Offers scalable machine learning, data science, and AI capabilities.</p>
</li>
<li data-start="629" data-end="711">
<p data-start="631" data-end="711">Hosted as a <strong data-start="643" data-end="668">Managed Service (HMS)</strong> with no direct access to infrastructure.</p>
</li>
</ul>
<hr data-start="713" data-end="716">
<h3 data-start="718" data-end="765">🔐 <strong data-start="725" data-end="765">Section 2: Security &amp; Identity Model</strong></h3>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
Feature | Description
-- | --
Entra Tenant Model | Hosted in a separate SAS Entra tenant
Identity Access | Requires B2B or cross-tenant trust for integration with Private systems
Token Flow | Likely uses app-based or delegated access tokens between services
Authentication Protocols | OAuth2 / OpenID Connect (via MSAL or SAS-native integration)
Conditional Access & Logging | Managed via Private tenant for inbound requests

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button aria-label="Copy Table" class="hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="2241" data-end="2244">
<h3 data-start="2246" data-end="2293">📆 <strong data-start="2253" data-end="2293">Section 4: Timeline &amp; Key Milestones</strong></h3>
<ul data-start="2294" data-end="2466">
<li data-start="2294" data-end="2362">
<p data-start="2296" data-end="2362"><strong data-start="2296" data-end="2309">June 2025</strong> – Initial model risk management capability go-live</p>
</li>
<li data-start="2363" data-end="2418">
<p data-start="2365" data-end="2418"><strong data-start="2365" data-end="2378">2026–2027</strong> – Full SAS workload migration to Viya</p>
</li>
<li data-start="2419" data-end="2466">
<p data-start="2421" data-end="2466"><strong data-start="2421" data-end="2429">2028</strong> – On-prem SAS fully decommissioned</p>
</li>
</ul>
<hr data-start="2468" data-end="2471">
<h3 data-start="2473" data-end="2520">📌 <strong data-start="2480" data-end="2520">Section 5: Security Actions Required</strong></h3>
<ul data-start="2521" data-end="2700">
<li data-start="2521" data-end="2573">
<p data-start="2523" data-end="2573">Cross-tenant access reviews (inbound &amp; outbound)</p>
</li>
<li data-start="2574" data-end="2616">
<p data-start="2576" data-end="2616">App registration and token flow design</p>
</li>
<li data-start="2617" data-end="2656">
<p data-start="2619" data-end="2656">Conditional access policy alignment</p>
</li>
<li data-start="2657" data-end="2700">
<p data-start="2659" data-end="2700">Monitoring and audit logging enablement</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>
</html>

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/76a13aef-7aee-45fe-842a-ecd4928c29e3" />
