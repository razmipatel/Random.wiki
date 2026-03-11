<head></head>

Subject = Help with Entra ID Access Package Certification Configuration
Hi Usha,

I hope you’re well.

Urszula kindly helped me run a quick test certification today for the Entra ID application to check whether **Access Packages** can be certified through SailPoint.

At the moment, the certification is **not returning Access Packages**. Instead, it appears to be returning other items such as roles/licenses, which suggests the application may not be configured to expose **Access Packages as certifiable entitlements**.

What we are trying to achieve is for **only the Access Package itself to appear in the certification**, rather than the underlying groups. If the Access Package is revoked, Entra ID will then remove the user from the associated groups automatically.

Would you be able to help check the application configuration and confirm whether the **Access Package object type can be set as the certifiable entitlement** for the Entra ID application?

Happy to jump on a quick call if that’s easier.

Thanks very much for your help.

Best regards,  
Razmi