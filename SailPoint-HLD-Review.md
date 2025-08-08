<html>
<body>
<!--StartFragment--><h3 data-start="71" data-end="129">🔹 <strong data-start="78" data-end="129">Summary: SailPoint &amp; I-Request Integration Call</strong></h3>
<p data-start="130" data-end="343"><strong data-start="130" data-end="139">Date:</strong> [Not specified]<br data-start="155" data-end="158">
<strong data-start="158" data-end="171">Duration:</strong> Approx. 1.5 hrs<br data-start="187" data-end="190">
<strong data-start="190" data-end="205">Main Topic:</strong> Integration of SailPoint with I-Request for external B2B identity and access lifecycle management, and related governance considerations.</p>
<hr data-start="345" data-end="348">
<h3 data-start="350" data-end="382">🔸 <strong data-start="357" data-end="382">1. Objectives &amp; Scope</strong></h3>
<ul data-start="383" data-end="849">
<li data-start="383" data-end="622">
<p data-start="385" data-end="485"><strong data-start="385" data-end="397">Purpose:</strong> Align on high-level design (HLD) for integration of SailPoint with I-Request to manage:</p>
<ul data-start="488" data-end="622">
<li data-start="488" data-end="523">
<p data-start="490" data-end="523">B2B user onboarding and lifecycle</p>
</li>
<li data-start="526" data-end="581">
<p data-start="528" data-end="581">Azure RBAC group assignment (standard and privileged)</p>
</li>
<li data-start="584" data-end="622">
<p data-start="586" data-end="622">Governance and attestation workflows</p>
</li>
</ul>
</li>
<li data-start="624" data-end="849">
<p data-start="626" data-end="649"><strong data-start="626" data-end="649">Streams Identified:</strong></p>
<ol data-start="652" data-end="849">
<li data-start="652" data-end="715">
<p data-start="655" data-end="715"><strong data-start="655" data-end="680">I-Request Integration</strong> (forms, workflow, API interaction)</p>
</li>
<li data-start="718" data-end="780">
<p data-start="721" data-end="780"><strong data-start="721" data-end="745">SailPoint Connectors</strong> (custom and out-of-box connectors)</p>
</li>
<li data-start="783" data-end="849">
<p data-start="786" data-end="849"><strong data-start="786" data-end="800">Governance</strong> (identity lifecycle, ownership, and attestation)</p>
</li>
</ol>
</li>
</ul>
<hr data-start="851" data-end="854">
<h3 data-start="856" data-end="889">🔸 <strong data-start="863" data-end="889">2. Key Design Elements</strong></h3>
<ul data-start="890" data-end="1551">
<li data-start="890" data-end="1098">
<p data-start="892" data-end="945"><strong data-start="892" data-end="916">Custom SailPoint API</strong> (developed by SailPoint PS):</p>
<ul data-start="948" data-end="1098">
<li data-start="948" data-end="979">
<p data-start="950" data-end="979">B2B guest user invite/removal</p>
</li>
<li data-start="982" data-end="1024">
<p data-start="984" data-end="1024">Group membership management (RBAC &amp; PIM)</p>
</li>
<li data-start="1027" data-end="1054">
<p data-start="1029" data-end="1054">Account status validation</p>
</li>
<li data-start="1057" data-end="1098">
<p data-start="1059" data-end="1098">Lifecycle events and access attestation</p>
</li>
</ul>
</li>
<li data-start="1100" data-end="1249">
<p data-start="1102" data-end="1136"><strong data-start="1102" data-end="1136">Service Principals (Entra ID):</strong></p>
<ul data-start="1139" data-end="1249">
<li data-start="1139" data-end="1175">
<p data-start="1141" data-end="1175">1 SPN for SailPoint OOTB connector</p>
</li>
<li data-start="1178" data-end="1249">
<p data-start="1180" data-end="1249">1 SPN (TBC) for PowerShell-based functionality (e.g. Defender groups)</p>
</li>
</ul>
</li>
<li data-start="1251" data-end="1551">
<p data-start="1253" data-end="1273"><strong data-start="1253" data-end="1273">I-Request Forms:</strong></p>
<ul data-start="1276" data-end="1551">
<li data-start="1276" data-end="1339">
<p data-start="1278" data-end="1339"><strong data-start="1278" data-end="1289">Form 1:</strong> Trusted Partner Azure Access (B2B guest creation)</p>
</li>
<li data-start="1342" data-end="1422">
<p data-start="1344" data-end="1422"><strong data-start="1344" data-end="1355">Form 2:</strong> Azure Enterprise Landing Zone Access (non-privileged group access)</p>
</li>
<li data-start="1425" data-end="1551">
<p data-start="1427" data-end="1478"><strong data-start="1427" data-end="1438">Form 3:</strong> Updates to Privileged User Request form</p>
<ul data-start="1483" data-end="1551">
<li data-start="1483" data-end="1551">
<p data-start="1485" data-end="1551">Split between built-in Entra ID roles and custom Azure RBAC groups</p>
</li>
</ul>
</li>
</ul>
</li>
</ul>
<hr data-start="1553" data-end="1556">
<h3 data-start="1558" data-end="1605">🔸 <strong data-start="1565" data-end="1605">3. Governance &amp; Attestation Concerns</strong></h3>
<ul data-start="1606" data-end="2013">
<li data-start="1606" data-end="1798">
<p data-start="1608" data-end="1665"><strong data-start="1608" data-end="1650">Unclear ownership and governance model</strong> for B2B users:</p>
<ul data-start="1668" data-end="1798">
<li data-start="1668" data-end="1698">
<p data-start="1670" data-end="1698">Who approves guest creation?</p>
</li>
<li data-start="1701" data-end="1768">
<p data-start="1703" data-end="1768">Who maintains the identity lifecycle (end-dates, renewals, etc.)?</p>
</li>
<li data-start="1771" data-end="1798">
<p data-start="1773" data-end="1798">Who conducts attestation?</p>
</li>
</ul>
</li>
<li data-start="1799" data-end="1914">
<p data-start="1801" data-end="1914"><strong data-start="1801" data-end="1814">Proposal:</strong> Use trusted partner groups per domain (e.g., globant.com) for approvals and set manager attributes.</p>
</li>
<li data-start="1915" data-end="2013">
<p data-start="1917" data-end="2013"><strong data-start="1917" data-end="1931">Challenge:</strong> No clear accountable unit/team defined for B2B governance within the project yet.</p>
</li>
</ul>
<hr data-start="2015" data-end="2018">
<h3 data-start="2020" data-end="2058">🔸 <strong data-start="2027" data-end="2058">4. Technical Considerations</strong></h3>
<ul data-start="2059" data-end="2522">
<li data-start="2059" data-end="2148">
<p data-start="2061" data-end="2148">SailPoint connector in use is ~3 years old, now being enhanced with newer capabilities.</p>
</li>
<li data-start="2149" data-end="2344">
<p data-start="2151" data-end="2168">Integration path:</p>
<ul data-start="2171" data-end="2344">
<li data-start="2171" data-end="2208">
<p data-start="2173" data-end="2208">I-Request triggers API to SailPoint</p>
</li>
<li data-start="2211" data-end="2266">
<p data-start="2213" data-end="2266">SailPoint handles identity provisioning and lifecycle</p>
</li>
<li data-start="2269" data-end="2344">
<p data-start="2271" data-end="2344">Identity Cube in SailPoint stores attributes like end date, manager, etc.</p>
</li>
</ul>
</li>
<li data-start="2346" data-end="2522">
<p data-start="2348" data-end="2419"><strong data-start="2348" data-end="2375">Governance enforcement:</strong> Needs clarity on how SailPoint will handle:</p>
<ul data-start="2422" data-end="2522">
<li data-start="2422" data-end="2445">
<p data-start="2424" data-end="2445">End dates approaching</p>
</li>
<li data-start="2448" data-end="2469">
<p data-start="2450" data-end="2469">Inactive identities</p>
</li>
<li data-start="2472" data-end="2522">
<p data-start="2474" data-end="2522">Manager reassignments after project/team changes</p>
</li>
</ul>
</li>
</ul>
<hr data-start="2524" data-end="2527">
<h3 data-start="2529" data-end="2564">🔸 <strong data-start="2536" data-end="2564">5. Risks &amp; Action Points</strong></h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="_tableWrapper_1rjym_13 group flex w-fit flex-col-reverse">
Area | Key Concern | Action/Next Step
-- | -- | --
Governance | No clear owner of B2B identities/process | Escalate to project leadership for definition of governance structure
Form Design | Forms depend on clear hierarchy & role assignments | Validate approval flows, attribute mapping, and integration logic
Connector Capabilities | Gaps between out-of-box vs. custom functionality | Document exact feature use and what’s custom vs standard
Audit & Compliance | Attestation, lifecycle governance needs clarity for DORA and internal policies | SailPoint team to define reporting & alerting capabilities around identity expiration and review cycles

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button aria-label="Copy Table" class="hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="3280" data-end="3283">
<h3 data-start="3285" data-end="3319">🔸 <strong data-start="3292" data-end="3319">6. Immediate Next Steps</strong></h3>
<ol data-start="3320" data-end="3731">
<li data-start="3320" data-end="3408">
<p data-start="3323" data-end="3408"><strong data-start="3323" data-end="3368">Share SailPoint SME’s API Design Document</strong> – to be reviewed in tomorrow’s session.</p>
</li>
<li data-start="3409" data-end="3504">
<p data-start="3412" data-end="3504"><strong data-start="3412" data-end="3468">Document connector features being used vs. available</strong> – for roadmap and reuse across org.</p>
</li>
<li data-start="3505" data-end="3618">
<p data-start="3508" data-end="3618"><strong data-start="3508" data-end="3545">Align with Mobile4 / Project Team</strong> – define trusted partner approvers, manager model, and governance roles.</p>
</li>
<li data-start="3619" data-end="3731">
<p data-start="3622" data-end="3731"><strong data-start="3622" data-end="3652">Formalise governance model</strong> – ideally outside I-Request to ensure sustainable identity lifecycle controls.</p>
</li>
</ol>
<hr data-start="3733" data-end="3736">
<h3 data-start="3738" data-end="3761">🔸 <strong data-start="3745" data-end="3761">Observations</strong></h3>
<ul data-start="3762" data-end="4052">
<li data-start="3762" data-end="3835">
<p data-start="3764" data-end="3835">Strong collaboration across I-Request, SailPoint, and Governance teams.</p>
</li>
<li data-start="3836" data-end="3938">
<p data-start="3838" data-end="3938">Agreement that lifecycle management (not just access requests) is critical to avoid compliance gaps.</p>
</li>
<li data-start="3939" data-end="4052">
<p data-start="3941" data-end="4052">Proposal to base identity management within SailPoint, with I-Request used solely for initiation and approvals.</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>