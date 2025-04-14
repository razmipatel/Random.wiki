<html>
<body>
<!--StartFragment--><h2 data-start="254" data-end="293" class="">🔍 What is Sauce Labs SourceConnect?</h2>
<p data-start="295" data-end="468" class=""><strong data-start="295" data-end="312">SourceConnect</strong> is a secure tunneling solution from <strong data-start="349" data-end="363">Sauce Labs</strong>, used to test applications that are behind firewalls or otherwise inaccessible from the public internet.</p>
<p data-start="470" data-end="716" class="">It allows the Sauce Labs infrastructure to <strong data-start="513" data-end="568">securely access private apps, APIs, or environments</strong> hosted within your network or cloud. It establishes a secure tunnel from your environment (Azure in this case) to Sauce Labs’ cloud infrastructure.</p>
<hr data-start="718" data-end="721" class="">
<h2 data-start="723" data-end="779" class="">✅ Core Solution Requirements (from your architecture)</h2>
<p data-start="781" data-end="874" class="">You’re deploying <strong data-start="798" data-end="844">both SauceConnect Client and Report Portal</strong> in Azure across environments:</p>
<ul data-start="875" data-end="1318">
<li data-start="875" data-end="945" class="">
<p data-start="877" data-end="945" class="">Must be available in Dev, Test, Pre-Prod (optional), and Production.</p>
</li>
<li data-start="946" data-end="990" class="">
<p data-start="948" data-end="990" class="">Must be containerized (Docker/Kubernetes).</p>
</li>
<li data-start="991" data-end="1049" class="">
<p data-start="993" data-end="1049" class="">Requires high bandwidth (1Gbps) for SauceConnect Client.</p>
</li>
<li data-start="1050" data-end="1205" class="">
<p data-start="1052" data-end="1072" class="">Report Portal needs:</p>
<ul data-start="1075" data-end="1205">
<li data-start="1075" data-end="1133" class="">
<p data-start="1077" data-end="1133" class="">Long-term storage (3-6 months active, 2 years archival).</p>
</li>
<li data-start="1136" data-end="1157" class="">
<p data-start="1138" data-end="1157" class="">SSO (via Entra ID).</p>
</li>
<li data-start="1160" data-end="1179" class="">
<p data-start="1162" data-end="1179" class="">Jira integration.</p>
</li>
<li data-start="1182" data-end="1205" class="">
<p data-start="1184" data-end="1205" class="">CI/CD data ingestion.</p>
</li>
</ul>
</li>
<li data-start="1206" data-end="1318" class="">
<p data-start="1208" data-end="1224" class="">Must connect to:</p>
<ul data-start="1227" data-end="1318">
<li data-start="1227" data-end="1261" class="">
<p data-start="1229" data-end="1261" class="">SauceConnect Server (for tunnel)</p>
</li>
<li data-start="1264" data-end="1318" class="">
<p data-start="1266" data-end="1318" class="">Azure Front Door (for traffic to systems under test)</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1320" data-end="1323" class="">
<h2 data-start="1325" data-end="1360" class="">🧩 Deployment Options You Shared</h2>
<h3 data-start="1362" data-end="1410" class=""><strong data-start="1366" data-end="1410">Option 1: AKS (Azure Kubernetes Service)</strong></h3>
<ul data-start="1411" data-end="1621">
<li data-start="1411" data-end="1457" class="">
<p data-start="1413" data-end="1457" class="">Containers deployed and orchestrated in AKS.</p>
</li>
<li data-start="1458" data-end="1504" class="">
<p data-start="1460" data-end="1504" class="">Egress routing controlled via Azure Gateway.</p>
</li>
<li data-start="1505" data-end="1532" class="">
<p data-start="1507" data-end="1532" class="">Namespaces for isolation.</p>
</li>
<li data-start="1533" data-end="1574" class="">
<p data-start="1535" data-end="1574" class="">Ingress secured and traffic restricted.</p>
</li>
<li data-start="1575" data-end="1621" class="">
<p data-start="1577" data-end="1621" class="">VPN needed to access internal Report Portal.</p>
</li>
</ul>
<h3 data-start="1623" data-end="1661" class=""><strong data-start="1627" data-end="1661">Option 2: Dockerised Azure VMs</strong></h3>
<ul data-start="1662" data-end="1863">
<li data-start="1662" data-end="1708" class="">
<p data-start="1664" data-end="1708" class="">Docker containers hosted in Azure Linux VMs.</p>
</li>
<li data-start="1709" data-end="1755" class="">
<p data-start="1711" data-end="1755" class="">Manual container orchestration and patching.</p>
</li>
<li data-start="1756" data-end="1798" class="">
<p data-start="1758" data-end="1798" class="">Same routing via Azure Gateway required.</p>
</li>
<li data-start="1799" data-end="1825" class="">
<p data-start="1801" data-end="1825" class="">VPN access still needed.</p>
</li>
<li data-start="1826" data-end="1863" class="">
<p data-start="1828" data-end="1863" class="">Slightly simpler but less scalable.</p>
</li>
</ul>
<hr data-start="1865" data-end="1868" class="">
<h2 data-start="1870" data-end="1945" class="">🔐 SECURITY &amp; IDENTITY: Azure-Wide Breakdown (esp. Across Subscriptions)</h2>
<p data-start="1947" data-end="2053" class="">Let’s now dig into what you need to consider <strong data-start="1992" data-end="2031">across multiple Azure subscriptions</strong>, organized by domain:</p>
<hr data-start="2055" data-end="2058" class="">
<h3 data-start="2060" data-end="2102" class="">1. <strong data-start="2067" data-end="2102">Network &amp; Connectivity Security</strong></h3>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
Concern | Solution | Multi-Subscription Impact
-- | -- | --
Egress control for SourceConnect | Use Azure Firewall or User Defined Routes (UDRs) to ensure traffic is routed securely to Sauce Labs and back | Must be configured per subscription. Use Azure Policy and Firewall Manager for centralized control.
FrontDoor integration | Ensure traffic is routed back properly for systems under test | If test systems span subscriptions, use Private Link and Global VNet Peering
Ingress and VPN access | Internal access to Report Portal via VPN | Use Azure Bastion or Point-to-Site VPN per VNet. Use Hub-and-Spoke architecture to centralize ingress.
Isolation of environments | Use separate AKS namespaces or different clusters per environment | Align these with subscriptions/environments (Dev/Test/Prod) for clear separation. Use Azure Landing Zones as a baseline.

