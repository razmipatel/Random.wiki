<html>
<body>
<!--StartFragment--><h2 data-start="0" data-end="21">Summary of updates</h2>
<ul data-start="22" data-end="1005">
<li data-start="22" data-end="160">
<p data-start="24" data-end="160"><strong data-start="24" data-end="34">Scope:</strong> Windows-only. Linux mentioned only to note portal-based Entra SSH is supported today. <span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://learn.microsoft.com/en-us/azure/bastion/bastion-connect-vm-ssh-linux?utm_source=chatgpt.com" target="_blank" rel="noopener" alt="https://learn.microsoft.com/en-us/azure/bastion/bastion-connect-vm-ssh-linux?utm_source=chatgpt.com" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between overflow-hidden"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span></span></span></a></span></span></p>
</li>
<li data-start="161" data-end="385">
<p data-start="163" data-end="385"><strong data-start="163" data-end="182">Key constraint:</strong> <strong data-start="183" data-end="267">Azure Bastion portal does not support Entra (AAD) authentication for Windows RDP</strong>. Entra auth for Windows works <strong data-start="298" data-end="344">only via Bastion Native Client (Azure CLI)</strong>. <span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://learn.microsoft.com/en-us/azure/bastion/bastion-faq?utm_source=chatgpt.com" target="_blank" rel="noopener" alt="https://learn.microsoft.com/en-us/azure/bastion/bastion-faq?utm_source=chatgpt.com" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span><span class="-me-1 flex h-full items-center rounded-full px-1 text-[#8F8F8F]">+1</span></span></span></a></span></span></p>
</li>
<li data-start="386" data-end="799">
<p data-start="388" data-end="799"><strong data-start="388" data-end="399">Impact:</strong> With <strong data-start="405" data-end="466">AZZ accounts vaulted in CyberArk (no password disclosure)</strong> and tooling already on traditional jump servers, <strong data-start="516" data-end="538">Option 2 (Bastion)</strong> does <strong data-start="544" data-end="551">not</strong> satisfy the Windows jump-server use case via the portal. Native Client is possible but adds dependency on Azure CLI and correct VM Entra configuration (e.g., AADLogin for Windows + VM User/Admin Login RBAC). <span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://learn.microsoft.com/en-us/azure/bastion/native-client?utm_source=chatgpt.com" target="_blank" rel="noopener" alt="https://learn.microsoft.com/en-us/azure/bastion/native-client?utm_source=chatgpt.com" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span><span class="-me-1 flex h-full items-center rounded-full px-1 text-[#8F8F8F]">+1</span></span></span></a></span></span></p>
</li>
<li data-start="800" data-end="1005">
<p data-start="802" data-end="1005"><strong data-start="802" data-end="830">Recommendation/Decision:</strong> Proceed with <strong data-start="844" data-end="883">Option 1 – Traditional Jump Servers</strong> as the authoritative path for Windows administration. Keep <strong data-start="943" data-end="955">Option 2</strong> as <strong data-start="959" data-end="981">future/conditional</strong> (Native Client only).</p>
</li>
</ul>
<hr data-start="1007" data-end="1010">
<h1 data-start="1012" data-end="1030">Updated Document</h1>
<h2 data-start="1032" data-end="1045">Background</h2>
<p data-start="1046" data-end="1231">Access to Pre-production and Production systems in the ELZ requires the use of <strong data-start="1125" data-end="1152">AZZ privileged accounts</strong> stored in <strong data-start="1163" data-end="1175">CyberArk</strong>, accessed via the <strong data-start="1194" data-end="1230">Privileged Session Manager (PSM)</strong>.</p>
<p data-start="1233" data-end="1282">Once signed into the PSM, users have two options:</p>
<ol data-start="1283" data-end="1506">
<li data-start="1283" data-end="1363">
<p data-start="1286" data-end="1363"><strong data-start="1286" data-end="1293">RDP</strong> to an internal <strong data-start="1309" data-end="1338">domain-joined jump server</strong> using the AZZ account.</p>
</li>
<li data-start="1364" data-end="1506">
<p data-start="1367" data-end="1506">Use the <strong data-start="1375" data-end="1394">Chrome MultiURL</strong> browser, a custom-developed browser that automatically signs the user into Azure/Entra ID with the AZZ account.</p>
</li>
</ol>
<p data-start="1508" data-end="1712">CyberArk manages the storage and rotation of passwords, ensuring that admins never have visibility of the credentials. This also means that outside of the two options above the AZZ account cannot be used.</p>
<p data-start="1714" data-end="1897">Please see <strong data-start="1725" data-end="1826">Separation of M365 Privileged Accounts- HLD v1.5 - Separation of M365 Admins Access - AIB IT WIKI</strong> for further details on how AZZ accounts are accessed through CyberArk.</p>
<p data-start="1899" data-end="2269"><strong data-start="1899" data-end="1913">Challenge:</strong> Users on Tech VDIs can install required tooling (e.g., SQL Server Management Studio (SSMS), PowerShell) for managing Azure resources. However, when accessing Pre-Production and Production resources using AZZ accounts through PSM they are limited to the two options above. This creates an operational blocker for DBAs, Infrastructure, and Operations teams.</p>
<p data-start="2271" data-end="2389">We need to evaluate jump server access models that balance security, tooling availability, and operational efficiency.</p>
<blockquote data-start="2391" data-end="2651">
<p data-start="2393" data-end="2651"><strong data-start="2393" data-end="2423">Scope note (Windows only):</strong> Azure Bastion supports Entra authentication <strong data-start="2468" data-end="2485">in the portal</strong> for <strong data-start="2490" data-end="2505">Linux (SSH)</strong>, not for Windows RDP. Windows with Entra authentication requires the <strong data-start="2575" data-end="2612">Bastion Native Client (Azure CLI)</strong>. <span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://learn.microsoft.com/en-us/azure/bastion/bastion-connect-vm-ssh-linux?utm_source=chatgpt.com" target="_blank" rel="noopener" alt="https://learn.microsoft.com/en-us/azure/bastion/bastion-connect-vm-ssh-linux?utm_source=chatgpt.com" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span><span class="-me-1 flex h-full items-center rounded-full px-1 text-[#8F8F8F]">+1</span></span></span></a></span></span></p>
</blockquote>
<hr data-start="2653" data-end="2656">
<h2 data-start="2658" data-end="2673">Requirements</h2>
<h3 data-start="2675" data-end="2695">Tooling &amp; Access</h3>
<ul data-start="2696" data-end="2914">
<li data-start="2696" data-end="2804">
<p data-start="2698" data-end="2804">Jump servers must provide administrative tooling (<strong data-start="2748" data-end="2800">SSMS, PowerBI, PowerShell, Azure CLI, M365 tools</strong>).</p>
</li>
<li data-start="2805" data-end="2914">
<p data-start="2807" data-end="2914">Must enable secure access to <strong data-start="2836" data-end="2849">Azure SQL</strong>, <strong data-start="2851" data-end="2858">VMs</strong>, <strong data-start="2860" data-end="2881">Private Endpoints</strong>, and other production resources.</p>
</li>
</ul>
<h3 data-start="2916" data-end="2948">Integration &amp; Authentication</h3>
<ul data-start="2949" data-end="3264">
<li data-start="2949" data-end="3073">
<p data-start="2951" data-end="3073">Must integrate with <strong data-start="2971" data-end="2987">CyberArk PSM</strong> for privileged account access/session recording; <strong data-start="3037" data-end="3063">no password disclosure</strong> of AZZ.</p>
</li>
<li data-start="3074" data-end="3156">
<p data-start="3076" data-end="3156">Must authenticate with <strong data-start="3099" data-end="3123">AZZ (Entra) accounts</strong> either through AD or Entra ID.</p>
</li>
<li data-start="3157" data-end="3264">
<p data-start="3159" data-end="3264">Access controlled through <strong data-start="3185" data-end="3207">Entra ID/AD groups</strong> with <strong data-start="3213" data-end="3235">Just-In-Time (JIT)</strong> elevation via <strong data-start="3250" data-end="3263">Entra PIM</strong>.</p>
</li>
</ul>
<h3 data-start="3266" data-end="3291">Security &amp; Compliance</h3>
<ul data-start="3292" data-end="3755">
<li data-start="3292" data-end="3380">
<p data-start="3294" data-end="3380">Sessions must support <strong data-start="3316" data-end="3344">monitoring and recording</strong> (CyberArk PSM Session Recording).</p>
</li>
<li data-start="3381" data-end="3478">
<p data-start="3383" data-end="3478">Jump servers built from <strong data-start="3407" data-end="3435">AIB hardened gold images</strong> and follow baseline hardening standards.</p>
</li>
<li data-start="3479" data-end="3582">
<p data-start="3481" data-end="3582"><strong data-start="3481" data-end="3498">No public IPs</strong>; all access via secure channels (<strong data-start="3532" data-end="3553">RDP internal only</strong> or <strong data-start="3557" data-end="3578">HTTPS via Bastion</strong>).</p>
</li>
<li data-start="3583" data-end="3637">
<p data-start="3585" data-end="3637"><strong data-start="3585" data-end="3601">MFA enforced</strong> for access to resources with PIM.</p>
</li>
<li data-start="3638" data-end="3755">
<p data-start="3640" data-end="3755">Internet access restricted to trusted sites/categories; apply <strong data-start="3702" data-end="3725">tenant restrictions</strong> to prevent data exfiltration.</p>
</li>
</ul>
<h3 data-start="3757" data-end="3774">File Transfer</h3>
<ul data-start="3775" data-end="3867">
<li data-start="3775" data-end="3867">
<p data-start="3777" data-end="3867">Support controlled file transfer via <strong data-start="3814" data-end="3837">AIB tenant OneDrive</strong> and <strong data-start="3842" data-end="3866">internal file shares</strong>.</p>
</li>
</ul>
<h3 data-start="3869" data-end="3897">Operations &amp; Scalability</h3>
<ul data-start="3898" data-end="4280">
<li data-start="3898" data-end="3954">
<p data-start="3900" data-end="3954">High availability; minimal downtime during patching.</p>
</li>
<li data-start="3955" data-end="4027">
<p data-start="3957" data-end="4027">Administrative rights granted only via <strong data-start="3996" data-end="4006">Remedy</strong> approval workflow.</p>
</li>
<li data-start="4028" data-end="4096">
<p data-start="4030" data-end="4096">Scale to support <strong data-start="4047" data-end="4065">multiple teams</strong> with team-specific toolsets.</p>
</li>
<li data-start="4097" data-end="4192">
<p data-start="4099" data-end="4192">Provide full <strong data-start="4112" data-end="4127">audit trail</strong> of privileged activities; align with AIB compliance standards.</p>
</li>
<li data-start="4193" data-end="4280">
<p data-start="4195" data-end="4280">Toolset updates (SSMS, PowerShell modules, etc.) follow a <strong data-start="4253" data-end="4279">controlled patch cycle</strong>.</p>
</li>
</ul>
<blockquote data-start="4282" data-end="4586">
<p data-start="4284" data-end="4586"><strong data-start="4284" data-end="4322">Clarification for Bastion/Windows:</strong> If Bastion is used for Windows with Entra auth, connections must use the <strong data-start="4396" data-end="4433">Bastion Native Client (Azure CLI)</strong> and the target VM must be Entra-enabled (e.g., <strong data-start="4481" data-end="4513">AADLoginForWindows extension</strong> and <strong data-start="4518" data-end="4541">VM User/Admin Login</strong> RBAC). <span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://learn.microsoft.com/en-us/azure/bastion/native-client?utm_source=chatgpt.com" target="_blank" rel="noopener" alt="https://learn.microsoft.com/en-us/azure/bastion/native-client?utm_source=chatgpt.com" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span><span class="-me-1 flex h-full items-center rounded-full px-1 text-[#8F8F8F]">+1</span></span></span></a></span></span></p>
</blockquote>
<hr data-start="4588" data-end="4591">
<h2 data-start="4593" data-end="4612">Solution Options</h2>
<h3 data-start="4614" data-end="4679">Option 1 – Traditional on-premises Jump Servers (RDP via PSM)</h3>
<ul data-start="4680" data-end="5182">
<li data-start="4680" data-end="4745">
<p data-start="4682" data-end="4745">Jump servers provisioned for each team with required tooling.</p>
</li>
<li data-start="4746" data-end="4865">
<p data-start="4748" data-end="4865"><strong data-start="4748" data-end="4764">Access path:</strong> VDI/Shared Desktop → <strong data-start="4786" data-end="4793">PSM</strong> → <strong data-start="4796" data-end="4803">RDP</strong> → <strong data-start="4806" data-end="4821">Jump Server</strong> → Azure SQL / other production resources.</p>
</li>
<li data-start="4866" data-end="4943">
<p data-start="4868" data-end="4943">Firewall rules required to allow RDP (3389) between PSM and jump servers.</p>
</li>
<li data-start="4944" data-end="5024">
<p data-start="4946" data-end="5024">Firewall rules required to Entra ID, Azure Management and Private Endpoints.</p>
</li>
<li data-start="5025" data-end="5084">
<p data-start="5027" data-end="5084">File transfer via mapped drives or managed file shares.</p>
</li>
<li data-start="5085" data-end="5141">
<p data-start="5087" data-end="5141">Internet access supported through the <strong data-start="5125" data-end="5138">AIB proxy</strong>.</p>
</li>
<li data-start="5142" data-end="5182">
<p data-start="5144" data-end="5182"><strong data-start="5144" data-end="5165">Session recording</strong> through <strong data-start="5174" data-end="5181">PSM</strong>.</p>
</li>
</ul>
<h3 data-start="5184" data-end="5225">Option 2 – Azure Bastion Jump Servers</h3>
<ul data-start="5226" data-end="5985">
<li data-start="5226" data-end="5295">
<p data-start="5228" data-end="5295">Jump servers deployed in Azure with <strong data-start="5264" data-end="5281">Azure Bastion</strong> for access.</p>
</li>
<li data-start="5296" data-end="5615">
<p data-start="5298" data-end="5615"><strong data-start="5298" data-end="5323">Important constraint:</strong> <strong data-start="5324" data-end="5390">Portal-based Bastion does not support Entra ID for Windows RDP</strong>; Entra-based Windows sign-in is available <strong data-start="5433" data-end="5483">only via the Bastion Native Client (Azure CLI)</strong> and requires the VM to be Entra-enabled (join/hybrid + AADLoginForWindows + VM Login RBAC). <span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://learn.microsoft.com/en-us/azure/bastion/bastion-faq?utm_source=chatgpt.com" target="_blank" rel="noopener" alt="https://learn.microsoft.com/en-us/azure/bastion/bastion-faq?utm_source=chatgpt.com" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between absolute"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span><span class="-me-1 flex h-full items-center rounded-full px-1 text-[#8F8F8F]">+3</span></span><span class="flex h-4 w-full items-center justify-between"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span><span class="-me-1 flex h-full items-center rounded-full px-1 text-[#8F8F8F]">+3</span></span><span class="flex h-4 w-full items-center justify-between absolute"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span><span class="-me-1 flex h-full items-center rounded-full px-1 text-[#8F8F8F]">+3</span></span></span></a></span></span></p>
</li>
<li data-start="5616" data-end="5739">
<p data-start="5618" data-end="5739"><strong data-start="5618" data-end="5644">Access path (if used):</strong> VDI/Shared Desktop → <strong data-start="5666" data-end="5673">PSM</strong> → <strong data-start="5676" data-end="5705">Azure CLI (Native Client)</strong> → <strong data-start="5708" data-end="5719">Bastion</strong> → <strong data-start="5722" data-end="5736">Windows VM</strong>.</p>
</li>
<li data-start="5740" data-end="5814">
<p data-start="5742" data-end="5814">Per-team Azure VMs can be provisioned; built from <strong data-start="5792" data-end="5811">AIB gold images</strong>.</p>
</li>
<li data-start="5815" data-end="5985">
<p data-start="5817" data-end="5985">Bastion <strong data-start="5825" data-end="5842">Standard+ SKU</strong> required for Native Client; <strong data-start="5871" data-end="5882">Premium</strong> adds session recording (note: PSM already records AZZ sessions). <span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://learn.microsoft.com/en-us/azure/bastion/connect-vm-native-client-windows?utm_source=chatgpt.com" target="_blank" rel="noopener" alt="https://learn.microsoft.com/en-us/azure/bastion/connect-vm-native-client-windows?utm_source=chatgpt.com" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between overflow-hidden"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span></span></span></a></span></span></p>
</li>
</ul>
<hr data-start="5987" data-end="5990">
<h2 data-start="5992" data-end="6018">Options Table – Updated</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
Option | Pros | Cons | Risk | Mitigant | Comments
-- | -- | -- | -- | -- | --
Option 1 – Traditional Jump Servers | • Established AIB pattern (IDM/HCL). • Full Windows tooling locally (SSMS/PowerShell/Azure CLI). • Works with AZZ Entra SSO under CyberArk (no password disclosure). • Straightforward to manage within CyberArk/PSM. • Lower cost (no Bastion service). | • RDP surface (3389) within data-centre network. • Manual overhead for mapped drives/file shares. • HA/patching owned by AIB. | • RDP misconfiguration; lateral-movement risk. • Data exfiltration via mapped drives. | • Restrict RDP to PSM subnets; harden via GPO/baseline. • Tenant restrictions + proxy controls; monitoring via DLP/Firewall. | Best fit for Windows + AZZ today; aligns with current operating model.
Option 2 – Azure Bastion Jump Servers | • No public RDP (HTTPS only). • Strong isolation and cloud-native alignment. | • Portal does not support Entra for Windows RDP; Windows requires Native Client (Azure CLI). • Adds Bastion Standard+ SKU cost. • Adds dependency on correct VM Entra config (AADLoginForWindows + VM Login RBAC). • Provides little benefit vs. Option 1 since tooling already runs on traditional jump hosts. | • Access fails if CLI/Native Client path isn’t available in CyberArk flow or VM Entra config drifts. • Usability/friction for admins. | • Standardize VM baseline (Entra join/hybrid, AADLoginForWindows, RBAC). • Keep Option 1 as primary; use Bastion Native Client only for defined exceptions. • Re-assess when Microsoft enables portal RDP with Entra. | Linux note: Entra via SSH in the portal is supported today (out of scope here). Microsoft Learn+3Microsoft Learn+3Microsoft Learn+3

