


# Azure subscription
There are two types of subscription boundaries that you can use:
- Billing boundary: This subscription type determines how an Azure account is billed for using Azure.
  - Azure generates separate billing reports and invoices for each subscription so that you can organize and manage costs.
- Access control boundary: Azure applies access-management policies at the subscription level, and you can create separate subscriptions to reflect different organizational structures. 
<img width="654" height="269" alt="image" src="https://github.com/user-attachments/assets/6a94a05c-5885-4f44-a231-7b436ce3dc0a" />

## Azure management groups
dealing with complexity: multiple applications, multiple development teams, in multiple geographies.

# Azure Resource Group
<img width="604" height="479" src="https://github.com/user-attachments/assets/2b4f84b6-365d-49cd-8a00-1d361e66a227" />


- Region of Resource Group is used for Data residency of metadata within Resource Group
- You can't rename Resource Group.
- Resource groups can't be nested
  - You can’t put resource group B inside of resource group A.

# Azure Resource Locking
prevent accidental deletion or modification of critical resources in Azure.
- Overrides permissions: Even if a user has delete or write access via RBAC, a resource lock can block those actions.
- Applies at multiple levels: You can lock a subscription, resource group, or individual resource.
- only affect control plane operations (like configuration changes), not data plane operations (like reading/writing data).
- User Access Administrator can create or remove locks.


types of resource locks:
- **ReadOnly**: Prevents any changes or deletions. Users can only view the resource.
- **CanNotDelete**: Allows modifications but blocks deletion.


