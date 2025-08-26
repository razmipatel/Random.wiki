Afroz Aliya (LTIMINDTREE LIMITED) (External)
Yes, I can confirm that in the authentication type, you will find a dropdown for Microsoft Entra ID.
can you please share screenshot?
 
 
We can confirm this by deploying a Linux VM.
Afroz Aliya (LTIMINDTREE LIMITED)
Hi Razmi, could you please review the document below?     It explains that Entra ID is only supported for SSH connections on Linux VMs.  https://learn.microsoft.com/en-us/azure/bastion/bastion-connect-vm-ssh-linux#microsoft-entra-id-authentication
 
 
Afroz Aliya (LTIMINDTREE LIMITED) (External)
Hi Razmi, could you please review the document below?     It explains that Entra ID is only supported for SSH connections on Linux VMs.  https://learn.microsoft.com/en-us/azure/bastion/bastion-connect-vm-ssh-linux#microsoft-entra-id-authentication
this is not the case. Of course Windows login with Entra ID is supported, 
https://docs.azure.cn/en-us/entra/identity/devices/howto-vm-sign-in-azure-ad-windows#sign-in-by-using-microsoft-entra-credentials-to-a-windows-vm
Sign in to a Windows virtual machine in Azure by using Microsoft Entra ID | Azure Docs
Learn how to sign in to an Azure VM that's running Windows by using Microsoft Entra authentication.
 
Afroz Aliya (LTIMINDTREE LIMITED) (External)
📷
thanks for sharing. I wanted to confirm that that is an option in the dropdown
 
Razmi Patel (c) (External)
this is not the case. Of course Windows login with Entra ID is supported,   https://docs.azure.cn/en-us/entra/identity/devices/howto-vm-sign-in-azure-ad-windows#sign-in-by-using-microsoft-entra-credentials-to-a-windows-vm
I'm not completely sure about this part. As noted in the document I shared, Entra ID is only supported on Linux VMs, and I've included the relevant details. For further clarity, I recommend deploying a Linux-based VM to check if you can see the authentication type listed as entra 
 
this seems crazy to me that while Entra ID login is supported natively in Windows, Bastion only supports it for Linux. 
 
This is using the native client
 
Thank you for the update. Would it be possible to create a Linux VM and test it through Bastion?
 
YEs doing that now
 
Any luck ?
 
Can you see authentication listed as Microsoft Entra ID?
 
Sorry, I'll have to let you know on Monday. I'm deploying a windows 11 client and also a linux server to test with.
 
Have a nice weekend Ali
 
Hi Ali,
Linux VM lets me sign in as current user with Entra ID. 
I am trying with Windows 11 now.
 
Hi Razmi, thanks for confirming. It’s working from the Linux VM.
 
Could you please request an official statement from the Bastion team regarding Entra ID authentication to Windows? It would be helpful to know if this capability is on their roadmap. I’ll need this as supporting information to explain why Bastion cannot be used in our case and to demonstrate that we have already tested this scenario.
 
If needed, I can also involve the Microsoft Support Account Manager for AIB to help escalate this request with the Bastion team.
 
Razmi Patel (c)
📷   This is using the native client
also on the Native Client, any idea how to troubleshoot this error?
 
without bastion can you connect using Entra ID ? 
 
Razmi Patel (c) (External)
Could you please request an official statement from the Bastion team regarding Entra ID authentication to Windows? It would be helpful to know if this capability is on their roadmap. I’ll need this as supporting information to explain why Bastion cannot be used in our case and to demonstrate that w…
Razmi , I will be the one who will be handling bastion issue. 
 
Afroz Aliya (LTIMINDTREE LIMITED) (External)
without bastion can you connect using Entra ID ?
I will test and get back to you
 
Afroz Aliya (LTIMINDTREE LIMITED) (External)
Razmi , I will be the one who will be handling bastion issue.
I understand you are handling the issue.
But if using Bastion to authenticate to a Windows device with Entra ID authentication is unsupported but the documentation doesn't clearly state this, then I will need something to go back to management with. We would also like to understand if this is on the development roadmap for Bastion as well. Seems like a perfectly reasonable request and is fully supported on Linux
 
Based (Windows) is currently being deployed, but we haven't received confirmation from Microsoft yet.
If there are any updates, a public document will be published.
You have completed the necessary testing in your environment, and similar tests on a Linux VM have shown successful logins without issues.
According to the Bastion documentation, Microsoft Entra ID Bastion login is currently supported for Linux.
I also checked with my senior advisor and received the same feedback.
 
Afroz Aliya (LTIMINDTREE LIMITED) (External)
Hi Razmi, could you please review the document below?     It explains that Entra ID is only supported for SSH connections on Linux VMs.  https://learn.microsoft.com/en-us/azure/bastion/bastion-connect-vm-ssh-linux#microsoft-entra-id-authentication
This is related to SSH connections to Linux.
 
On the Windows RDP documentation page, there is no similar support statement.
[Connect to a Windows VM using RDP - Azure Bastion | Microsoft Learn](https://learn.microsoft.com/en-us/azure/bastion/bastion-connect-vm-rdp-windows)
Connect to a Windows VM using RDP - Azure Bastion | Microsoft Learn
Learn how to use Azure Bastion to connect to Windows VM using RDP.
 
https://learn.microsoft.com/en-us/azure/bastion/bastion-faq#aadj
Azure Bastion FAQ | Microsoft Learn
Learn about frequently asked questions for Azure Bastion.
 
I would expect to see a similar notice for RDP connections
 
 
Afroz Aliya (LTIMINDTREE LIMITED) (External)
https://learn.microsoft.com/en-us/azure/bastion/bastion-faq#aadj
Thank you, this is clear now. Can we ask the team if this is on the roadmap?
 
and  I will continue to test RDP with the native client tomorrow
 
Razmi Patel (c) (External)
Thank you, this is clear now. Can we ask the team if this is on the roadmap?
yes in process, but not yet deployed, if you request you have that feature, we do have page , where you can address your concern directly. let me look into that. 
 
Razmi Patel (c) (External)
and  I will continue to test RDP with the native client tomorrow
yes please
 
Afroz Aliya (LTIMINDTREE LIMITED)
yes in process, but not yet deployed, if you request you have that feature, we do have page , where you can address your concern directly. let me look into that.
kind of a feedback form, where you can address this.