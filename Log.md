# Azure Monitor

## [Data Collection Endpoint](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-collection-endpoint-overview)
Data Collection Endpoints (DCEs) allow you to uniquely configure ingestion settings for Azure Monitor


## Data Collection Rule
Data collection rules (DCRs) define data collected by Azure Monitor and specify how and where that data should be sent or stored. 
> The REST API call must specify a DCR to use. 

## Log Analytics workspace tables
Custom logs can send data to **Log Analytics workspace tables**.
> The target table must exist before you can send data to it.

built-in tables

- [CommonSecurityLog](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/commonsecuritylog)
- [SecurityEvents](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityevent)
- [Syslog](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/syslog)
- [WindowsEvents](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/windowsevent)