</div></div>
<hr data-start="7767" data-end="7770">
<h2 data-start="7772" data-end="7789">Recommendation</h2>
<p data-start="7790" data-end="8049">Adopt <strong data-start="7796" data-end="7835">Option 1 – Traditional Jump Servers</strong> as the <strong data-start="7843" data-end="7896">authoritative solution for Windows administration</strong> in Pre-Prod/Prod. It uniquely satisfies <strong data-start="7937" data-end="7993">AZZ Entra authentication without password disclosure</strong> and provides complete Windows tooling on the jump host.</p>
<p data-start="8051" data-end="8128">Maintain <strong data-start="8060" data-end="8088">Option 2 – Azure Bastion</strong> as a <strong data-start="8094" data-end="8116">future/conditional</strong> capability:</p>
<ul data-start="8129" data-end="8506">
<li data-start="8129" data-end="8330">
<p data-start="8131" data-end="8330">Use <strong data-start="8135" data-end="8143">only</strong> where <strong data-start="8150" data-end="8175">Bastion Native Client</strong> (Azure CLI) is explicitly required and approved, and where target Windows VMs are <strong data-start="8258" data-end="8275">Entra-enabled</strong> and compliant. <span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://learn.microsoft.com/en-us/azure/bastion/connect-vm-native-client-windows?utm_source=chatgpt.com" target="_blank" rel="noopener" alt="https://learn.microsoft.com/en-us/azure/bastion/connect-vm-native-client-windows?utm_source=chatgpt.com" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span><span class="-me-1 flex h-full items-center rounded-full px-1 text-[#8F8F8F]">+1</span></span></span></a></span></span></p>
</li>
<li data-start="8331" data-end="8506">
<p data-start="8333" data-end="8506">Track Microsoft’s roadmap and community requests for <strong data-start="8386" data-end="8423">portal-based Entra RDP on Windows</strong>; re-evaluate if/when this becomes available. <span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://learn.microsoft.com/en-us/azure/bastion/bastion-faq?utm_source=chatgpt.com" target="_blank" rel="noopener" alt="https://learn.microsoft.com/en-us/azure/bastion/bastion-faq?utm_source=chatgpt.com" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between overflow-hidden"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span></span></span></a></span></span></p>
</li>
</ul>
<h2 data-start="8508" data-end="8519">Decision</h2>
<p data-start="8520" data-end="8784">Proceed with <strong data-start="8533" data-end="8572">Option 1 – Traditional Jump Servers</strong> for production rollout.<br data-start="8596" data-end="8599">
Create a small engineering spike to <strong data-start="8635" data-end="8658">document and govern</strong> the <strong data-start="8663" data-end="8688">Bastion Native Client</strong> pattern (Azure CLI from the traditional jump server with AZZ SSO) for <strong data-start="8759" data-end="8778">exception cases</strong> only.</p>
<hr data-start="8786" data-end="8789">
<h3 data-start="8791" data-end="8802">Sources</h3>
<ul data-start="8803" data-end="9552">
<li data-start="8803" data-end="9010">
<p data-start="8805" data-end="9010"><strong data-start="8805" data-end="8827">Azure Bastion FAQ:</strong> Entra ID for RDP <strong data-start="8845" data-end="8883">on the portal is not yet supported</strong>; Entra works for Windows via <strong data-start="8913" data-end="8930">Native Client</strong>, and for Linux via <strong data-start="8950" data-end="8967">SSH in portal</strong>. <span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://learn.microsoft.com/en-us/azure/bastion/bastion-faq?utm_source=chatgpt.com" target="_blank" rel="noopener" alt="https://learn.microsoft.com/en-us/azure/bastion/bastion-faq?utm_source=chatgpt.com" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between overflow-hidden"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span></span></span></a></span></span></p>
</li>
<li data-start="9011" data-end="9152">
<p data-start="9013" data-end="9152"><strong data-start="9013" data-end="9071">Connect to a VM using Bastion – Windows Native Client:</strong> Requirements and SKU note (Standard+). <span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://learn.microsoft.com/en-us/azure/bastion/connect-vm-native-client-windows?utm_source=chatgpt.com" target="_blank" rel="noopener" alt="https://learn.microsoft.com/en-us/azure/bastion/connect-vm-native-client-windows?utm_source=chatgpt.com" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between overflow-hidden"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span></span></span></a></span></span></p>
</li>
<li data-start="9153" data-end="9307">
<p data-start="9155" data-end="9307"><strong data-start="9155" data-end="9195">Configure Bastion for Native Client:</strong> Native Client uses <strong data-start="9215" data-end="9228">Azure CLI</strong> and <strong data-start="9233" data-end="9264">expands sign-in to Entra ID</strong>. <span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://learn.microsoft.com/en-us/azure/bastion/native-client?utm_source=chatgpt.com" target="_blank" rel="noopener" alt="https://learn.microsoft.com/en-us/azure/bastion/native-client?utm_source=chatgpt.com" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between overflow-hidden"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span></span></span></a></span></span></p>
</li>
<li data-start="9308" data-end="9428">
<p data-start="9310" data-end="9428"><strong data-start="9310" data-end="9346">Linux via SSH in portal (Entra):</strong> Supported path today (scope note only). <span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://learn.microsoft.com/en-us/azure/bastion/bastion-connect-vm-ssh-linux?utm_source=chatgpt.com" target="_blank" rel="noopener" alt="https://learn.microsoft.com/en-us/azure/bastion/bastion-connect-vm-ssh-linux?utm_source=chatgpt.com" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between overflow-hidden"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span></span></span></a></span></span></p>
</li>
<li data-start="9429" data-end="9552">
<p data-start="9431" data-end="9552"><strong data-start="9431" data-end="9472">VM RBAC prerequisite for Entra login:</strong> <strong data-start="9473" data-end="9496">VM User/Admin Login</strong> roles required. <span class="" data-state="closed"><span class="ms-1 inline-flex max-w-full items-center relative top-[-0.094rem] animate-[show_150ms_ease-in]" data-testid="webpage-citation-pill"><a href="https://learn.microsoft.com/en-us/answers/questions/409639/enable-azure-ad-login-with-bastion-on-exisitng-vm?utm_source=chatgpt.com" target="_blank" rel="noopener" alt="https://learn.microsoft.com/en-us/answers/questions/409639/enable-azure-ad-login-with-bastion-on-exisitng-vm?utm_source=chatgpt.com" class="flex h-4.5 overflow-hidden rounded-xl px-2 text-[9px] font-medium text-token-text-secondary! bg-[#F4F4F4]! dark:bg-[#303030]! transition-colors duration-150 ease-in-out"><span class="relative start-0 bottom-0 flex h-full w-full items-center"><span class="flex h-4 w-full items-center justify-between overflow-hidden"><span class="max-w-full grow truncate overflow-hidden text-center">Microsoft Learn</span></span></span></a></span></span></p></li></ul><!--EndFragment-->
</body>
</html>Summary of updates

