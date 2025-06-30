CMDB entry - Ensure the application owner has created a CMDB entry for the application.
Test/Production > Route to live
Business / technical owners
SIEM integration, types of data connectors
Certificates/secrets/federated credentials/API keyts
Is it internet facing?
Cam it support private endpoints?
Machine scope - location, SaaS, PaaS, physical?
Logging mechanisms
Events logged, sample logs?
Security use cases? Data exfiltration, unauthorised access, Privileged user activity, etc.
Incident response? define teams and workflow
Volume of data
Data residency and redundancy
Access Matrix: Ensure that an Access Matrix has been completed for the application


SSO
Know the application’s attributes and claims for SSO, such as SAML metadata, certificates, and test environment availability.
Access Matrix: Ensure that an Access Matrix has been completed for the application
List of users and groups requirement access


Enterprise Application Type
Gallery App
Non-Gallery App

Authentication Method	• SAML	• Open ID Connect (OIDC)
Provisioning Method
Type A: SAML response contains AD Groups as “roles” whereby the permissions are dictated by the groups
Type B: Standard group with all users whereby permissions are decided by the application itself
Type C: Describe here
Environment Required
 - Development
 - Test
 - Pre-Production
 - Production

Type of accounts in Scope for SSO
AIB accounts
Non-AIB / B2B accounts
Devices in Scope for SSO
AIB Owned & Managed Devices
BYOD iOS/Android
BYOD Laptop/PC
	
Number of Users (Max)		
User Types using SSO	
• Standard Users	
• Privileged Users

Number of AIB owned Devices (Max)		
App Logo (215 x 215 pixel .png)	
Can we integrate SSO whilst the current sign in method is being used?	
 - Yes, we support multiple sign in methods simultaneously. 
 - No, parallel sign in methods are unsupported.