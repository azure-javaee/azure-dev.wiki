# Confirm local auth is enabled

You can search `local auth` in [Azure Portal -> Policy -> Compliance](https://ms.portal.azure.com/#view/Microsoft_Azure_Policy/PolicyMenuBlade/~/Compliance)
page to see whether there is policy about disable local auth. Here is a screenshot:

> ![check-policy-about-local-auth](./pictures/check-policy-about-local-auth.png)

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

You can refer to this page to enable local auth for Azure service Bus: 
[Disable local or shared access key authentication with Azure Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/disable-local-authentication#use-portal-to-disable-local-auth)

If you can not enable local auth, it may cause by Azure policy, you can refer to this page to configure the Azure policy:
[Disable local or shared access key authentication with Azure Service Bus # Azure Policy](https://learn.microsoft.com/en-us/azure/service-bus-messaging/disable-local-authentication#azure-policy)

The above 2 links are about Azure Service Bus, for other services that used connection string, you can use same way 
to enable local auth.
