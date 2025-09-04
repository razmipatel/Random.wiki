<html>
<body>
<!--StartFragment--><article class="text-token-text-primary w-full focus:outline-none scroll-mt-[calc(var(--header-height)+min(200px,max(70px,20svh)))]" tabindex="-1" dir="auto" data-turn-id="d93a8938-d7ba-418d-8222-1b2545acecfc" data-testid="conversation-turn-2" data-scroll-anchor="false" data-turn="assistant"><div class="text-base my-auto mx-auto [--thread-content-margin:--spacing(4)] @[37rem]:[--thread-content-margin:--spacing(6)] @[72rem]:[--thread-content-margin:--spacing(16)] px-(--thread-content-margin)"><div class="[--thread-content-max-width:32rem] @[34rem]:[--thread-content-max-width:40rem] @[64rem]:[--thread-content-max-width:48rem] mx-auto max-w-(--thread-content-max-width) flex-1 group/turn-messages focus-visible:outline-hidden relative flex w-full min-w-0 flex-col agent-turn" tabindex="-1"><div class="flex max-w-full flex-col grow"><div data-message-author-role="assistant" data-message-id="000aab29-68c0-48a2-b31d-ed3c3b01e24b" dir="auto" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal [.text-message+&amp;]:mt-5" data-message-model-slug="gpt-5"><div class="flex w-full flex-col gap-1 empty:hidden first:pt-[3px]"><div class="markdown prose dark:prose-invert w-full break-words dark markdown-new-styling"><h3 data-start="97" data-end="124"><strong data-start="101" data-end="124">Purpose of the Call</strong></h3>
<ul data-start="125" data-end="399">
<li data-start="125" data-end="240">
<p data-start="127" data-end="240">Review feasibility and options for enabling <strong data-start="171" data-end="212">secure access to production resources</strong> for DBAs and other teams.</p>
</li>
<li data-start="241" data-end="329">
<p data-start="243" data-end="329">Compare approaches (on-prem jump servers vs Azure-hosted jump servers with Bastion).</p>
</li>
<li data-start="330" data-end="399">
<p data-start="332" data-end="399">Identify support model, security, and operational considerations.</p>
</li>
</ul>
<hr data-start="401" data-end="404">
<h3 data-start="406" data-end="437"><strong data-start="410" data-end="437">Requirements Identified</strong></h3>
<ul data-start="438" data-end="902">
<li data-start="438" data-end="522">
<p data-start="440" data-end="522">Secure access for DBAs and teams to production workloads (SQL, other resources).</p>
</li>
<li data-start="523" data-end="600">
<p data-start="525" data-end="600">Integration with <strong data-start="542" data-end="558">CyberArk PSM</strong>, MFA (Ping ID), and Just-in-Time (PIM).</p>
</li>
<li data-start="601" data-end="672">
<p data-start="603" data-end="672">Session recording, hardened images, no public IPs, MFA enforcement.</p>
</li>
<li data-start="673" data-end="723">
<p data-start="675" data-end="723">File transfer support (OneDrive, file shares).</p>
</li>
<li data-start="724" data-end="769">
<p data-start="726" data-end="769">High availability and controlled updates.</p>
</li>
<li data-start="770" data-end="844">
<p data-start="772" data-end="844">Segregation, tenant restrictions, and prevention of data exfiltration.</p>
</li>
<li data-start="845" data-end="902">
<p data-start="847" data-end="902">Ability for teams to install/manage required tooling.</p>
</li>
</ul>
<hr data-start="904" data-end="907">
<h3 data-start="909" data-end="934"><strong data-start="913" data-end="934">Options Discussed</strong></h3>
<p data-start="935" data-end="981"><strong data-start="935" data-end="979">Option A – Existing On-Prem Jump Servers</strong></p>
<ul data-start="982" data-end="1258">
<li data-start="982" data-end="1022">
<p data-start="984" data-end="1022">Already used by Identity, O365, HCL.</p>
</li>
<li data-start="1023" data-end="1072">
<p data-start="1025" data-end="1072">Accessible via Tech VDI → CyberArk PSM → RDP.</p>
</li>
<li data-start="1073" data-end="1110">
<p data-start="1075" data-end="1110">File transfers via mapped drives.</p>
</li>
<li data-start="1111" data-end="1180">
<p data-start="1113" data-end="1180">Lower cost, follows established patterns, uses existing patching.</p>
</li>
<li data-start="1181" data-end="1258">
<p data-start="1183" data-end="1258">Cons: Shared jump hosts, session not sandboxed, file transfer cumbersome.</p>
</li>
</ul>
<p data-start="1260" data-end="1305"><strong data-start="1260" data-end="1303">Option B – Azure Jump Servers + Bastion</strong></p>
<ul data-start="1306" data-end="1652">
<li data-start="1306" data-end="1376">
<p data-start="1308" data-end="1376">Azure-based Windows jump servers, accessed via Bastion in browser.</p>
</li>
<li data-start="1377" data-end="1433">
<p data-start="1379" data-end="1433">Managed through Entra ID groups (admin/user access).</p>
</li>
<li data-start="1434" data-end="1493">
<p data-start="1436" data-end="1493">Pros: Modern auth, JIT access, no inbound RDP exposure.</p>
</li>
<li data-start="1494" data-end="1580">
<p data-start="1496" data-end="1580">Cons: Bastion <strong data-start="1510" data-end="1560">does not support Entra ID auth for Windows RDP</strong> (only Linux SSH).</p>
</li>
<li data-start="1581" data-end="1652">
<p data-start="1583" data-end="1652">Higher cost, patching/HA responsibilities, more design work needed.</p>
</li>
</ul>
<p data-start="1654" data-end="1686"><strong data-start="1654" data-end="1684">Alternative Considerations</strong></p>
<ul data-start="1687" data-end="2077">
<li data-start="1687" data-end="1771">
<p data-start="1689" data-end="1771">Azure Virtual Desktop (AVD) for flexible, per-team desktops with custom tooling.</p>
</li>
<li data-start="1772" data-end="1824">
<p data-start="1774" data-end="1824">Windows 365 dismissed (too rigid, fixed images).</p>
</li>
<li data-start="1825" data-end="1912">
<p data-start="1827" data-end="1912">Dedicated jump servers per function/team in Azure, hybrid-joined, patched via MECM.</p>
</li>
<li data-start="1913" data-end="2077">
<p data-start="1915" data-end="1935">Support model key:</p>
<ul data-start="1938" data-end="2077">
<li data-start="1938" data-end="1992">
<p data-start="1940" data-end="1992">If <strong data-start="1943" data-end="1956">server OS</strong> → teams own patching and tooling.</p>
</li>
<li data-start="1995" data-end="2077">
<p data-start="1997" data-end="2077">If <strong data-start="2000" data-end="2030">client OS (Windows 11/AVD)</strong> → could be HCL-supported like existing VDIs.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2079" data-end="2082">
<h3 data-start="2084" data-end="2111"><strong data-start="2088" data-end="2111">Key Concerns Raised</strong></h3>
<ul data-start="2112" data-end="2487">
<li data-start="2112" data-end="2216">
<p data-start="2114" data-end="2216">Risk of creating a <strong data-start="2133" data-end="2158">“mini desktop estate”</strong> requiring support (session resets, malware, licensing).</p>
</li>
<li data-start="2217" data-end="2286">
<p data-start="2219" data-end="2286">Bastion’s lack of Entra ID support for Windows makes it unviable.</p>
</li>
<li data-start="2287" data-end="2359">
<p data-start="2289" data-end="2359">Support ownership unclear (Windows team vs HCL vs teams themselves).</p>
</li>
<li data-start="2360" data-end="2418">
<p data-start="2362" data-end="2418">Teams need flexibility to install/manage varied tools.</p>
</li>
<li data-start="2419" data-end="2487">
<p data-start="2421" data-end="2487">Security concerns over credentials being left on shared systems.</p>
</li>
</ul>
<hr data-start="2489" data-end="2492">
<h3 data-start="2494" data-end="2531"><strong data-start="2498" data-end="2531">Agreed Direction / Next Steps</strong></h3>
<ol data-start="2532" data-end="3246">
<li data-start="2532" data-end="2621">
<p data-start="2535" data-end="2621"><strong data-start="2535" data-end="2555">Discount Bastion</strong> – not feasible due to missing Entra ID integration for Windows.</p>
</li>
<li data-start="2622" data-end="2856">
<p data-start="2625" data-end="2650"><strong data-start="2625" data-end="2647">Preferred Approach</strong>:</p>
<ul data-start="2654" data-end="2856">
<li data-start="2654" data-end="2729">
<p data-start="2656" data-end="2729">Deploy <strong data-start="2663" data-end="2692">Azure-hosted jump servers</strong> (likely server OS, hybrid joined).</p>
</li>
<li data-start="2733" data-end="2797">
<p data-start="2735" data-end="2797">Integrated with CyberArk, CrowdStrike, firewalled/segmented.</p>
</li>
<li data-start="2801" data-end="2856">
<p data-start="2803" data-end="2856">Teams responsible for application-level management.</p>
</li>
</ul>
</li>
<li data-start="2857" data-end="2959">
<p data-start="2860" data-end="2959"><strong data-start="2860" data-end="2874">Option 1A:</strong> Server OS jump servers in Azure (continuation of today’s model, but cloud-hosted).</p>
</li>
<li data-start="2960" data-end="3060">
<p data-start="2963" data-end="3060"><strong data-start="2963" data-end="2977">Option 1B:</strong> Client OS / AVD solution supported by HCL (if accepted as Desktop-as-a-Service).</p>
</li>
<li data-start="3061" data-end="3246">
<p data-start="3064" data-end="3125">Escalate to <strong data-start="3076" data-end="3084">Mark</strong> to confirm whether DaaS/AVD is viable.</p>
<ul data-start="3129" data-end="3246">
<li data-start="3129" data-end="3174">
<p data-start="3131" data-end="3174">If <strong data-start="3134" data-end="3141">yes</strong> → pursue AVD with HCL support.</p>
</li>
<li data-start="3178" data-end="3246">
<p data-start="3180" data-end="3246">If <strong data-start="3183" data-end="3189">no</strong> → fallback to server OS jump servers managed by teams.</p>
</li>
</ul>
</li>
</ol>
<hr data-start="3248" data-end="3251">
<p data-start="3253" data-end="3273">✅ <strong data-start="3255" data-end="3270">Bottom line</strong>:</p>
<ul data-start="3274" data-end="3458">
<li data-start="3274" data-end="3303">
<p data-start="3276" data-end="3303"><strong data-start="3276" data-end="3301">Bastion is ruled out.</strong></p>
</li>
<li data-start="3304" data-end="3399">
<p data-start="3306" data-end="3399"><strong data-start="3306" data-end="3397">Decision is between Azure server OS jump servers (team-managed) vs AVD (HCL-supported).</strong></p>
</li>
<li data-start="3400" data-end="3458">
<p data-start="3402" data-end="3458">Needs leadership alignment (Mark) before final design.</p>
</li>
</ul>
<hr data-start="3460" data-end="3463">
<p data-start="3465" data-end="3622" data-is-last-node="" data-is-only-node="">Would you like me to draft this into a <strong data-start="3504" data-end="3579">concise decision paper format (with pros/cons table and recommendation)</strong> so you can circulate it back to the group?</p></div></div></div></div><div class="flex min-h-[46px] justify-start"></div></div></div></article><article class="text-token-text-primary w-full focus:outline-none scroll-mt-(--header-height)" tabindex="-1" dir="auto" data-turn-id="2c9dfde0-fc69-4b45-b872-eb5493f1fb22" data-testid="conversation-turn-3" data-scroll-anchor="false" data-turn="user"><h5 class="sr-only">You said:</h5><div class="text-base my-auto mx-auto pt-12 [--thread-content-margin:--spacing(4)] @[37rem]:[--thread-content-margin:--spacing(6)] @[72rem]:[--thread-content-margin:--spacing(16)] px-(--thread-content-margin)"><div class="[--thread-content-max-width:32rem] @[34rem]:[--thread-content-max-width:40rem] @[64rem]:[--thread-content-max-width:48rem] mx-auto max-w-(--thread-content-max-width) flex-1 group/turn-messages focus-visible:outline-hidden relative flex w-full min-w-0 flex-col" tabindex="-1"><div class="flex max-w-full flex-col grow"><div data-message-author-role="user" data-message-id="2c9dfde0-fc69-4b45-b872-eb5493f1fb22" dir="auto" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal [.text-message+&amp;]:mt-5"><div class="flex w-full flex-col gap-1 empty:hidden items-end rtl:items-start"><div class="user-message-bubble-color relative max-w-[var(--user-chat-width,70%)] rounded-[18px] px-4 py-1.5 data-[multiline]:py-3"><div class="whitespace-pre-wrap">yes please</div></div></div></div></div><div class="flex justify-end"></div></div></div></article><article class="text-token-text-primary w-full focus:outline-none scroll-mt-[calc(var(--header-height)+min(200px,max(70px,20svh)))]" tabindex="-1" dir="auto" data-turn-id="5031837a-8881-4721-9d53-16f45f1868fa" data-testid="conversation-turn-4" data-scroll-anchor="false" data-turn="assistant"><h6 class="sr-only">ChatGPT said:</h6><div class="text-base my-auto mx-auto [--thread-content-margin:--spacing(4)] @[37rem]:[--thread-content-margin:--spacing(6)] @[72rem]:[--thread-content-margin:--spacing(16)] px-(--thread-content-margin)"><div class="[--thread-content-max-width:32rem] @[34rem]:[--thread-content-max-width:40rem] @[64rem]:[--thread-content-max-width:48rem] mx-auto max-w-(--thread-content-max-width) flex-1 group/turn-messages focus-visible:outline-hidden relative flex w-full min-w-0 flex-col agent-turn" tabindex="-1"><div class="flex max-w-full flex-col grow"><div data-message-author-role="assistant" data-message-id="14ab6161-7bad-4440-ab49-04283c619d51" dir="auto" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal [.text-message+&amp;]:mt-5" data-message-model-slug="gpt-5"><div class="flex w-full flex-col gap-1 empty:hidden first:pt-[3px]"><div class="markdown prose dark:prose-invert w-full break-words dark markdown-new-styling"><p data-start="0" data-end="87">Got it 👍 — here’s a <strong data-start="21" data-end="53">concise decision paper draft</strong> you can circulate to the group:</p>
<hr data-start="89" data-end="92">
<h1 data-start="94" data-end="150"><strong data-start="96" data-end="150">Decision Paper – Azure Jump Servers (J7MP Servers)</strong></h1>
<h2 data-start="152" data-end="168"><strong data-start="155" data-end="166">Purpose</strong></h2>
<p data-start="169" data-end="311">To agree on a secure, supportable design pattern for enabling DBA and infrastructure teams to access production workloads and Azure resources.</p>
<hr data-start="313" data-end="316">
<h2 data-start="318" data-end="337"><strong data-start="321" data-end="337">Requirements</strong></h2>
<ul data-start="338" data-end="760">
<li data-start="338" data-end="383">
<p data-start="340" data-end="383">Secure access to production environments.</p>
</li>
<li data-start="384" data-end="461">
<p data-start="386" data-end="461">Integration with <strong data-start="403" data-end="419">CyberArk PSM</strong>, MFA (Ping ID), and PIM (Just-in-Time).</p>
</li>
<li data-start="462" data-end="537">
<p data-start="464" data-end="537">Session recording, hardened images, <strong data-start="500" data-end="517">no public IPs</strong>, MFA enforcement.</p>
</li>
<li data-start="538" data-end="594">
<p data-start="540" data-end="594">File transfer capability (OneDrive/internal shares).</p>
</li>
<li data-start="595" data-end="650">
<p data-start="597" data-end="650">Support for multiple teams and tooling flexibility.</p>
</li>
<li data-start="651" data-end="705">
<p data-start="653" data-end="705">High availability and controlled patching/updates.</p>
</li>
<li data-start="706" data-end="760">
<p data-start="708" data-end="760">Prevent data exfiltration via tenant restrictions.</p>
</li>
</ul>
<hr data-start="762" data-end="765">
<h2 data-start="767" data-end="792"><strong data-start="770" data-end="792">Options Considered</strong></h2>
<h3 data-start="794" data-end="858"><strong data-start="798" data-end="858">Option 1A – Azure Jump Servers (Server OS, Team-Managed)</strong></h3>
<ul data-start="859" data-end="1048">
<li data-start="859" data-end="895">
<p data-start="861" data-end="895">Azure-hosted Windows Server VMs.</p>
</li>
<li data-start="896" data-end="932">
<p data-start="898" data-end="932">Hybrid-joined, patched via MECM.</p>
</li>
<li data-start="933" data-end="1004">
<p data-start="935" data-end="1004">Integrated with CyberArk, CrowdStrike, Azure Firewall segmentation.</p>
</li>
<li data-start="1005" data-end="1048">
<p data-start="1007" data-end="1048">Teams install/manage their own tooling.</p>
</li>
</ul>
<p data-start="1050" data-end="1060"><strong data-start="1050" data-end="1058">Pros</strong></p>
<ul data-start="1061" data-end="1256">
<li data-start="1061" data-end="1114">
<p data-start="1063" data-end="1114">Follows existing enterprise pattern (low change).</p>
</li>
<li data-start="1115" data-end="1155">
<p data-start="1117" data-end="1155">Flexible for teams to install tools.</p>
</li>
<li data-start="1156" data-end="1199">
<p data-start="1158" data-end="1199">Integrated with current security stack.</p>
</li>
<li data-start="1200" data-end="1256">
<p data-start="1202" data-end="1256">Scalable per team/vertical or shared (DBA/midrange).</p>
</li>
</ul>
<p data-start="1258" data-end="1268"><strong data-start="1258" data-end="1266">Cons</strong></p>
<ul data-start="1269" data-end="1463">
<li data-start="1269" data-end="1338">
<p data-start="1271" data-end="1338">Creates a “mini desktop estate” → requires operational oversight.</p>
</li>
<li data-start="1339" data-end="1388">
<p data-start="1341" data-end="1388">Application/tooling patching burden on teams.</p>
</li>
<li data-start="1389" data-end="1463">
<p data-start="1391" data-end="1463">Potentially high support overhead for session resets, compliance, etc.</p>
</li>
</ul>
<hr data-start="1465" data-end="1468">
<h3 data-start="1470" data-end="1538"><strong data-start="1474" data-end="1538">Option 1B – Azure Virtual Desktop (Client OS, HCL-Supported)</strong></h3>
<ul data-start="1539" data-end="1712">
<li data-start="1539" data-end="1596">
<p data-start="1541" data-end="1596">Azure Virtual Desktop (AVD) multi-session Windows 11.</p>
</li>
<li data-start="1597" data-end="1637">
<p data-start="1599" data-end="1637">Supported by HCL like existing VDIs.</p>
</li>
<li data-start="1638" data-end="1712">
<p data-start="1640" data-end="1712">Users sign in with AAD/Entra accounts, local admin rights for tooling.</p>
</li>
</ul>
<p data-start="1714" data-end="1724"><strong data-start="1714" data-end="1722">Pros</strong></p>
<ul data-start="1725" data-end="1913">
<li data-start="1725" data-end="1759">
<p data-start="1727" data-end="1759">Dedicated support model (HCL).</p>
</li>
<li data-start="1760" data-end="1831">
<p data-start="1762" data-end="1831">Session resets, patching, and compliance offloaded to central team.</p>
</li>
<li data-start="1832" data-end="1880">
<p data-start="1834" data-end="1880">Flexible to install/manage required tooling.</p>
</li>
<li data-start="1881" data-end="1913">
<p data-start="1883" data-end="1913">Cleaner end-user experience.</p>
</li>
</ul>
<p data-start="1915" data-end="1925"><strong data-start="1915" data-end="1923">Cons</strong></p>
<ul data-start="1926" data-end="2094">
<li data-start="1926" data-end="1991">
<p data-start="1928" data-end="1991">Requires leadership approval to treat AVD as enterprise DaaS.</p>
</li>
<li data-start="1992" data-end="2043">
<p data-start="1994" data-end="2043">Cost may be higher than server OS jump servers.</p>
</li>
<li data-start="2044" data-end="2094">
<p data-start="2046" data-end="2094">Operational readiness may not yet be in place.</p>
</li>
</ul>
<hr data-start="2096" data-end="2099">
<h3 data-start="2101" data-end="2148"><strong data-start="2105" data-end="2148">Option 2 – Azure Jump Servers + Bastion</strong></h3>
<ul data-start="2149" data-end="2235">
<li data-start="2149" data-end="2235">
<p data-start="2151" data-end="2235"><strong data-start="2151" data-end="2165">Discounted</strong> – Bastion does not support Entra ID authentication for Windows RDP.</p>
</li>
</ul>
<hr data-start="2237" data-end="2240">
<h2 data-start="2242" data-end="2263"><strong data-start="2245" data-end="2263">Recommendation</strong></h2>
<ul data-start="2264" data-end="2491">
<li data-start="2264" data-end="2300">
<p data-start="2266" data-end="2300"><strong data-start="2266" data-end="2298">Discount Bastion (Option 2).</strong></p>
</li>
<li data-start="2301" data-end="2491">
<p data-start="2303" data-end="2324"><strong data-start="2303" data-end="2321">Preferred path</strong>:</p>
<ul data-start="2327" data-end="2491">
<li data-start="2327" data-end="2414">
<p data-start="2329" data-end="2414"><strong data-start="2329" data-end="2360">Option 1B (AVD / Client OS)</strong> if leadership (Mark) agrees to expand DaaS support.</p>
</li>
<li data-start="2417" data-end="2491">
<p data-start="2419" data-end="2491"><strong data-start="2419" data-end="2466">Fallback Option 1A (Server OS Jump Servers)</strong> if DaaS not supported.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2493" data-end="2496">
<h2 data-start="2498" data-end="2515"><strong data-start="2501" data-end="2515">Next Steps</strong></h2>
<ol data-start="2516" data-end="2948">
<li data-start="2516" data-end="2584">
<p data-start="2519" data-end="2584">Escalate to <strong data-start="2531" data-end="2539">Mark</strong> for decision on AVD vs server OS approach.</p>
</li>
<li data-start="2585" data-end="2656">
<p data-start="2588" data-end="2656">If AVD supported → engage HCL to define support model and rollout.</p>
</li>
<li data-start="2657" data-end="2751">
<p data-start="2660" data-end="2751">If not → proceed with <strong data-start="2682" data-end="2718">Azure-hosted server jump servers</strong> (hybrid joined, team-managed).</p>
</li>
<li data-start="2752" data-end="2948">
<p data-start="2755" data-end="2789">Document final design including:</p>
<ul data-start="2793" data-end="2948">
<li data-start="2793" data-end="2852">
<p data-start="2795" data-end="2852">Security integration (CyberArk, PIM, MFA, CrowdStrike).</p>
</li>
<li data-start="2856" data-end="2890">
<p data-start="2858" data-end="2890">Network/firewall segmentation.</p>
</li>
<li data-start="2894" data-end="2948">
<p data-start="2896" data-end="2948">Support model and responsibilities (teams vs HCL).</p>
</li>
</ul>
</li>
</ol>
<hr data-start="2950" data-end="2953">
<p data-start="2955" data-end="2975">✅ <strong data-start="2957" data-end="2972">Bottom Line</strong>:</p>
<ul data-start="2976" data-end="3144">
<li data-start="2976" data-end="3004">
<p data-start="2978" data-end="3004">Bastion is not feasible.</p>
</li>
<li data-start="3005" data-end="3089">
<p data-start="3007" data-end="3089">The decision is between <strong data-start="3031" data-end="3054">AVD (HCL-supported)</strong> vs <strong data-start="3058" data-end="3086">Server OS (team-managed)</strong>.</p>
</li>
<li data-start="3090" data-end="3144">
<p data-start="3092" data-end="3144">Requires leadership confirmation before build-out.</p>
</li>
</ul>
<hr data-start="3146" data-end="3149">
<p data-start="3151" data-end="3285" data-is-last-node="" data-is-only-node="">Would you like me to <strong data-start="3172" data-end="3226">add a one-page pros/cons comparison table (visual)</strong> so it’s easier for stakeholders like Mark to scan quickly?</p></div></div></div></div><div class="flex min-h-[46px] justify-start"></div></div></div></article><article class="text-token-text-primary w-full focus:outline-none scroll-mt-(--header-height)" tabindex="-1" dir="auto" data-turn-id="f2926543-7eb8-4f44-b30b-1b93113f4b58" data-testid="conversation-turn-5" data-scroll-anchor="false" data-turn="user"><h5 class="sr-only">You said:</h5><div class="text-base my-auto mx-auto pt-12 [--thread-content-margin:--spacing(4)] @[37rem]:[--thread-content-margin:--spacing(6)] @[72rem]:[--thread-content-margin:--spacing(16)] px-(--thread-content-margin)"><div class="[--thread-content-max-width:32rem] @[34rem]:[--thread-content-max-width:40rem] @[64rem]:[--thread-content-max-width:48rem] mx-auto max-w-(--thread-content-max-width) flex-1 group/turn-messages focus-visible:outline-hidden relative flex w-full min-w-0 flex-col" tabindex="-1"><div class="flex max-w-full flex-col grow"><div data-message-author-role="user" data-message-id="f2926543-7eb8-4f44-b30b-1b93113f4b58" dir="auto" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal [.text-message+&amp;]:mt-5"><div class="flex w-full flex-col gap-1 empty:hidden items-end rtl:items-start"><div class="user-message-bubble-color relative max-w-[var(--user-chat-width,70%)] rounded-[18px] px-4 py-1.5 data-[multiline]:py-3"><div class="whitespace-pre-wrap">yes please</div></div></div></div></div><div class="flex justify-end"></div></div></div></article><article class="text-token-text-primary w-full focus:outline-none scroll-mt-[calc(var(--header-height)+min(200px,max(70px,20svh)))]" tabindex="-1" dir="auto" data-turn-id="request-68b87ce1-73e0-8329-b0c6-d27b73932dea-2" data-testid="conversation-turn-6" data-scroll-anchor="true" data-turn="assistant"><h6 class="sr-only">ChatGPT said:</h6><div class="text-base my-auto mx-auto pb-10 [--thread-content-margin:--spacing(4)] @[37rem]:[--thread-content-margin:--spacing(6)] @[72rem]:[--thread-content-margin:--spacing(16)] px-(--thread-content-margin)"><div class="[--thread-content-max-width:32rem] @[34rem]:[--thread-content-max-width:40rem] @[64rem]:[--thread-content-max-width:48rem] mx-auto max-w-(--thread-content-max-width) flex-1 group/turn-messages focus-visible:outline-hidden relative flex w-full min-w-0 flex-col agent-turn" tabindex="-1"><div class="flex max-w-full flex-col grow"><div data-message-author-role="assistant" data-message-id="249340c1-2f90-442a-928b-7898537bc513" dir="auto" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal [.text-message+&amp;]:mt-5" data-message-model-slug="gpt-5"><div class="flex w-full flex-col gap-1 empty:hidden first:pt-[3px]"><div class="markdown prose dark:prose-invert w-full break-words dark markdown-new-styling"><p data-start="0" data-end="138">Perfect 👍 — here’s the <strong data-start="24" data-end="53">one-page comparison table</strong> you can drop straight into your decision paper or circulate as a standalone slide:</p>
<hr data-start="140" data-end="143">
<h1 data-start="145" data-end="184"><strong data-start="147" data-end="184">Jump Server Options – Pros &amp; Cons</strong></h1>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
Option | Description | Pros | Cons
-- | -- | -- | --
1A – Azure Jump Servers (Server OS, Team-Managed) | Azure-hosted Windows Server VMs, hybrid-joined, patched via MECM. Teams install/manage own tools. | - Follows existing enterprise pattern- Flexible (teams install tooling)- Integrated with CyberArk, CrowdStrike, Azure Firewall- Scalable per team or shared | - Creates “mini desktop estate”- Teams responsible for app/tooling patching- Higher support overhead (session resets, compliance)- Not centrally supported
1B – Azure Virtual Desktop (Client OS, HCL-Supported) | Azure Virtual Desktop (AVD) multi-session Windows 11, supported by HCL. Users get admin rights for tooling. | - Dedicated support model (HCL)- Patching, resets, compliance offloaded- Flexible tooling installs- Cleaner user experience | - Requires leadership approval (enterprise DaaS)- Potentially higher cost- May need operational readiness uplift
2 – Bastion | Azure Bastion with Entra ID auth. | - No inbound RDP exposure- Modern auth, JIT access | - Not supported for Windows RDP (only Linux SSH)- Higher cost & added complexity- Not viable

</div></div>
<hr data-start="1447" data-end="1450">
<p data-start="1452" data-end="1475">✅ <strong data-start="1454" data-end="1473">Recommendation:</strong></p>
<ul data-start="1476" data-end="1728">
<li data-start="1476" data-end="1567">
<p data-start="1478" data-end="1567"><strong data-start="1478" data-end="1491">Preferred</strong>: <strong data-start="1493" data-end="1528">Option 1B – AVD (HCL-supported)</strong>, if leadership (Mark) approves DaaS.</p>
</li>
<li data-start="1568" data-end="1651">
<p data-start="1570" data-end="1651"><strong data-start="1570" data-end="1582">Fallback</strong>: <strong data-start="1584" data-end="1630">Option 1A – Azure Jump Servers (Server OS)</strong>, managed by teams.</p>
</li>
<li data-start="1652" data-end="1728">
<p data-start="1654" data-end="1728"><strong data-start="1654" data-end="1668">Discounted</strong>: <strong data-start="1670" data-end="1692">Option 2 – Bastion</strong>, due to lack of Entra ID support.</p></li></ul></div></div></div></div></div></div></article><!--EndFragment-->
</body>
</html>