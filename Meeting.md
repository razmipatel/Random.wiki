Subject: Request for Security Team Guidance: Secret Rotation and Credential Inventory

Hi Security Team,

I’m following up on a recent discussion with the Identity team about secret rotation and credential inventory for service principals in Entra ID. The Identity team mentioned that your team has published the wiki article detailing the 30-day rotation frequency, and they suggested I reach out to you for guidance on how best to align our approach with security standards.

Currently, we’re using CyberArk as our secrets management solution for on-prem applications. However, for our cloud workloads (including Azure Key Vault), we’re trying to establish a clear path forward—especially considering the 30-day rotation standard highlighted in the Azure Key Vault wiki article.

Could you please share your recommendations or best practices for:

Implementing the 30-day rotation frequency for secrets and credentials in Azure Key Vault.

Any special considerations or challenges for using CyberArk in conjunction with cloud-native solutions like Azure Key Vault.

Additional security considerations (e.g., certificate management for services like Kafka, Confluent, or app-specific connectors such as SailPoint).

Let me know if there’s any documentation or input you’d like us to provide to support this discussion.

Thanks in advance for your help!

Best regards,
Razmi