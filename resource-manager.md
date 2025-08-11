# bicep
Bicep is a domain-specific language(DSL) that uses declarative syntax to deploy Azure resources. 
- Alternative to terraform: In a Bicep file, you define the infrastructure you want to deploy to Azure and then use that file throughout the development lifecycle to repeatedly deploy that infrastructure. 


Bicep provides concise syntax, reliable type safety, and support for reusing code. Bicep offers an optimal authoring experience for your [infrastructure-as-code](https://learn.microsoft.com/en-us/devops/deliver/what-is-infrastructure-as-code) solutions in Azure.

# Azure Resource Manager (ARM)

- As orchestrator of any resource, run standard workflows
  - provision
    1. Principal send a request (e.g., deploy a VM).
    2. ARM authenticates and authorizes it.
    3. It routes the request to the correct resource provider (e.g. Microsoft.Compute).
    4. The provider creates or modifies the resource.
    5. ARM returns the result to you.
- As base class of Azure resource, it provides
  - Role-Based Access Control (RBAC)
  - Tagging
  - Resource Locking
- As IaC
  - Use ARM templates or Bicep files to define and automate deployments.


## Resource Locking
prevent accidental deletion or modification of critical resources in Azure.
- Overrides permissions: Even if a user has delete or write access via RBAC, a resource lock can block those actions.
- Applies at multiple levels: You can lock a subscription, resource group, or individual resource.
- only affect control plane operations (like configuration changes), not data plane operations (like reading/writing data).
- User Access Administrator can create or remove locks.


types of resource locks:
- **ReadOnly**: Prevents any changes or deletions. Users can only view the resource.
- **CanNotDelete**: Allows modifications but blocks deletion.
