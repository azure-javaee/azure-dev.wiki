
# 1. Policy about local auth 

## 1.1. Enable local auth to use connection string

To use connection string, please confirm `disable local auth` related policy won't take effect in your resource. 
You can search `local auth` in 
[Azure Portal -> Policy -> Compliance](https://ms.portal.azure.com/#view/Microsoft_Azure_Policy/PolicyMenuBlade/~/Compliance) 
page to see whether there is `disable local auth` related policy take effect in your resource. Here is a screenshot:

> ![check-policy-about-local-auth](./pictures/check-policy-about-local-auth.png)

1. If you can't find policy about `local auth`, then local auth is enabled.
2. If you find policy about `local auth`, make sure it won't take effect in your resource. You can change scope or add 
exclusion to make it won't take effect in your resource. Here is the screenshot about policy configuring page:

> ![policy-configuration-page](./pictures/policy-configuration-page.png)

## 1.2. What will happen if local auth disabled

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

## 1.3. Solve the problem caused by local auth disabled

1. Update Azure policy as previous section said.
2. Enable local for your created resource. Refs: 
[Disable local or shared access key authentication with Azure Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/disable-local-authentication#use-portal-to-disable-local-auth)

# 2. Policy about network

Similar to `local auth`, `restrict network access` related policy can cause resource can not be accessed.

## 2.1. Network policy related screenshot

> ![policy-about-network](./pictures/policy-about-network.png)

## 2.1. Example error log cause by network related policy

```text
ERROR: error executing step command 'provision': deployment failed: 
error deploying infrastructure: deploying to subscription:

Deployment Error Details:
DeploymentScriptStorageAccountWithServiceEndpointEnabled: Storage account 'jgwpvtpzwuiyuazscripts' has firewall 
settings enabled which are not supported for deployment scripts. If providing subnets with managed identity, 
make sure the "Allow Azure services on the trusted services list to access this storage account" is enabled 
and proper RBAC is set on the given storage. 
Please refer to https://aka.ms/DeploymentScriptsTroubleshoot for more deployment script information.

TraceID: 7aaf3e1a5b548107e6dda52f6da4f842
```


