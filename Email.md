Hi all,

I agree with Dec’s assessment—if this access model is intended for both the Operations and Applications teams, and is not workload-dependent, then leveraging Azure Bastion could be an effective and secure approach.

Specifically:

Azure Bastion (Premium SKU) allows us to:

Enable access through Entra ID groups, providing centralised identity control and governance.

Use session recording capabilities for auditing and compliance.

Avoid exposing VMs directly to the internet or managing individual jump hosts or VDI infrastructure.

This aligns well with our goal of minimising lateral movement and securing privileged access pathways while simplifying operational access patterns.

Additional considerations:

Just-In-Time (JIT) VM access could be layered in to further reduce standing access, particularly for admin-level tasks.

Privileged Access Workstations (PAW) or Privileged Access Strategy should be evaluated to control the endpoints from which Ops and App teams initiate their sessions.

Ensure all access via Bastion is audited and monitored through Defender for Cloud and integrated with Microsoft Sentinel, if applicable.

Bastion's integration with PIM could help enforce time-bound access even for role-based access assignments within Entra ID.

Let me know if we’d like to explore this further in the LLD/IAM artefact or on a quick call.

Regards,
Razmi