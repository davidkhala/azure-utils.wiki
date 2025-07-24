# Azure Resource Manager (ARM)
base class of Azure resource
## Azure Resource Locking
prevent accidental deletion or modification of critical resources in Azure.
- Overrides permissions: Even if a user has delete or write access via RBAC, a resource lock can block those actions.
- Applies at multiple levels: You can lock a subscription, resource group, or individual resource.
- only affect control plane operations (like configuration changes), not data plane operations (like reading/writing data).
- User Access Administrator can create or remove locks.


types of resource locks:
- **ReadOnly**: Prevents any changes or deletions. Users can only view the resource.
- **CanNotDelete**: Allows modifications but blocks deletion.
