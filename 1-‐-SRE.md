Hi Fabio, Leandro,

Just wanted to bring us together to get some clarification on the SRE Agent Administrator role and the appropriate account type under AIB's security standards.

I've created a PIM-enabled security group with Fabio and Francesco's standard accounts as eligible members, so the immediate access requirement is addressed.

The question is whether the **SRE Agent Administrator** role should require dedicated AZZ accounts or whether standard accounts with PIM are acceptable.

Fabio's point is that the underlying agent configuration and infrastructure are managed through Terraform, while the Administrator role is primarily used for operational activities such as managing skills, scheduled tasks and incident response plans.

My concern is that these permissions still allow users to modify how the service operates, so we need to establish whether they fall under AIB's privileged access requirements.

**Leandro, could you advise on the appropriate approach?** Happy to arrange a quick call so we can agree on the model and move forward.

Thanks both.
