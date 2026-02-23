# Ingestion-as-a-Service V2

An extension of the original [Ingestion-as-a-Service](https://techcommunity.microsoft.com/blog/microsoftsentinelblog/new-ingestion-sampledata-as-a-service-solution-for-a-great-demos-and-simulation/3598500) solution for Microsoft Sentinel, adding support for **DatabricksNotebook** logs and structured for easy expansion to additional tables.

## Deploy

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FYaniv-Shasha%2FIngestionasServiceV2%2Fmain%2FLogIngestion%2Fazuredeploy.json)

## What's New in V2

| Addition | Details |
|---|---|
| **DatabricksNotebook DCR** | New Data Collection Rule targeting `Microsoft-DatabricksNotebook` |
| **Workbook dropdown** | DatabricksNotebook added to the table selector |
| **Sample data** | 10-row realistic scenario file with notebook operations |
| **Self-hosted scripts** | Runbooks and function zip now served from this repo |

## Supported Tables

| Table | DCR Name |
|---|---|
| SecurityEvent | SecurityEvent |
| Syslog | Syslog |
| WindowsEvent | WindowsEvent |
| CommonSecurityLog | CommonSecurityLog |
| ASimDnsActivityLogs | ASimDnsActivityLogs |
| **DatabricksNotebook** *(new)* | **DatabricksNotebook** |
| Custom (`*_CL`) | Created on-demand |

## Deployment Parameters

| Parameter | Description |
|---|---|
| `automationAccountName` | Name for the Azure Automation Account |
| `workspaceName` | Log Analytics workspace name (new or existing) |
| `newOrExistingLA` | `new` or `existing` |
| `ExistingLAWResourceGroup` | RG of existing workspace (if `existing`) |
| `functionAppName` | Name for the Azure Function App (18 chars max) |
| `workbookName` | Display name for the Azure Workbook |
| `dataCollectionEndpointName` | Name for the Data Collection Endpoint |

## Post-Deployment RBAC

After deployment, assign these roles manually:

### Automation Account Managed Identity
| Role | Scope |
|---|---|
| Automation Contributor | Workspace resource group |
| Log Analytics Contributor | Workspace resource group |
| Monitoring Contributor | Workspace resource group |
| Monitoring Metrics Publisher | Solution resource group |

### Function App Managed Identity
| Role | Scope |
|---|---|
| Reader | Workspace resource group |

## Testing DatabricksNotebook Ingestion

1. Open the deployed **Azure Workbook** in your workspace
2. Set **File Path** to:
   ```
   https://raw.githubusercontent.com/Yaniv-Shasha/IngestionasServiceV2/main/Sample_Data/DatabricksNotebook/DatabricksNotebook_sample.json
   ```
3. Set **File Format** to `json`
4. Set **Target Table** to `DatabricksNotebook`
5. Click **Test** to preview the data
6. Click **Ingest** to push to Sentinel
7. Verify with KQL:
   ```kql
   DatabricksNotebook
   | where TimeGenerated > ago(1h)
   | project TimeGenerated, ActionName, Identity, SourceIPAddress, Response
   | limit 50
   ```

## Adding More Tables

See [`docs/EXTENDING_GUIDE.md`](docs/EXTENDING_GUIDE.md) for a step-by-step guide to add any new table.

## Architecture

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for full data flow and component details.
