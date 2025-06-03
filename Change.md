<html>
<body>
<!--StartFragment--><h3 data-start="181" data-end="204"><strong data-start="185" data-end="202">Change Title:</strong></h3>
<p data-start="205" data-end="288">Grant Directory Readers Role to Azure SQL Managed Instance for Entra ID Integration</p>
<h3 data-start="290" data-end="325"><strong data-start="294" data-end="323">CR Number / Reference ID:</strong></h3>
<p data-start="326" data-end="342">CRQ0000000708275</p>
<h3 data-start="344" data-end="376"><strong data-start="348" data-end="374">Requestor Name / Team:</strong></h3>
<p data-start="377" data-end="414">Neha Sahadeva / MSSQL Deployment Team</p>
<h3 data-start="416" data-end="439"><strong data-start="420" data-end="437">Change Owner:</strong></h3>
<p data-start="440" data-end="471">Azure Platform Engineering Team</p>
<h3 data-start="473" data-end="495"><strong data-start="477" data-end="493">Environment:</strong></h3>
<p data-start="496" data-end="563">Production – Azure SQL Managed Instance: <code data-start="537" data-end="563">mssql-mi-edb-tst-neu-001</code></p>
<hr data-start="565" data-end="568">
<h3 data-start="570" data-end="597"><strong data-start="574" data-end="597">Change Description:</strong></h3>
<p data-start="599" data-end="823"><strong data-start="599" data-end="625">Purpose of the Change:</strong><br data-start="625" data-end="628">
To enable the Managed Identity (UMI) of the Azure SQL Managed Instance (<code data-start="700" data-end="726">mssql-mi-edb-tst-neu-001</code>) to read from Microsoft Entra ID (Azure AD) and assign the Entra admin for SQL Managed Instance.</p>
<p data-start="825" data-end="1020"><strong data-start="825" data-end="850">Detailed Description:</strong><br data-start="850" data-end="853">
The change involves granting the Directory Readers role to the Managed Identity (UMI) of the SQL Managed Instance to resolve deployment errors. This allows the UMI to:</p>
<p data-start="1022" data-end="1223">✅ Create Microsoft Entra logins for SQL Managed Instance<br data-start="1078" data-end="1081">
✅ Change the Microsoft Entra admin for SQL Managed Instance<br data-start="1140" data-end="1143">
✅ Access Entra ID user, group, and application information via Microsoft Graph</p>
<p data-start="1225" data-end="1269">The following permissions will be granted:</p>
<ul data-start="1270" data-end="1343">
<li data-start="1270" data-end="1289">
<p data-start="1272" data-end="1289"><code data-start="1272" data-end="1287">User.Read.All</code></p>
</li>
<li data-start="1290" data-end="1316">
<p data-start="1292" data-end="1316"><code data-start="1292" data-end="1314">GroupMember.Read.All</code></p>
</li>
<li data-start="1317" data-end="1343">
<p data-start="1319" data-end="1343"><code data-start="1319" data-end="1341">Application.Read.All</code></p>
</li>
</ul>
<p data-start="1345" data-end="1510">This is in line with Microsoft documentation:<br data-start="1390" data-end="1393">
👉 <a data-start="1396" data-end="1510" rel="noopener" target="_new" class="" href="https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-directory-readers-role?view=azuresql">https://learn.microsoft.com/en-us/azure/azure-sql/database/authentication-aad-directory-readers-role?view=azuresql</a></p>
<hr data-start="1512" data-end="1515">
<h3 data-start="1517" data-end="1556"><strong data-start="1521" data-end="1556">Justification &amp; Business Impact</strong></h3>
<p data-start="1558" data-end="1807"><strong data-start="1558" data-end="1585">Business Justification:</strong><br data-start="1585" data-end="1588">
The Directory Readers role is required for SQL Managed Instances to integrate with Entra ID and perform identity-related tasks. This change ensures successful deployment and operation of managed identities for MSSQL MI.</p>
<p data-start="1809" data-end="2020"><strong data-start="1809" data-end="1840">Security/Compliance Impact:</strong><br data-start="1840" data-end="1843">
This change aligns with Microsoft best practices and compliance requirements for Azure SQL MI identity management, supporting CIS and NIST guidelines for secure identity access.</p>
<p data-start="2022" data-end="2076"><strong data-start="2022" data-end="2051">Risk of Not Implementing:</strong><br data-start="2051" data-end="2054">
Without this change:</p>
<ul data-start="2077" data-end="2284">
<li data-start="2077" data-end="2147">
<p data-start="2079" data-end="2147">SQL Managed Instance will not be able to manage Entra admin roles.</p>
</li>
<li data-start="2148" data-end="2209">
<p data-start="2150" data-end="2209">Deployment and admin tasks relying on Entra ID will fail.</p>
</li>
<li data-start="2210" data-end="2284">
<p data-start="2212" data-end="2284">Increased risk of operational disruption and delay in project timelines.</p>
</li>
</ul>
<hr data-start="2286" data-end="2289">
<h3 data-start="2291" data-end="2314"><strong data-start="2295" data-end="2314">Risk Assessment</strong></h3>
<p data-start="2316" data-end="2437"><strong data-start="2316" data-end="2338">Change Risk Level:</strong><br data-start="2338" data-end="2341">
Low – Minimal impact expected as the change involves a scoped Directory Readers role assignment.</p>
<p data-start="2439" data-end="2463"><strong data-start="2439" data-end="2461">Potential Impacts:</strong></p>
<ul data-start="2464" data-end="2579">
<li data-start="2464" data-end="2501">
<p data-start="2466" data-end="2501">No downtime for running workloads</p>
</li>
<li data-start="2502" data-end="2579">
<p data-start="2504" data-end="2579">No impact on existing user access or data within the SQL Managed Instance</p>
</li>
</ul>
<p data-start="2581" data-end="2611"><strong data-start="2581" data-end="2609">Security Considerations:</strong></p>
<ul data-start="2612" data-end="2758">
<li data-start="2612" data-end="2671">
<p data-start="2614" data-end="2671">Change is limited to read-only permissions in Entra ID.</p>
</li>
<li data-start="2672" data-end="2758">
<p data-start="2674" data-end="2758">Only authorized personnel (Privileged Role Administrator) can grant this permission.</p>
</li>
</ul>
<hr data-start="2760" data-end="2763">
<h3 data-start="2765" data-end="2786"><strong data-start="2769" data-end="2786">Rollback Plan</strong></h3>
<p data-start="2788" data-end="2812"><strong data-start="2788" data-end="2810">Rollback Strategy:</strong></p>
<ul data-start="2813" data-end="2973">
<li data-start="2813" data-end="2904">
<p data-start="2815" data-end="2904">Remove the Directory Readers role assignment from the Managed Identity if issues arise.</p>
</li>
<li data-start="2905" data-end="2973">
<p data-start="2907" data-end="2973">Validate that no further access to Entra ID persists post-removal.</p>
</li>
</ul>
<p data-start="2975" data-end="3018"><strong data-start="2975" data-end="3002">Rollback Time Estimate:</strong><br data-start="3002" data-end="3005">
~15 minutes</p>
<p data-start="3020" data-end="3114"><strong data-start="3020" data-end="3032">Tested?:</strong><br data-start="3032" data-end="3035">
Yes – rollback involves straightforward removal of role assignment in Entra ID.</p>
<hr data-start="3116" data-end="3119">
<h3 data-start="3121" data-end="3150"><strong data-start="3125" data-end="3150">Pre-Change Validation</strong></h3>
<p data-start="3152" data-end="3180"><strong data-start="3152" data-end="3178">Validation Activities:</strong></p>
<ul data-start="3181" data-end="3386">
<li data-start="3181" data-end="3231">
<p data-start="3183" data-end="3231">Confirm the UMI of <code data-start="3202" data-end="3228">mssql-mi-edb-tst-neu-001</code>.</p>
</li>
<li data-start="3232" data-end="3279">
<p data-start="3234" data-end="3279">Verify no duplicate role assignments exist.</p>
</li>
<li data-start="3280" data-end="3386">
<p data-start="3282" data-end="3386">Validate the error message: "Server identity does not have Azure Active Directory Readers permission."</p>
</li>
</ul>
<p data-start="3388" data-end="3501"><strong data-start="3388" data-end="3414">Stakeholder Approvals:</strong><br data-start="3414" data-end="3417">
✅ MSSQL Deployment Team<br data-start="3440" data-end="3443">
✅ Security Architect<br data-start="3463" data-end="3466">
✅ Azure Platform Engineering Team</p>
<hr data-start="3503" data-end="3506">
<h3 data-start="3508" data-end="3535"><strong data-start="3512" data-end="3535">Implementation Plan</strong></h3>
<p data-start="3537" data-end="3602"><strong data-start="3537" data-end="3555">Change Window:</strong><br data-start="3555" data-end="3558">
Scheduled for 4th June 2025, 22:00–22:30 GMT</p>
<p data-start="3604" data-end="3915"><strong data-start="3604" data-end="3614">Steps:</strong><br data-start="3614" data-end="3617">
1️⃣ Identify the UMI of the SQL Managed Instance: <code data-start="3667" data-end="3693">mssql-mi-edb-tst-neu-001</code>.<br data-start="3694" data-end="3697">
2️⃣ In Microsoft Entra admin center, assign the <code data-start="3745" data-end="3764">Directory Readers</code> role to this UMI.<br data-start="3782" data-end="3785">
3️⃣ Validate assignment by checking Entra ID roles.<br data-start="3836" data-end="3839">
4️⃣ Confirm successful deployment and ability to read Entra admin details.</p>
<p data-start="3917" data-end="3942"><strong data-start="3917" data-end="3940">Resources Involved:</strong></p>
<ul data-start="3943" data-end="4027">
<li data-start="3943" data-end="3970">
<p data-start="3945" data-end="3970">Azure Platform Engineer</p>
</li>
<li data-start="3971" data-end="4000">
<p data-start="3973" data-end="4000">MSSQL Deployment Engineer</p>
</li>
<li data-start="4001" data-end="4027">
<p data-start="4003" data-end="4027">Entra ID Administrator</p>
</li>
</ul>
<hr data-start="4029" data-end="4032">
<h3 data-start="4034" data-end="4064"><strong data-start="4038" data-end="4064">Post-Change Validation</strong></h3>
<p data-start="4066" data-end="4089"><strong data-start="4066" data-end="4087">Success Criteria:</strong></p>
<ul data-start="4090" data-end="4297">
<li data-start="4090" data-end="4151">
<p data-start="4092" data-end="4151">SQL Managed Instance can now read Entra ID admin details.</p>
</li>
<li data-start="4152" data-end="4217">
<p data-start="4154" data-end="4217">No deployment errors related to directory reader permissions.</p>
</li>
<li data-start="4218" data-end="4297">
<p data-start="4220" data-end="4297"><code data-start="4220" data-end="4246">mssql-mi-edb-tst-neu-001</code> able to change Entra admin via Azure SQL settings.</p>
</li>
</ul>
<p data-start="4299" data-end="4323"><strong data-start="4299" data-end="4321">Testing Conducted:</strong></p>
<ul data-start="4324" data-end="4430">
<li data-start="4324" data-end="4371">
<p data-start="4326" data-end="4371">Validate ability to create Entra ID logins.</p>
</li>
<li data-start="4372" data-end="4430">
<p data-start="4374" data-end="4430">Test admin role assignment functionality in Azure SQL.</p>
</li>
</ul>
<p data-start="4432" data-end="4454"><strong data-start="4432" data-end="4452">Monitoring Plan:</strong></p>
<ul data-start="4455" data-end="4581">
<li data-start="4455" data-end="4513">
<p data-start="4457" data-end="4513">Review Azure Activity Logs for role assignment events.</p>
</li>
<li data-start="4514" data-end="4581">
<p data-start="4516" data-end="4581">Monitor error logs for any further "identity forbidden" issues.</p>
</li>
</ul>
<hr data-start="4583" data-end="4586">
<h3 data-start="4588" data-end="4614"><strong data-start="4592" data-end="4614">Communication Plan</strong></h3>
<p data-start="4616" data-end="4644"><strong data-start="4616" data-end="4642">Notification Channels:</strong></p>
<ul data-start="4645" data-end="4693">
<li data-start="4645" data-end="4654">
<p data-start="4647" data-end="4654">Teams</p>
</li>
<li data-start="4655" data-end="4664">
<p data-start="4657" data-end="4664">Email</p>
</li>
<li data-start="4665" data-end="4693">
<p data-start="4667" data-end="4693">Change Management Portal</p>
</li>
</ul>
<p data-start="4695" data-end="4730"><strong data-start="4695" data-end="4728">Contact Points During Change:</strong></p>
<ul data-start="4731" data-end="4801">
<li data-start="4731" data-end="4766">
<p data-start="4733" data-end="4766">On-call engineer: [Insert name]</p>
</li>
<li data-start="4767" data-end="4801">
<p data-start="4769" data-end="4801">Escalation: Security Architect</p>
</li>
</ul>
<p data-start="4803" data-end="4832"><strong data-start="4803" data-end="4830">End-User Communication:</strong></p>
<ul data-start="4833" data-end="4906">
<li data-start="4833" data-end="4906">
<p data-start="4835" data-end="4906">Not required – change does not impact end-user access or functionality.</p>
</li>
</ul>
<hr data-start="4908" data-end="4911">
<h3 data-start="4913" data-end="4930"><strong data-start="4917" data-end="4930">Approvals</strong></h3>
<p data-start="4932" data-end="5096">✅ Technical Owner: [Insert name]<br data-start="4964" data-end="4967">
✅ Security Architect: [Insert name]<br data-start="5002" data-end="5005">
✅ Change Manager / CAB: [Insert name]<br data-start="5042" data-end="5045">
✅ Customer or Business Stakeholder: Neha Sahadeva</p>
<hr data-start="5098" data-end="5101">
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
✅ Change Request Checklist | Status | Notes
-- | -- | --
Pre-change validation complete | ✔ | Permissions & roles reviewed
Rollback plan defined & tested | ✔ | Role assignment can be reverted
Stakeholders notified | ✔ | Deployment & Security teams aligned
CAB approval received | ✔ | Scheduled for approved change window
Post-change monitoring enabled | ✔ | Logs & access reviews planned

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="5517" data-end="5520">
<p data-start="5522" data-end="5693" data-is-last-node="" data-is-only-node="">Would you like me to create a formal document (e.g., in Word format) for this change request? Let me know if there’s any other information you’d like to include or adjust!</p><!--EndFragment-->
</body>
</html>