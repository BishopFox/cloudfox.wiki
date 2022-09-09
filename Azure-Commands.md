| Command Name | Description |
| - | - |
| [Instances Map](#instances-map) | Enumerates useful information for Compute instances in all available resource groups and subs |
| [RBAC Map](#rbac-map) | Enumerates Role Assignments for all available tenants |

Before you can use the Azure commands, you need to:
1. Install [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli)
2. Authenticate with the client:
```
# az login
To sign in, use a web browser to open the page https://microsoft.com/devicelogin and enter the code [REDACTED] to authenticate.
[
  {
    "cloudName": "AzureCloud",
    "homeTenantId": "[REDACTED]",
    "id": "[REDACTED]",
    "isDefault": true,
    "managedByTenants": [],
    "name": "[REDACTED]",
    "state": "Enabled",
    "tenantId": "[REDACTED]",
    "user": {
      "name": "[REDACTED]",
      "type": "user"
    }
  },
...omitted for brevity...
```

To list Azure commands:
```
# ./cloudfox azure -h
```
For help with each command:
```
./cloudfox azure [command_name] -h
```

## Instances Map
This command enumerates the Compute instances' userful information in all in all available resource groups and subscriptions.

**Example 1: enumerating general information about compute instances in all resource groups and subscriptions available to the client**  
```
# ./cloudfox azure instances-map --output table                                      
[*] Enumerating compute instances for all subscriptions...
[*] aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa... done!
[*] bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbbb... done!

[*] Preparing output...

 RESOURCE_GROUP   NAME      OS                              ADMIN_USERNAME   INTERNAL_IPS          EXTERNAL_IPS                    
---------------- --------- ------------------------------- ---------------- --------------------- ---------------------------------
 Test1            TestVM1   WindowsServer 2019-Datacenter   adminuser        [10.0.1.5 10.0.1.7]   [20.106.248.146 20.106.248.183] 
 Test1            TestVM2   WindowsServer 2019-Datacenter   adminuser        [10.0.1.4]            [20.106.248.25]                 
 Test2            TestVM3   WindowsServer 2019-Datacenter   adminuser        [10.0.1.6]            [13.64.170.251]   
```

**Example 2: enumerating general information about compute instances for a specific resource group available to the client**
```
# ./cloudfox azure instances-map --resource-group Test2 --output csv
[*] Enumerating compute instances for all subscriptions...
[*] aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa... done!
[*] bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbbb... done!

[*] Preparing output...

RESOURCE_GROUP, NAME, OS, ADMIN_USERNAME, INTERNAL_IPS, EXTERNAL_IPS
Test2, TestVM3, WindowsServer 2019-Datacenter, adminuser, [10.0.1.6], [13.64.170.251]
```

## RBAC Map
This command maps the role assignments to all principals.

**Example 1: enumerating all role assignments for all principals in all available tenants, subs and resource groups**  
```
# ./cloudfox azure rbac-map
[*] Entering tenant: 1111111111-1111-1111-1111-111111111111
[*] Enumerating 2 users...
[*] Done!
[*] Enumerating 322 roles in subscription aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa...
[*] Enumerating 322 roles in subscription bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbbb...
[*] Done!
[*] Enumerating 3 role assignments in subscription aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa...
[*] Enumerating 1 role assignments in subscription bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbbb...
[*] Done!

 PRINCIPAL_NAME      PRINCIPAL_ID                           PRINCIPAL_TYPE   ROLE_NAME     SCOPE_LEVEL      SCOPE_NAME                           
------------------- -------------------------------------- ---------------- ------------- ---------------- --------------------------------------
 Carlos Vendramini   73d5b926-b258-47a2-891c-b14bf9da5dde   User             Owner         subscriptions    aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa 
 None                00472a46-e07f-43af-a9a0-c1576171e83d   Other            Contributor   subscriptions    aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa 
 Example User        6d1df2ce-44e2-4a84-b22a-4755d1fcbd65   User             Reader        resourceGroups   NetworkWatcherRG                     
 Carlos Vendramini   73d5b926-b258-47a2-891c-b14bf9da5dde   User             Owner         subscriptions    bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbbb
```
**Example 2: enumerating all role assignments for a specific user**  
```
# ./cloudfox azure rbac-map --user "Example User" --output csv
[*] Entering tenant: 1111111111-1111-1111-1111-111111111111
[*] Enumerating 2 users...
[*] Done!
[*] Enumerating 322 roles in subscription aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa...
[*] Enumerating 322 roles in subscription bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbbb...
[*] Done!
[*] Enumerating 3 role assignments in subscription aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa...
[*] Enumerating 1 role assignments in subscription bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbbb...
[*] Done!

PRINCIPAL_NAME, PRINCIPAL_ID, PRINCIPAL_TYPE, ROLE_NAME, SCOPE_LEVEL, SCOPE_NAME
Example User, 6d1df2ce-44e2-4a84-b22a-4755d1fcbd65, User, Reader, resourceGroups, NetworkWatcherRG
```