Scope: Windows-only. Linux mentioned only to note portal-based Entra SSH is supported today. 
[Microsoft Learn](https://learn.microsoft.com/en-us/azure/bastion/bastion-connect-vm-ssh-linux?utm_source=chatgpt.com)

Key constraint: Azure Bastion portal does not support Entra (AAD) authentication for Windows RDP. Entra auth for Windows works only via Bastion Native Client (Azure CLI). 
Microsoft Learn
+1

Impact: With AZZ accounts vaulted in CyberArk (no password disclosure) and tooling already on traditional jump servers, Option 2 (Bastion) does not satisfy the Windows jump-server use case via the portal. Native Client is possible but adds dependency on Azure CLI and correct VM Entra configuration (e.g., AADLogin for Windows + VM User/Admin Login RBAC). 
Microsoft Learn
+1

Recommendation/Decision: Proceed with Option 1 – Traditional Jump Servers as the authoritative path for Windows administration. Keep Option 2 as future/conditional (Native Client only).

Updated Document
Background

Access to Pre-production and Production systems in the ELZ requires the use of AZZ privileged accounts stored in CyberArk, accessed via the Privileged Session Manager (PSM).

Once signed into the PSM, users have two options:

RDP to an internal domain-joined jump server using the AZZ account.

Use the Chrome MultiURL browser, a custom-developed browser that automatically signs the user into Azure/Entra ID with the AZZ account.

CyberArk manages the storage and rotation of passwords, ensuring that admins never have visibility of the credentials. This also means that outside of the two options above the AZZ account cannot be used.

Please see Separation of M365 Privileged Accounts- HLD v1.5 - Separation of M365 Admins Access - AIB IT WIKI for further details on how AZZ accounts are accessed through CyberArk.

Challenge: Users on Tech VDIs can install required tooling (e.g., SQL Server Management Studio (SSMS), PowerShell) for managing Azure resources. However, when accessing Pre-Production and Production resources using AZZ accounts through PSM they are limited to the two options above. This creates an operational blocker for DBAs, Infrastructure, and Operations teams.

We need to evaluate jump server access models that balance security, tooling availability, and operational efficiency.

Scope note (Windows only): Azure Bastion supports Entra authentication in the portal for Linux (SSH), not for Windows RDP. Windows with Entra authentication requires the Bastion Native Client (Azure CLI). 
Microsoft Learn
+1

Requirements
Tooling & Access

Jump servers must provide administrative tooling (SSMS, PowerBI, PowerShell, Azure CLI, M365 tools).

Must enable secure access to Azure SQL, VMs, Private Endpoints, and other production resources.

Integration & Authentication

Must integrate with CyberArk PSM for privileged account access/session recording; no password disclosure of AZZ.

Must authenticate with AZZ (Entra) accounts either through AD or Entra ID.

Access controlled through Entra ID/AD groups with Just-In-Time (JIT) elevation via Entra PIM.

Security & Compliance

Sessions must support monitoring and recording (CyberArk PSM Session Recording).

Jump servers built from AIB hardened gold images and follow baseline hardening standards.

No public IPs; all access via secure channels (RDP internal only or HTTPS via Bastion).

MFA enforced for access to resources with PIM.

Internet access restricted to trusted sites/categories; apply tenant restrictions to prevent data exfiltration.

File Transfer

Support controlled file transfer via AIB tenant OneDrive and internal file shares.

Operations & Scalability

High availability; minimal downtime during patching.

Administrative rights granted only via Remedy approval workflow.

Scale to support multiple teams with team-specific toolsets.

Provide full audit trail of privileged activities; align with AIB compliance standards.

Toolset updates (SSMS, PowerShell modules, etc.) follow a controlled patch cycle.

Clarification for Bastion/Windows: If Bastion is used for Windows with Entra auth, connections must use the Bastion Native Client (Azure CLI) and the target VM must be Entra-enabled (e.g., AADLoginForWindows extension and VM User/Admin Login RBAC). 
Microsoft Learn
+1

Solution Options
Option 1 – Traditional on-premises Jump Servers (RDP via PSM)

Jump servers provisioned for each team with required tooling.

Access path: VDI/Shared Desktop → PSM → RDP → Jump Server → Azure SQL / other production resources.

Firewall rules required to allow RDP (3389) between PSM and jump servers.

Firewall rules required to Entra ID, Azure Management and Private Endpoints.

File transfer via mapped drives or managed file shares.

Internet access supported through the AIB proxy.

Session recording through PSM.

Option 2 – Azure Bastion Jump Servers

Jump servers deployed in Azure with Azure Bastion for access.

Important constraint: Portal-based Bastion does not support Entra ID for Windows RDP; Entra-based Windows sign-in is available only via the Bastion Native Client (Azure CLI) and requires the VM to be Entra-enabled (join/hybrid + AADLoginForWindows + VM Login RBAC). 
Microsoft Learn
+3
Microsoft Learn
+3
Microsoft Learn
+3

Access path (if used): VDI/Shared Desktop → PSM → Azure CLI (Native Client) → Bastion → Windows VM.

Per-team Azure VMs can be provisioned; built from AIB gold images.

Bastion Standard+ SKU required for Native Client; Premium adds session recording (note: PSM already records AZZ sessions). 
[Microsoft Learn](https://learn.microsoft.com/en-us/azure/bastion/connect-vm-native-client-windows?utm_source=chatgpt.com)

Options Table – Updated
Option	Pros	Cons	Risk	Mitigant	Comments
Option 1 – Traditional Jump Servers	• Established AIB pattern (IDM/HCL). • Full Windows tooling locally (SSMS/PowerShell/Azure CLI). • Works with AZZ Entra SSO under CyberArk (no password disclosure). • Straightforward to manage within CyberArk/PSM. • Lower cost (no Bastion service).	• RDP surface (3389) within data-centre network. • Manual overhead for mapped drives/file shares. • HA/patching owned by AIB.	• RDP misconfiguration; lateral-movement risk. • Data exfiltration via mapped drives.	• Restrict RDP to PSM subnets; harden via GPO/baseline. • Tenant restrictions + proxy controls; monitoring via DLP/Firewall.	Best fit for Windows + AZZ today; aligns with current operating model.
Option 2 – Azure Bastion Jump Servers	• No public RDP (HTTPS only). • Strong isolation and cloud-native alignment.	• Portal does not support Entra for Windows RDP; Windows requires Native Client (Azure CLI). • Adds Bastion Standard+ SKU cost. • Adds dependency on correct VM Entra config (AADLoginForWindows + VM Login RBAC). • Provides little benefit vs. Option 1 since tooling already runs on traditional jump hosts.	• Access fails if CLI/Native Client path isn’t available in CyberArk flow or VM Entra config drifts. • Usability/friction for admins.	• Standardize VM baseline (Entra join/hybrid, AADLoginForWindows, RBAC). • Keep Option 1 as primary; use Bastion Native Client only for defined exceptions. • Re-assess when Microsoft enables portal RDP with Entra.	Linux note: Entra via SSH in the portal is supported today (out of scope here). 
Microsoft Learn
+3
Microsoft Learn
+3
Microsoft Learn
+3
Recommendation

Adopt Option 1 – Traditional Jump Servers as the authoritative solution for Windows administration in Pre-Prod/Prod. It uniquely satisfies AZZ Entra authentication without password disclosure and provides complete Windows tooling on the jump host.

Maintain Option 2 – Azure Bastion as a future/conditional capability:

Use only where Bastion Native Client (Azure CLI) is explicitly required and approved, and where target Windows VMs are Entra-enabled and compliant. 
Microsoft Learn
+1

Track Microsoft’s roadmap and community requests for portal-based Entra RDP on Windows; re-evaluate if/when this becomes available. 
[Microsoft Learn](https://learn.microsoft.com/en-us/azure/bastion/bastion-faq?utm_source=chatgpt.com)

Decision

Proceed with Option 1 – Traditional Jump Servers for production rollout.
Create a small engineering spike to document and govern the Bastion Native Client pattern (Azure CLI from the traditional jump server with AZZ SSO) for exception cases only.

Sources

Azure Bastion FAQ: Entra ID for RDP on the portal is not yet supported; Entra works for Windows via Native Client, and for Linux via SSH in portal. 
[Microsoft Learn](https://learn.microsoft.com/en-us/azure/bastion/bastion-faq?utm_source=chatgpt.com)

Connect to a VM using Bastion – Windows Native Client: Requirements and SKU note (Standard+). 
[Microsoft Learn](https://learn.microsoft.com/en-us/azure/bastion/connect-vm-native-client-windows?utm_source=chatgpt.com)

Configure Bastion for Native Client: Native Client uses Azure CLI and expands sign-in to Entra ID. 
[Microsoft Learn](https://learn.microsoft.com/en-us/azure/bastion/native-client?utm_source=chatgpt.com)

Linux via SSH in portal (Entra): Supported path today (scope note only). 
[Microsoft Learn](https://learn.microsoft.com/en-us/azure/bastion/bastion-connect-vm-ssh-linux?utm_source=chatgpt.com)

VM RBAC prerequisite for Entra login: VM User/Admin Login roles required. 
[Microsoft Learn](https://learn.microsoft.com/en-us/answers/questions/409639/enable-azure-ad-login-with-bastion-on-exisitng-vm?utm_source=chatgpt.com)