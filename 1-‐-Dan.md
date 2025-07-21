Hi Dan,

As discussed, please can you raise a couple of Jira cards to track the issue we’ve identified when using AZZ Accounts with CyberArk—specifically when teams require access to tools outside of the browser.

Context:
We’ve found a current use case for the SQL DBA team, who require access to SQL Server Management Studio (SSMS). Since SSMS cannot be accessed via the browser interface, we granted the DBAs temporary access to their standard accounts as a workaround.

Workaround in place:
CRQ000000714109 – Temporary assignment of SQL Admin permissions on CRD, PAY & EDB PROD environments.
This was necessary due to access constraints encountered with the CyberArk-wrapped AZZ accounts. (See attached CRQ for full details.)

Outstanding Technical Debt:
There is a broader requirement to review how jump servers can be made available for different teams needing GUI-based tooling (e.g. SSMS, Azure Data Studio). Dec and Ian are already aware of this gap (see attached email trail from Frank to Dec).

Please let me know if you need further input or if any additional information is required for the cards.

Regards,
Razmi

Let me know if you'd like help drafting the Jira card content itself or summarizing the CRQ/attached email into a comment format for Jira.





Ask ChatGPT


