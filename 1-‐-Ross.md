Hi Ross,

As discussed yesterday, we first need to confirm that the DBA must have access to SSMS for both PP and Prod. If there is no viable alternative (e.g., Azure Portal or Cloud Shell) to perform these activities, we’ll need to work toward a solution—though this may take some time, especially if it involves exploring a Jump Server approach.

I had previously raised CRQ000000714109 to temporarily enable the DBAs to access the CRD, PAY, and EBD value streams using their standard accounts for this very reason.

You mentioned that once Liquibase is in place, DBAs shouldn’t need to use SSMS and that any database restore operations could be handled via the Portal or PowerShell. If that’s the case, we should aim to streamline this accordingly.

That said, I don’t see a clear distinction between options 2 and 3 in your proposal. Both Liz and Eoin already have access to the groups via their AZZ accounts, so it appears functionally equivalent. Could you please clarify if there’s a technical or process difference between them?

Appreciate your help in progressing this.

Kind regards,
Razmi