<html>
<body>
<!--StartFragment--><h2 data-start="76" data-end="183">🔹 <strong data-start="82" data-end="183">Meeting Summary – Identity Governance, SailPoint Integration &amp; Cloud Privileged Access (Mobile 4)</strong></h2>
<h3 data-start="185" data-end="215">🧩 <strong data-start="192" data-end="215">Key Project Updates</strong></h3>
<ul data-start="216" data-end="709">
<li data-start="216" data-end="443">
<p data-start="218" data-end="244"><strong data-start="218" data-end="244">Two Parallel Projects:</strong></p>
<ul data-start="247" data-end="443">
<li data-start="247" data-end="351">
<p data-start="249" data-end="351"><em data-start="249" data-end="269">Razmi’s BB Project</em> and <em data-start="274" data-end="322">IAM Attributes Project (led by Brian and team)</em> have overlapping components.</p>
</li>
<li data-start="354" data-end="443">
<p data-start="356" data-end="443">Both involve surfacing SailPoint and privileged access data for Fire request processes.</p>
</li>
</ul>
</li>
<li data-start="445" data-end="709">
<p data-start="447" data-end="474"><strong data-start="447" data-end="474">Collaboration Strategy:</strong></p>
<ul data-start="477" data-end="709">
<li data-start="477" data-end="556">
<p data-start="479" data-end="556">Brian, Ian, and Nick will lead the initial delivery of the common foundation.</p>
</li>
<li data-start="559" data-end="644">
<p data-start="561" data-end="644">Razmi’s team can build on this shared baseline without delays to other workstreams.</p>
</li>
<li data-start="647" data-end="709">
<p data-start="649" data-end="709">Ongoing alignment and updates will be maintained with Razmi.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="711" data-end="714">
<h3 data-start="716" data-end="768">🔐 <strong data-start="723" data-end="768">Identity &amp; Access Governance in the Cloud</strong></h3>
<ul data-start="769" data-end="1289">
<li data-start="769" data-end="1014">
<p data-start="771" data-end="789"><strong data-start="771" data-end="789">Current State:</strong></p>
<ul data-start="792" data-end="1014">
<li data-start="792" data-end="907">
<p data-start="794" data-end="907">IAM security posture is strong, but <strong data-start="830" data-end="855">governance gaps exist</strong> (e.g., SOD, UAR, UAO, privileged access reporting).</p>
</li>
<li data-start="910" data-end="1014">
<p data-start="912" data-end="1014">Goal: Integrate governance needs seamlessly into existing or new workflows for <strong data-start="991" data-end="1013">Mobile 4 deadlines</strong>.</p>
</li>
</ul>
</li>
<li data-start="1016" data-end="1289">
<p data-start="1018" data-end="1044"><strong data-start="1018" data-end="1044">Governance Priorities:</strong></p>
<ul data-start="1047" data-end="1289">
<li data-start="1047" data-end="1169">
<p data-start="1049" data-end="1169">Focus areas: <strong data-start="1062" data-end="1091">UAR (User Access Reviews)</strong>, <strong data-start="1093" data-end="1124">UAO (User Access Ownership)</strong>, and <strong data-start="1130" data-end="1168">PAM (Privileged Access Management)</strong>.</p>
</li>
<li data-start="1172" data-end="1227">
<p data-start="1174" data-end="1227">SailPoint + CyberArk + Azure integration is critical.</p>
</li>
<li data-start="1230" data-end="1289">
<p data-start="1232" data-end="1289">UAR must be <strong data-start="1244" data-end="1257">automated</strong> by <strong data-start="1261" data-end="1288">Mobile 4 Release 4 (Q4)</strong>.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1291" data-end="1294">
<h3 data-start="1296" data-end="1331">🧰 <strong data-start="1303" data-end="1331">Technical Considerations</strong></h3>
<ul data-start="1332" data-end="2209">
<li data-start="1332" data-end="1667">
<p data-start="1334" data-end="1367"><strong data-start="1334" data-end="1367">Privileged Access Definition:</strong></p>
<ul data-start="1370" data-end="1667">
<li data-start="1370" data-end="1405">
<p data-start="1372" data-end="1405"><em data-start="1372" data-end="1405">All cloud access is privileged.</em></p>
</li>
<li data-start="1408" data-end="1667">
<p data-start="1410" data-end="1423">Tiering used:</p>
<ul data-start="1428" data-end="1667">
<li data-start="1428" data-end="1514">
<p data-start="1430" data-end="1514"><strong data-start="1430" data-end="1440">Tier 0</strong> – Full tenant/management access (requires AIT accounts, CyberArk PSM/PIM)</p>
</li>
<li data-start="1519" data-end="1563">
<p data-start="1521" data-end="1563"><strong data-start="1521" data-end="1531">Tier 1</strong> – Production-level write access</p>
</li>
<li data-start="1568" data-end="1667">
<p data-start="1570" data-end="1667"><strong data-start="1570" data-end="1580">Tier 2</strong> – Non-prod and read-only access (still privileged; MFA required, but not CyberArk/AIT)</p>
</li>
</ul>
</li>
</ul>
</li>
<li data-start="1669" data-end="1879">
<p data-start="1671" data-end="1701"><strong data-start="1671" data-end="1701">Group Metadata Challenges:</strong></p>
<ul data-start="1704" data-end="1879">
<li data-start="1704" data-end="1780">
<p data-start="1706" data-end="1780">Notes field currently used for tiering in AD – acknowledged as suboptimal.</p>
</li>
<li data-start="1783" data-end="1879">
<p data-start="1785" data-end="1879">Future approach may need to shift to extended attributes or align with SailPoint expectations.</p>
</li>
</ul>
</li>
<li data-start="1881" data-end="2209">
<p data-start="1883" data-end="1918"><strong data-start="1883" data-end="1918">SailPoint Integration Strategy:</strong></p>
<ul data-start="1921" data-end="2209">
<li data-start="1921" data-end="2002">
<p data-start="1923" data-end="2002">Need a <strong data-start="1930" data-end="1958">clear, unified direction</strong> across stakeholders (currently fragmented).</p>
</li>
<li data-start="2005" data-end="2113">
<p data-start="2007" data-end="2113">A longer-term vision for native Azure integration via SailPoint modules is necessary and must be budgeted.</p>
</li>
<li data-start="2116" data-end="2209">
<p data-start="2118" data-end="2209">A <strong data-start="2120" data-end="2147">wider stakeholder forum</strong> is being organized to formalize a unified SailPoint strategy.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2211" data-end="2214">
<h3 data-start="2216" data-end="2256">🧑‍💼 <strong data-start="2226" data-end="2256">Team Assignments &amp; Cadence</strong></h3>
<ul data-start="2257" data-end="2646">
<li data-start="2257" data-end="2342">
<p data-start="2259" data-end="2342"><strong data-start="2259" data-end="2275">Nick &amp; Razmi</strong>: Lead workstream for UAR automation and group metadata enrichment.</p>
</li>
<li data-start="2343" data-end="2422">
<p data-start="2345" data-end="2422"><strong data-start="2345" data-end="2364">Simon &amp; Leandro</strong>: Oversee governance alignment and stakeholder engagement.</p>
</li>
<li data-start="2423" data-end="2646">
<p data-start="2425" data-end="2444"><strong data-start="2425" data-end="2444">Regular Forums:</strong></p>
<ul data-start="2447" data-end="2646">
<li data-start="2447" data-end="2556">
<p data-start="2449" data-end="2556">Bi-weekly governance/design check-ins proposed to align technical designs and ensure shared accountability.</p>
</li>
<li data-start="2559" data-end="2646">
<p data-start="2561" data-end="2646">Friday governance meetings exist but may need time adjustments for better attendance.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2648" data-end="2651">
<h3 data-start="2653" data-end="2677">💬 <strong data-start="2660" data-end="2677">Miscellaneous</strong></h3>
<ul data-start="2678" data-end="3253">
<li data-start="2678" data-end="2922">
<p data-start="2680" data-end="2706"><strong data-start="2680" data-end="2706">SailPoint PS Resource:</strong></p>
<ul data-start="2709" data-end="2922">
<li data-start="2709" data-end="2753">
<p data-start="2711" data-end="2753">Bhavana onboarded for 15 days (used ~7.5).</p>
</li>
<li data-start="2756" data-end="2840">
<p data-start="2758" data-end="2840">Focus: BB Invites and Entra group integration. Shared use across teams encouraged.</p>
</li>
<li data-start="2843" data-end="2922">
<p data-start="2845" data-end="2922">Further time may be requested; contact Julio (SailPoint AM) for coordination.</p>
</li>
</ul>
</li>
<li data-start="2924" data-end="3253">
<p data-start="2926" data-end="2943"><strong data-start="2926" data-end="2943">Action Items:</strong></p>
<ul data-start="2946" data-end="3253">
<li data-start="2946" data-end="3009">
<p data-start="2948" data-end="3009">Align on group attribute strategy for SailPoint (Nick/Razmi).</p>
</li>
<li data-start="3012" data-end="3103">
<p data-start="3014" data-end="3103">Define whether SOD applies to cloud/Mobile 4 (to be documented as a governance decision).</p>
</li>
<li data-start="3106" data-end="3168">
<p data-start="3108" data-end="3168">Coordinate with SailPoint PS to avoid duplication of effort.</p>
</li>
<li data-start="3171" data-end="3253">
<p data-start="3173" data-end="3253">Continue progress on UAR integration in parallel with full SailPoint onboarding.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="3255" data-end="3258">
<h2 data-start="3260" data-end="3279">✅ <strong data-start="3265" data-end="3279">Next Steps</strong></h2>
<div class="_tableContainer_80l1q_1"><div tabindex="-1" class="_tableWrapper_80l1q_14 group flex w-fit flex-col-reverse">
Item | Owner | Due
-- | -- | --
Align on group attribute strategy for cloud groups (tearing metadata) | Razmi & Nick | Ongoing
Confirm SOD applicability and document decision | Leandro + Team | Pre-M4 Release 4
Continue UAR automation (manual → SailPoint) | Razmi + Governance | Q4 2025
Share SailPoint PS SoW details with team | Brian | ASAP
Organize stakeholder session for SailPoint long-term strategy | Simon & Brian | July
Adjust bi-weekly cadence for governance updates | All | Confirm in next meeting

</div></div><!--EndFragment-->
</body>
</html>