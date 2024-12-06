# Enable local auth to use connection string

Kinds of connection string can't be used if local auth is disabled. Some Azure Policy can disable local auth. 
To enable local auth, you should confirm related policy not take effect in your resource. You can search `local auth` in 
[Azure Portal -> Policy -> Compliance](https://ms.portal.azure.com/#view/Microsoft_Azure_Policy/PolicyMenuBlade/~/Compliance) 
page to see whether there is policy about disable local auth. Here is a screenshot:

> ![check-policy-about-local-auth](./pictures/check-policy-about-local-auth.png)

1. If you didn't find policy about `local auth`, then local auth is enabled.
2. If you find policy about `local auth`, make sure it won't take effect in your resource. You can change scope or add 
exclusion to make it won't take effect in your resource. Here is the screenshot about policy configuring page:

> ![policy-configuration-page](./pictures/policy-configuration-page.png)

# What will happen if local auth disabled

If local auth disabled, `azd up` will return error like this:

```text
ERROR: error executing step command 'provision': deployment failed: 
error deploying infrastructure: deploying to subscription:

Deployment Error Details:
ContainerAppOperationError: Failed to provision revision for container app 'xxx'. 
Error details: The following field(s) are either invalid or missing. 
Field 'configuration.secrets' is invalid with details: 
'Invalid value: "xxx-connectionstring": 
Unable to get value using Managed identity 
/subscriptions/xxx/resourceGroups/xxx/providers/Microsoft.ManagedIdentity/userAssignedIdentities/id-xxx
for secret xxx-connectionstring. 
Error: unable to fetch secret 'xxx-connectionstring' using Managed identity 
'/subscriptions/xxx/resourceGroups/xxx/providers/Microsoft.ManagedIdentity/userAssignedIdentities/id-xxx'';..

TraceID: xxx

Process finished with the exit code 1
```

# Solve the problem caused by local auth disabled

1. Update Azure policy as previous section said.
2. Enable local for your created resource. Refs: 
[Disable local or shared access key authentication with Azure Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/disable-local-authentication#use-portal-to-disable-local-auth)


