I need to update the IAM HLD with the Multi Region updates. Take a look at the ELZ HLD for all the context and how I need to incorporate the Identity related topics into the IAM one.

Also look at the Network HLD for an idea on how I can update the IAM HLD using green fonts.

I will add new updated diagrams in the IAM HLD later, but for now I need to update the content. 

Some items to include.
1 - We will maintain single subs for platform level (Identity, Connectivity and Management.
2 - We will add new region specific subs for Pre Prod and Prod under in-scope Management Groups for M4 specific workloads.
3 - We will use existing RBAC groups for platform subscriptions. 
4 - We will use new RBAC groups for region specific subscriptions and workloads contained in these new subscriptions 
5 - SP-Identity will continue to manage Entra groups and create subscriptions.
6 - We will create new SP for region specific workload deployments for the new region specific subscriptions
7 - the new region code is SDC.

So start with what I should be updating and present it to me section by section keeping the existing IAM HLD sections and structure. 