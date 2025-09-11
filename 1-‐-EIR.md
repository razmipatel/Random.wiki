Subject: Request to Investigate RDP Session Failure via Azure Bastion (Proxy Path)

Description:
I am experiencing issues establishing an RDP session through Azure Bastion when connecting via the native client (az network bastion rdp). The connection consistently fails when routed through the corporate proxy.

On review of the generated RDP file, both the Bastion Gateway and the Public DNS name resolve to the same endpoint:

bst-69c7500d-f5d1-4027-8404-1c250e09f973.bastion.azure.com


Azure Bastion should use port 443 (HTTPS) for tunnelling the session. My suspicion is that there may be restrictions or firewall inspection rules that are interfering with the RDP gateway traffic encapsulated over HTTPS.

Request:
Please investigate whether:

Outbound traffic to the Bastion FQDN above on TCP/443 is being allowed without SSL/TLS interception or deep packet inspection that could disrupt RDP traffic encapsulated within HTTPS.

There are any proxy/firewall policies that could be blocking or altering Bastion RDP sessions specifically (despite port 443 being generally open).

Confirm whether a direct path (bypassing proxy) to the Bastion FQDN on 443 succeeds.

Additional Details (to be added):

Source hostnames and IPs tested from.

Time/date of last failed attempts.

👉 This phrasing makes it clear:

The endpoint is correct and confirmed.

The expected port (443) is known.

The issue likely lies with proxy/firewall inspection interfering with Bastion’s encapsulated RDP traffic.