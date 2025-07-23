Hi Ross,

Thanks for the follow-up.

As we discussed yesterday, we first need to confirm whether DBAs must have access to SSMS for both PP and Prod. If there’s no alternative like Azure Portal or Cloud Shell for carrying out the required tasks, we’ll need to figure out a solution — though that may take a bit of time, especially if we need to look into using a Jump server.

I had previously raised CRQ000000714109 to give the DBAs temporary access to the CRD, PAY, and EBD value streams using their standard accounts for this reason.

You mentioned that once Liquibase is in place, the DBAs won’t need SSMS, and restores can be handled through the Portal or PowerShell. If that’s still the plan, it could simplify things.

On the options you shared — I’m not seeing a real difference between 2 and 3. Liz and Eoin already have access to the groups via their AZZ accounts, so both options seem to achieve the same outcome. Can you clarify if there's a key difference I'm missing?

Let me know what you think.

Cheers,
Razmi