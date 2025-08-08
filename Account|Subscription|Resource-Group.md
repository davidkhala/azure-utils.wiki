


# Azure subscription
There are two types of subscription boundaries that you can use:
- Billing boundary: This subscription type determines how an Azure account is billed for using Azure.
  - Azure generates separate billing reports and invoices for each subscription so that you can organize and manage costs.
- Access control boundary: Azure applies access-management policies at the subscription level, and you can create separate subscriptions to reflect different organizational structures. 
<img width="654" height="269" alt="image" src="https://github.com/user-attachments/assets/6a94a05c-5885-4f44-a231-7b436ce3dc0a" />

# Azure management groups
logical container of subscriptions
- dealing with complexity: multiple applications, multiple development teams, in multiple geographies.
- up to 10000 management groups in a single directory
- A management group tree can support up to six levels of depth (excluding root level and subscription level.)
- **No forest**: Each management group and subscription can support only one parent.

# Azure Resource Group
<img width="604" height="479" src="https://github.com/user-attachments/assets/2b4f84b6-365d-49cd-8a00-1d361e66a227" />


- Region of Resource Group is used for Data residency of metadata within Resource Group
- You can't rename Resource Group.
- Resource groups can't be nested
  - You can’t put resource group B inside of resource group A.



