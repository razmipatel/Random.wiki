<html>
<body>
<!--StartFragment--><h2 data-start="230" data-end="327"><strong data-start="233" data-end="327">Change Request: Enabling Federated Identity for Cosign-Based Signature Verification in AKS</strong></h2>
<h3 data-start="329" data-end="360"><strong data-start="333" data-end="358">Change Request Title:</strong></h3>
<p data-start="361" data-end="458">Implement Federated Managed Identity with AcrPull Permissions for AKS Cosign Signature Validation</p>
<hr data-start="460" data-end="463">
<h3 data-start="465" data-end="498"><strong data-start="469" data-end="496">Business Justification:</strong></h3>
<p data-start="499" data-end="826">To enhance software supply chain security, the AIB DevOps Platform team is implementing Cosign for digital signature validation of Docker images. This change is required to allow the Cosign Webhook in AKS to validate container image signatures stored in Azure Container Registry (ACR), using a secure, least-privilege identity.</p>
<hr data-start="828" data-end="831">
<h3 data-start="833" data-end="859"><strong data-start="837" data-end="857">Scope of Change:</strong></h3>
<p data-start="860" data-end="1038">Configure a federated managed identity to enable the AKS workload (Cosign Webhook) to securely pull metadata for digital signature verification from the ACR: <code data-start="1018" data-end="1037">acrpeszldevneu001</code>.</p>
<hr data-start="1040" data-end="1043">
<h3 data-start="1045" data-end="1095"><strong data-start="1049" data-end="1095">Change Description / Implementation Steps:</strong></h3>
<ol data-start="1097" data-end="2148">
<li data-start="1097" data-end="1235">
<p data-start="1100" data-end="1143"><strong data-start="1100" data-end="1143">Create a User-Assigned Managed Identity</strong></p>
<ul data-start="1147" data-end="1235">
<li data-start="1147" data-end="1192">
<p data-start="1149" data-end="1192">Resource Group: <code data-start="1165" data-end="1192">rg-aks-pes-lz-dev-neu-002</code></p>
</li>
<li data-start="1196" data-end="1235">
<p data-start="1198" data-end="1235">Identity Name: <code data-start="1213" data-end="1235">cosign-validation-mi</code></p>
</li>
</ul>
</li>
<li data-start="1237" data-end="1345">
<p data-start="1240" data-end="1260"><strong data-start="1240" data-end="1260">Assign RBAC Role</strong></p>
<ul data-start="1264" data-end="1345">
<li data-start="1264" data-end="1345">
<p data-start="1266" data-end="1345">Assign <code data-start="1273" data-end="1282">AcrPull</code> role to the managed identity at the <code data-start="1319" data-end="1338">acrpeszldevneu001</code> scope.</p>
</li>
</ul>
</li>
<li data-start="1347" data-end="1747">
<p data-start="1350" data-end="1384"><strong data-start="1350" data-end="1384">Configure Federated Credential</strong></p>
<ul data-start="1388" data-end="1747">
<li data-start="1388" data-end="1747">
<p data-start="1390" data-end="1493">Bind the Managed Identity to the Service Account used by the Cosign Webhook in AKS using the following:</p>
<ul data-start="1499" data-end="1747">
<li data-start="1499" data-end="1661">
<p data-start="1501" data-end="1661"><strong data-start="1501" data-end="1520">OIDC Issuer URL</strong> (from AKS):<br data-start="1532" data-end="1535">
<code data-start="1542" data-end="1661">https://northeurope.oic.prod-aks.azure.com/303eb4ae-b8cc-4179-a39c-cb4c266dd28e/5cd8d371-63d0-414b-88eb-119f09bba998/</code></p>
</li>
<li data-start="1667" data-end="1747">
<p data-start="1669" data-end="1747"><strong data-start="1669" data-end="1680">Subject</strong>:<br data-start="1681" data-end="1684">
<code data-start="1691" data-end="1747">system:serviceaccount:&lt;namespace&gt;:digital-signature-sa</code></p>
</li>
</ul>
</li>
</ul>
</li>
<li data-start="1749" data-end="2148">
<p data-start="1752" data-end="1772"><strong data-start="1752" data-end="1772">Command Example:</strong></p>
<pre class="overflow-visible!" data-start="1776" data-end="2148"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">bash</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>az identity federated-credential create \
  --name cosign-webhook \
  --identity-name cosign-validation-mi \
  --issuer https://northeurope.oic.prod-aks.azure.com/303eb4ae-b8cc-4179-a39c-cb4c266dd28e/5cd8d371-63d0-414b-88eb-119f09bba998/ \
  --subject system:serviceaccount:&lt;namespace&gt;:digital-signature-sa \
  -g rg-aks-pes-lz-dev-neu-002
</span></span></code></div></div></pre>
</li>
</ol>
<hr data-start="2150" data-end="2153">
<h3 data-start="2155" data-end="2182"><strong data-start="2159" data-end="2180">Expected Outcome:</strong></h3>
<ul data-start="2183" data-end="2406">
<li data-start="2183" data-end="2336">
<p data-start="2185" data-end="2336">Cosign Webhook will be able to use the federated identity to authenticate against ACR and retrieve signature metadata without using static credentials.</p>
</li>
<li data-start="2337" data-end="2406">
<p data-start="2339" data-end="2406">No image pulling is performed—only metadata validation against ACR.</p>
</li>
</ul>
<hr data-start="2408" data-end="2411">
<h3 data-start="2413" data-end="2439"><strong data-start="2417" data-end="2439">Impact Assessment:</strong></h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Area | Impact Level | Description
-- | -- | --
Production Systems | Low | Operates in Dev environment (pes-lz-dev); no production impact.
Security | High | Enhances security posture with federated identity and least privilege.
Availability | None | No downtime expected; identity addition is non-intrusive.
Performance | None | No measurable performance degradation expected.

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="3196" data-end="3199">
<h3 data-start="3201" data-end="3223"><strong data-start="3205" data-end="3223">Rollback Plan:</strong></h3>
<ul data-start="3224" data-end="3446">
<li data-start="3224" data-end="3308">
<p data-start="3226" data-end="3308">Remove federated credential binding via <code data-start="3266" data-end="3307">az identity federated-credential delete</code>.</p>
</li>
<li data-start="3309" data-end="3370">
<p data-start="3311" data-end="3370">Revoke <code data-start="3318" data-end="3327">AcrPull</code> role assignment from the managed identity.</p>
</li>
<li data-start="3371" data-end="3446">
<p data-start="3373" data-end="3446">Confirm Cosign validation reverts to previous (manual or disabled) state.</p>
</li>
</ul>
<hr data-start="3448" data-end="3451">
<h3 data-start="3453" data-end="3477"><strong data-start="3457" data-end="3477">Validation Plan:</strong></h3>
<ul data-start="3478" data-end="3743">
<li data-start="3478" data-end="3588">
<p data-start="3480" data-end="3588">Verify that the Cosign Webhook in AKS can successfully validate image signatures using the managed identity.</p>
</li>
<li data-start="3589" data-end="3668">
<p data-start="3591" data-end="3668">Confirm with logs and Azure Monitor that token-based authentication succeeds.</p>
</li>
<li data-start="3669" data-end="3743">
<p data-start="3671" data-end="3743">Perform dry-run signature validation to confirm permissions are correct.</p></li></ul><!--EndFragment-->
</body>
</html>