</div></div>
<hr data-start="5384" data-end="5387" class="">
<h2 data-start="5389" data-end="5440" class="">🏗 Recommended Architecture Across Subscriptions</h2>
<h3 data-start="5442" data-end="5510" class="">Option: <strong data-start="5454" data-end="5510">Hub &amp; Spoke Model with Centralized Security Controls</strong></h3>
<pre class="overflow-visible!" data-start="5512" data-end="6151"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">plaintext</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-plaintext"><span><span>                   [Entra ID Tenant]
                         |
      +------------------+------------------+
      |                                     |
[Sub A: Dev/Test]                  [Sub B: Prod/Pre-Prod]
      |                                     |
 [AKS Cluster A]                       [AKS Cluster B]
 [Key Vault A]                         [Key Vault B]
 [Blob Storage A]                      [Blob Storage B]
      |                                     |
     VPN                                Azure Firewall
      |                                     |
  [Shared Azure Log Analytics Workspace + Sentinel]
</span></span></code></div></div></pre>
<p data-start="6153" data-end="6178" class=""><strong data-start="6153" data-end="6178">Centralized Controls:</strong></p>
<ul data-start="6179" data-end="6251">
<li data-start="6179" data-end="6251" class="">
<p data-start="6181" data-end="6251" class="">Azure Policy, Defender, Sentinel, RBAC templates, Identity Management.</p>
</li>
</ul>
<hr data-start="6253" data-end="6256" class="">
<h2 data-start="6258" data-end="6291" class="">🧠 Strategic Questions for You</h2>
<ol data-start="6293" data-end="6646">
<li data-start="6293" data-end="6385" class="">
<p data-start="6296" data-end="6385" class="">Do you want <strong data-start="6308" data-end="6349">centralized identity + policy control</strong>, or fully autonomous subscriptions?</p>
</li>
<li data-start="6386" data-end="6486" class="">
<p data-start="6389" data-end="6486" class="">Will these environments connect to <strong data-start="6424" data-end="6443">shared services</strong> (e.g., CI/CD pipelines, shared databases)?</p>
</li>
<li data-start="6487" data-end="6561" class="">
<p data-start="6490" data-end="6561" class="">How many concurrent tunnels or test sessions will SauceConnect support?</p>
</li>
<li data-start="6562" data-end="6646" class="">
<p data-start="6565" data-end="6646" class="">Is containerized deployment (AKS) a long-term goal, or are you bridging from VMs?</p>
</li>
</ol>
<!--EndFragment-->
</body>
</html>