# Fix problem about cannot fetch secret xxx connection string

When run `azd up` which includes connect to Azure Service by connection string, if `azd up` returns error like this:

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

It may be caused by local auth disables. You can refer to this page to enable local auth for Azure service Bus: 
[Disable local or shared access key authentication with Azure Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/disable-local-authentication#use-portal-to-disable-local-auth)

If you can not enable local auth, it may cause by Azure policy, you can refer to this page to configure the Azure policy:
[Disable local or shared access key authentication with Azure Service Bus # Azure Policy](https://learn.microsoft.com/en-us/azure/service-bus-messaging/disable-local-authentication#azure-policy)

The above 2 links are about Azure Service Bus, for other services that used connection string, you can use same way 
to enable local auth.