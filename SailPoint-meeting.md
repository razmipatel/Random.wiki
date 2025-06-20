<html>
<body>
<!--StartFragment--><h1 data-start="74" data-end="128">Meeting Minutes – Security &amp; Access Review Call</h1>
<p data-start="129" data-end="405"><strong data-start="129" data-end="138">Date:</strong> Monday, 16:30<br data-start="152" data-end="155">
<strong data-start="155" data-end="169">Attendees:</strong> Brian Farrelly, Security Team, Sean, Ger, Andrew, Ian (IDM), Razmi, Bhavana, Connor Maloney (potential owner for app access reviews)<br data-start="302" data-end="305">
<strong data-start="305" data-end="315">Topic:</strong> Connector Updates, B2B Identity Requirements, Access Reviews, and Workflow Enhancements</p>
<hr data-start="407" data-end="410">
<h2 data-start="412" data-end="425">🔹 Summary</h2>
<ul data-start="426" data-end="1066">
<li data-start="426" data-end="581">
<p data-start="428" data-end="581"><strong data-start="428" data-end="455">Connector Enhancements:</strong> Existing connector updated to include identities, service accounts, business app tags, Venafi, Defender, and additional apps.</p>
</li>
<li data-start="582" data-end="746">
<p data-start="584" data-end="746"><strong data-start="584" data-end="610">Regulatory Compliance:</strong> SailPoint's new 3rd-party risk utility (in IdentityIQ) supports B2B governance (e.g., DORA). May enable immediate B2B user termination.</p>
</li>
<li data-start="747" data-end="883">
<p data-start="749" data-end="883"><strong data-start="749" data-end="772">Entitlement Lookup:</strong> A new database will feed into SailPoint workflows, allowing entitlement data to be pulled into access reviews.</p>
</li>
<li data-start="884" data-end="949">
<p data-start="886" data-end="949"><strong data-start="886" data-end="901">Priorities:</strong> IT PAM prioritized for Q3; ELZ to follow in Q4.</p>
</li>
<li data-start="950" data-end="1066">
<p data-start="952" data-end="1066"><strong data-start="952" data-end="967">Next Steps:</strong> Requirements gathering, database integration, SoW finalisation, and connector rule implementation.</p>
</li>
</ul>
<hr data-start="1068" data-end="1071">
<h2 data-start="1073" data-end="1100">🔧 Key Discussion Points</h2>
<h3 data-start="1102" data-end="1137">🔐 Connector Scope (Sean &amp; Ger)</h3>
<ul data-start="1138" data-end="1503">
<li data-start="1138" data-end="1286">
<p data-start="1140" data-end="1166">Existing connector covers:</p>
<ul data-start="1169" data-end="1286">
<li data-start="1169" data-end="1200">
<p data-start="1171" data-end="1200">Identities &amp; service accounts</p>
</li>
<li data-start="1203" data-end="1225">
<p data-start="1205" data-end="1225">Business app tagging</p>
</li>
<li data-start="1228" data-end="1247">
<p data-start="1230" data-end="1247">Venafi &amp; Defender</p>
</li>
<li data-start="1250" data-end="1286">
<p data-start="1252" data-end="1286">4–5 original apps, with more added</p>
</li>
</ul>
</li>
<li data-start="1287" data-end="1503">
<p data-start="1289" data-end="1318">Additional features required:</p>
<ul data-start="1321" data-end="1503">
<li data-start="1321" data-end="1365">
<p data-start="1323" data-end="1365">B2B identity support (e.g., manager field)</p>
</li>
<li data-start="1368" data-end="1441">
<p data-start="1370" data-end="1441">Compliance for app development (e.g., tokenisation, CyberArk workflows)</p>
</li>
<li data-start="1444" data-end="1503">
<p data-start="1446" data-end="1503">Attestation &amp; execution process for identity provisioning</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="1505" data-end="1536">📄 SailPoint Utility (Sean)</h3>
<ul data-start="1537" data-end="1835">
<li data-start="1537" data-end="1800">
<p data-start="1539" data-end="1599">SailPoint IdentityIQ to include a <strong data-start="1573" data-end="1599">3rd-party risk utility</strong></p>
<ul data-start="1602" data-end="1800">
<li data-start="1602" data-end="1668">
<p data-start="1604" data-end="1668">Helps enforce non-employee risk controls (e.g., DORA compliance)</p>
</li>
<li data-start="1671" data-end="1711">
<p data-start="1673" data-end="1711">Enables immediate B2B user termination</p>
</li>
<li data-start="1714" data-end="1756">
<p data-start="1716" data-end="1756">May align well with auditor expectations</p>
</li>
<li data-start="1759" data-end="1800">
<p data-start="1761" data-end="1800">Could operate independently from Remedy</p>
</li>
</ul>
</li>
<li data-start="1801" data-end="1835">
<p data-start="1803" data-end="1835">Governance review still required</p>
</li>
</ul>
<h3 data-start="1837" data-end="1877">📊 Access Reviews &amp; Governance (Ger)</h3>
<ul data-start="1878" data-end="2114">
<li data-start="1878" data-end="1941">
<p data-start="1880" data-end="1941">Opportunity to expand access reviews across more applications</p>
</li>
<li data-start="1942" data-end="1999">
<p data-start="1944" data-end="1999">Potential transition of ownership to <strong data-start="1981" data-end="1999">Connor Maloney</strong></p>
</li>
<li data-start="2000" data-end="2049">
<p data-start="2002" data-end="2049">IT PAM is a <strong data-start="2014" data-end="2029">Q3 priority</strong>, ELZ will be <strong data-start="2043" data-end="2049">Q4</strong></p>
</li>
<li data-start="2050" data-end="2114">
<p data-start="2052" data-end="2114">Discussion needed around entitlement lookup via a new database</p>
</li>
</ul>
<h3 data-start="2116" data-end="2152">🗃 Entitlement Database (Andrew)</h3>
<ul data-start="2153" data-end="2481">
<li data-start="2153" data-end="2214">
<p data-start="2155" data-end="2214">New entitlement lookup database to support access workflows</p>
</li>
<li data-start="2215" data-end="2354">
<p data-start="2217" data-end="2275">Integration with SailPoint workflows (post-submission) to:</p>
<ul data-start="2278" data-end="2354">
<li data-start="2278" data-end="2298">
<p data-start="2280" data-end="2298">Query the database</p>
</li>
<li data-start="2301" data-end="2354">
<p data-start="2303" data-end="2354">Call either Entra ID or API AD depending on context</p>
</li>
</ul>
</li>
<li data-start="2355" data-end="2481">
<p data-start="2357" data-end="2430">Review overlap between request forms and PUR (purchase/use request) forms</p>
<ul data-start="2433" data-end="2481">
<li data-start="2433" data-end="2481">
<p data-start="2435" data-end="2481">Consolidation into a connector workflow needed</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="2483" data-end="2519">🧑‍💻 Ian (IDM) Responsibilities</h3>
<ul data-start="2520" data-end="2640">
<li data-start="2520" data-end="2546">
<p data-start="2522" data-end="2546">Deploy updated connector</p>
</li>
<li data-start="2547" data-end="2592">
<p data-start="2549" data-end="2592">Build access review logic (apps and groups)</p>
</li>
<li data-start="2593" data-end="2640">
<p data-start="2595" data-end="2640">Define certification rules and group mappings</p>
</li>
</ul>
<hr data-start="2642" data-end="2645">
<h2 data-start="2647" data-end="2666">❓ Open Questions</h2>
<ol data-start="2667" data-end="2944">
<li data-start="2667" data-end="2762">
<p data-start="2670" data-end="2762">Should the <strong data-start="2681" data-end="2708">access review expansion</strong> be handled by Connor or retained by the current team?</p>
</li>
<li data-start="2763" data-end="2852">
<p data-start="2766" data-end="2852">Can we adopt the <strong data-start="2783" data-end="2804">3rd-party utility</strong> from SailPoint? Governance team review pending.</p>
</li>
<li data-start="2853" data-end="2944">
<p data-start="2856" data-end="2944">How do we <strong data-start="2866" data-end="2891">resolve form overlaps</strong> (request vs PUR)? Need to consolidate via connector.</p>
</li>
</ol>
<hr data-start="2946" data-end="2949">
<h2 data-start="2951" data-end="2968">✅ Action Items</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
# | Action | Owner | Due
-- | -- | -- | --
1 | Produce detailed requirements and a test/dev timeline for access reviews | Sean & Ger | TBD
2 | Integrate the entitlement database into SailPoint workflows | Razmi | TBD
3 | Connect with Andrew to finalise SoW and determine what can run in the environment | Sean / Ger / Andrew | TBD
4 | Deploy connector and define rules for access reviews and certifications | Ian (IDM) | TBD
5 | Review and decide on SailPoint utility for rapid B2B termination | Security Team | Before next governance check-in

</div></div><!--EndFragment-->
</body>
</html>