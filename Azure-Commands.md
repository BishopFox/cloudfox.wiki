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
For help with a specific subcommand:
```
./cloudfox azure [command_name] -h
```

## Instances Map
This command enumerates the Compute instances' userful information at subscription or tenant level

**Example 1: enumerating instances for a specific subscription**  
```
./cloudfox azure instances --subscription AAAAAAAA-AAAA-AAAA-AAAA-AAAAAAAA
[🦊 cloudfox DEV 🦊 ][instances] Enumerating VMs for subscription AAAAAAAA-AAAA-AAAA-AAAA-AAAAAAAA
╭─────────────────┬──────────┬─────────────┬─────────────┬─────────────┬────────────────┬─────────────────╮
│ Subscription ID │ VM Name  │ VM Location │ Private IPs │ Public IPs  │ Admin Username │ Resource Group  │
│                 │          │             │             │             │                │      Name       │
├─────────────────┼──────────┼─────────────┼─────────────┼─────────────┼────────────────┼─────────────────┤
│ AAAAAAAA-AAAA-- │ TestVM-1 │ us-east-1   │ 192.168.0.1 │ 72.88.100.1 │ admin          │ ResourceGroupA1 │
│ AAAA-AAAA-AAAA- │          │             │ 192.168.0.2 │ 72.88.100.2 │                │                 │
│ AAAA            │          │             │             │             │                │                 │
│ AAAAAAAA-AAAA-- │ TestVM-3 │ us-east-2   │ 192.168.0.5 │ 72.88.100.5 │ admin          │ ResourceGroupA1 │
│ AAAA-AAAA-AAAA- │          │             │             │             │                │                 │
│ AAAA            │          │             │             │             │                │                 │
│ AAAAAAAA-AAAA-- │ TestVM-2 │ us-west-2   │ 192.168.0.3 │ 72.88.100.3 │ admin          │ ResourceGroupA2 │
│ AAAA-AAAA-AAAA- │          │             │ 192.168.0.4 │ 72.88.100.4 │                │                 │
│ AAAA            │          │             │             │             │                │                 │
╰─────────────────┴──────────┴─────────────┴─────────────┴─────────────┴────────────────┴─────────────────╯
[instances] Output written to [cloudfox-output/azure/subscriptions/AAAAAAAA-AAAA-AAAA-AAAA-AAAAAAAA/table/instances.txt]  
```

**Example 2: enumerating instances for a specific tenant**
```
./cloudfox azure instances --tenant 11111111-1111-1111-1111-11111111
[🦊 cloudfox DEV 🦊 ][instances] Enumerating VMs for tenant 11111111-1111-1111-1111-11111111
╭─────────────────┬──────────┬─────────────┬─────────────┬─────────────┬────────────────┬─────────────────╮
│ Subscription ID │ VM Name  │ VM Location │ Private IPs │ Public IPs  │ Admin Username │ Resource Group  │
│                 │          │             │             │             │                │      Name       │
├─────────────────┼──────────┼─────────────┼─────────────┼─────────────┼────────────────┼─────────────────┤
│ AAAAAAAA-AAAA-- │ TestVM-1 │ us-east-1   │ 192.168.0.1 │ 72.88.100.1 │ admin          │ ResourceGroupA1 │
│ AAAA-AAAA-AAAA- │          │             │ 192.168.0.2 │ 72.88.100.2 │                │                 │
│ AAAA            │          │             │             │             │                │                 │
│ AAAAAAAA-AAAA-- │ TestVM-3 │ us-east-2   │ 192.168.0.5 │ 72.88.100.5 │ admin          │ ResourceGroupA1 │
│ AAAA-AAAA-AAAA- │          │             │             │             │                │                 │
│ AAAA            │          │             │             │             │                │                 │
│ AAAAAAAA-AAAA-- │ TestVM-2 │ us-west-2   │ 192.168.0.3 │ 72.88.100.3 │ admin          │ ResourceGroupA2 │
│ AAAA-AAAA-AAAA- │          │             │ 192.168.0.4 │ 72.88.100.4 │                │                 │
│ AAAA            │          │             │             │             │                │                 │
╰─────────────────┴──────────┴─────────────┴─────────────┴─────────────┴────────────────┴─────────────────╯
[instances] Output written to [cloudfox-output/azure/tenants/11111111-1111-1111-1111-11111111/table/instances.txt]
```

## RBAC Map
This command maps the Azure RBAC role assignments at subscription or tenant level

**Example 1: enumerating Azure RBAC role assignment at subscription level**  
```
./cloudfox azure rbac --subscription AAAAAAAA-AAAA-AAAA-AAAA-AAAAAAAA
[🦊 cloudfox DEV 🦊 ][rbac] Enumerating RBAC permissions for subscription AAAAAAAA-AAAA-AAAA-AAAA-AAAAAAAA
╭───────────┬─────────────┬─────────────────────────────────────────────────╮
│ User Name │  Role Name  │                   Role Scope                    │
├───────────┼─────────────┼─────────────────────────────────────────────────┤
│ User 1    │ Reader      │ /subscriptions/AAAAAAAA-AAAA-AAAA-AAAA-AAAAAAAA │
│ User 2    │ Contributor │ /subscriptions/AAAAAAAA-AAAA-AAAA-AAAA-AAAAAAAA │
╰───────────┴─────────────┴─────────────────────────────────────────────────╯
[rbac] Output written to [cloudfox-output/azure/subscriptions/AAAAAAAA-AAAA-AAAA-AAAA-AAAAAAAA/table/rbac.txt]
```
**Example 2: enumerating Azure RBAC role assignment at tenant level**  
```
./cloudfox azure rbac --tenant 11111111-1111-1111-1111-11111111
[🦊 cloudfox DEV 🦊 ][rbac] Enumerating RBAC permissions for tenant 11111111-1111-1111-1111-11111111
╭───────────┬─────────────────────────┬─────────────────────────────────────────────────╮
│ User Name │        Role Name        │                   Role Scope                    │
├───────────┼─────────────────────────┼─────────────────────────────────────────────────┤
│ User 1    │ Reader                  │ /subscriptions/AAAAAAAA-AAAA-AAAA-AAAA-AAAAAAAA │
│ User 2    │ Contributor             │ /subscriptions/AAAAAAAA-AAAA-AAAA-AAAA-AAAAAAAA │
│ User 1    │ Data Labeling - Labeler │ /subscriptions/BBBBBBBB-BBBB-BBBB-BBBB-BBBBBBBB │
│ User 3    │ Data Labeling - Labeler │ /subscriptions/BBBBBBBB-BBBB-BBBB-BBBB-BBBBBBBB │
│ User 1    │ Reader                  │ /subscriptions/AAAAAAAA-AAAA-AAAA-AAAA-AAAAAAAA │
│ User 2    │ Contributor             │ /subscriptions/AAAAAAAA-AAAA-AAAA-AAAA-AAAAAAAA │
│ User 1    │ Data Labeling - Labeler │ /subscriptions/BBBBBBBB-BBBB-BBBB-BBBB-BBBBBBBB │
│ User 3    │ Data Labeling - Labeler │ /subscriptions/BBBBBBBB-BBBB-BBBB-BBBB-BBBBBBBB │
╰───────────┴─────────────────────────┴─────────────────────────────────────────────────╯
[rbac] Output written to [cloudfox-output/azure/tenants/11111111-1111-1111-1111-11111111/table/rbac.txt]
```
