[ingestion api](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/logs-ingestion-api-overview)
# Log Analytics workspaces
[portal](https://portal.azure.com/#browse/Microsoft.OperationalInsights%2Fworkspaces)
# Azure Monitor

## [Data Collection Endpoint](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-collection-endpoint-overview)
Data Collection Endpoints (DCEs) allow you to uniquely configure ingestion settings for Azure Monitor


## Data Collection Rule
Data collection rules (DCRs) define data collected by Azure Monitor and specify how and where that data should be sent or stored. 
> The REST API call must specify a DCR to use. 

> When you [create a custom table](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/create-custom-table#create-a-custom-table) in a Log Analytics workspace using the Azure portal, a DCR that can be used with the Logs ingestion API is created for you.



## Log Analytics workspace tables
Custom logs can send data to **Log Analytics workspace tables**.
> The target table must exist before you can send data to it.

built-in tables
- [CommonSecurityLog](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/commonsecuritylog)
- [SecurityEvents](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityevent)
- [Syslog](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/syslog)
- [WindowsEvents](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/windowsevent)

Provision
- Ensure **Data Collection Endpoint** in the region
  -  Monitor -> **Settings/Data Collection Endpoints** ->
- From the Log Analytics workspaces menu, select **Settings/Tables**.