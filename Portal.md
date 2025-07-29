
# Azure Portal
Best use cases
- interface for carrying out single tasks
- when you want to look at configuration options in detail.

[Azure Portal settings](https://portal.azure.com/#settings)
- Configure *Language and regional format*

## Dashboards
Dashboard is a customizable collection of UI tiles displayed in the Azure portal.
- You can add, remove, and position tiles to create the exact view you want, then save that view as a dashboard.
- You can share your dashboards with other team members.
  - AuthR: use role-based access control (RBAC) to control who can access each dashboard.
  - Dashboards are initially private
- Dashboard is stored as JSON file
  - You can download a dashboard and edit the file directly, then upload it again to Azure.
  - Azure stores dashboards within resource groups (like any other resource)
- if a tile has a gray bottom right-hand corner indicator, you can resize it by dragging it.
  - However, some tiles have a set size, and you can only edit their size programmatically. 


## Azure Cloud Shell
- entrance [1](https://shell.azure.com/), [2](https://portal.azure.com/#cloudshell/)
- A regular Cloud Shell session runs in a container in a Microsoft network separate from your resources.
- Ping is not supported. TCP is supported

forbidden usecase
- long running scripts > 20 minutes
  - your session is disconnected without warning, and the current state is lost.
- You need admin permissions, e.g. sudo access
- You need storage from different regions. 
- You need to open multiple sessions concurrently.
  - Azure Cloud Shell allows only one instance at time and isn't suitable for concurrent work across multiple subscriptions or tenants.
### Modes
- switch to PowerShell mode by `pwsh`
- switch to bash mode by `bash`

bash mode
- based on Debian

PowerShell mode
- exclusive built-in: `sqlcmd`, `Invoke-Sqlcmd`


