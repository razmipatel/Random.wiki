Subject: Support Request: ACR Pull Fails with “Access Denied” for Service Principal

Hello Support Team,

We’re encountering issues with our ACR pull operations using a service principal (AIB-SP-CloudBees-PES-DEV) for the container registry acrpeslzdevneu001.azurecr.io. Despite assigning explicit AcrPull and Contributor roles, the pull operation consistently fails with:

css
Copy
Edit
error pulling image configuration: download failed after attempts=1: denied: {"errors":[{"code":"DENIED","message":"requested access to the resource is denied"}]}
Here’s what we’ve tried so far:

Verified that the service principal has AcrPull and Contributor roles assigned at the registry scope.

Confirmed that other images from the same registry pull successfully.

Double-checked that the target image (aib_msf/mb4-assisted-sales-support:0.11.0) exists and is accessible.

We would appreciate your assistance in troubleshooting this persistent “access denied” error, as it seems inconsistent with other successful pulls from the same registry.

Please let us know if you need logs, further context, or access to our environment.

Thanks for your support!

Best regards,
Razmi

