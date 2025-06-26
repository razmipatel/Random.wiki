<html>
<body>
<!--StartFragment--><h3 data-start="94" data-end="128"> Key Outcomes and Agreements</h3>
<ol data-start="130" data-end="2198">
<li data-start="130" data-end="525">
<p data-start="133" data-end="179"><strong data-start="133" data-end="178">SailPoint Schema &amp; IR Request Integration</strong>:</p>
<ul data-start="183" data-end="525">
<li data-start="183" data-end="295">
<p data-start="185" data-end="295">Final architecture agreed: a <em data-start="214" data-end="231">new schema/view</em> will be created in the production database (not a separate DB).</p>
</li>
<li data-start="299" data-end="396">
<p data-start="301" data-end="396">IR Request Team will query this schema for identity data, limited strictly to the defined view.</p>
</li>
<li data-start="400" data-end="525">
<p data-start="402" data-end="525">Allows more granular access reviews and audit trails by enabling visibility into what users are entitled to, via SailPoint.</p>
</li>
</ul>
</li>
<li data-start="527" data-end="879">
<p data-start="530" data-end="572"><strong data-start="530" data-end="571">Delivery Timeline &amp; Resource Planning</strong>:</p>
<ul data-start="576" data-end="879">
<li data-start="576" data-end="626">
<p data-start="578" data-end="626">Target delivery is <strong data-start="597" data-end="625">by end of Q3 (September)</strong>.</p>
</li>
<li data-start="630" data-end="722">
<p data-start="632" data-end="722">Professional Services estimated <strong data-start="664" data-end="678">40+20 days</strong> for schema creation and domain integration.</p>
</li>
<li data-start="726" data-end="879">
<p data-start="728" data-end="879">Pushback was noted on the additional effort needed for integrating extra AD domains—team consensus was to <strong data-start="834" data-end="863">include all three domains</strong> from the start.</p>
</li>
</ul>
</li>
<li data-start="881" data-end="1231">
<p data-start="884" data-end="911"><strong data-start="884" data-end="910">B2B Onboarding Process</strong>:</p>
<ul data-start="915" data-end="1231">
<li data-start="915" data-end="979">
<p data-start="917" data-end="979">A dedicated IR Request form for external B2B users is planned.</p>
</li>
<li data-start="983" data-end="1076">
<p data-start="985" data-end="1076">Integration will send approved B2B data to SailPoint via a secured API (under development).</p>
</li>
<li data-start="1080" data-end="1231">
<p data-start="1082" data-end="1231">Demo conducted using SailPoint SME’s private instance; integration into AIB dev environment pending and will follow security standards (e.g., OAuth).</p>
</li>
</ul>
</li>
<li data-start="1233" data-end="1559">
<p data-start="1236" data-end="1277"><strong data-start="1236" data-end="1276">Security &amp; Compliance Considerations</strong>:</p>
<ul data-start="1281" data-end="1559">
<li data-start="1281" data-end="1376">
<p data-start="1283" data-end="1376">Recent discovery: some SailPoint APIs were <strong data-start="1326" data-end="1354">unsecured until recently</strong>—now being remediated.</p>
</li>
<li data-start="1380" data-end="1449">
<p data-start="1382" data-end="1449">Secure API standards for AIB being developed (ref: Ield Gallagher).</p>
</li>
<li data-start="1453" data-end="1559">
<p data-start="1455" data-end="1559">SailPoint will be used to capture and certify privileged accounts, including CyberArk-tagged identities.</p>
</li>
</ul>
</li>
<li data-start="1561" data-end="1856">
<p data-start="1564" data-end="1599"><strong data-start="1564" data-end="1598">Audit &amp; Reporting Requirements</strong>:</p>
<ul data-start="1603" data-end="1856">
<li data-start="1603" data-end="1695">
<p data-start="1605" data-end="1695">All logs (Azure Activity, Sign-in, etc.) already flow to <strong data-start="1662" data-end="1679">Log Analytics</strong> and <strong data-start="1684" data-end="1694">QRadar</strong>.</p>
</li>
<li data-start="1699" data-end="1763">
<p data-start="1701" data-end="1763">Need to <strong data-start="1709" data-end="1739">include Managed Identities</strong> in attestation reports.</p>
</li>
<li data-start="1767" data-end="1856">
<p data-start="1769" data-end="1856">Manual quarterly reports in place; long-term vision is to have SailPoint automate this.</p>
</li>
</ul>
</li>
<li data-start="1858" data-end="2198">
<p data-start="1861" data-end="1896"><strong data-start="1861" data-end="1895">Future Governance Enhancements</strong>:</p>
<ul data-start="1900" data-end="2198">
<li data-start="1900" data-end="1991">
<p data-start="1902" data-end="1991">Retrospective audit of AD groups: flagging any group with ADM/AZZ accounts as privileged.</p>
</li>
<li data-start="1995" data-end="2086">
<p data-start="1997" data-end="2086">Begin tracking Azure user-assigned managed identities and align with GRC/audit workflows.</p>
</li>
<li data-start="2090" data-end="2198">
<p data-start="2092" data-end="2198">SailPoint certification processes to include Azure-native identities and be extended to group memberships.</p>
</li>
</ul>
</li>
</ol>
<hr data-start="2200" data-end="2203">
<h3 data-start="2205" data-end="2224">🔸 Action Items</h3>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Owner | Action | Due
-- | -- | --
SailPoint SME | Transition demo to secured AIB dev environment | TBD
Razmi | Check if SailPoint can ingest & manage Azure managed identities | Next Sync
Ield Gallagher | Send API security standards & status to Razmi | ASAP
Security Team | Align API security & certification reporting standards | In Progress
All | Confirm quarterly identity reports include new schema & Azure identities | Before Q3 deadline
Nick / Governance | Share use cases for lifecycle management & certification (Azure + SailPoint + CyberArk) | Next Tuesday meeting
Darryl / Simon | Coordinate strategic SailPoint roadmap including Azure cloud alignment | Ongoing

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="2970" data-end="2973">
<h3 data-start="2975" data-end="2992">🔹 Next Steps</h3>
<ul data-start="2994" data-end="3299">
<li data-start="2994" data-end="3051">
<p data-start="2996" data-end="3051"><strong data-start="2996" data-end="3023">Weekly working sessions</strong> to be scheduled (Tuesdays).</p>
</li>
<li data-start="3052" data-end="3160">
<p data-start="3054" data-end="3160">Security SME (Sean) to collaborate with SailPoint SME to ensure all APIs meet AIB’s security requirements.</p>
</li>
<li data-start="3161" data-end="3299">
<p data-start="3163" data-end="3299">Full alignment needed across IR Request, CyberArk, SailPoint, and Azure teams for integrated identity lifecycle and compliance coverage.</p></li></ul><!--EndFragment-->
</body>
</html>