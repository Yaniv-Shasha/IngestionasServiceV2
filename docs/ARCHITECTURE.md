# Architecture Deep-Dive

## Data Flow

```
User (Workbook)
    │
    ▼
[1] Select: file path, format, table, replacements, schedule
    │
    ▼
[2] Azure Workbook button click
    │  → ARM action → triggers Automation Account job
    │
    ▼
[3] CommonLogIngest.ps1 (Automation Runbook)
    │  a) Download sample file (GitHub raw / Blob SAS)
    │  b) Parse JSON or CSV
    │  c) Normalize TimeGenerated timestamps → shifted to "now"
    │  d) Apply field-value replacements
    │  e) Strip internal fields (_ResourceId, TenantId, MG)
    │
    ▼
[4] Lookup DCR Immutable ID
    │  • Built-in table  → Get-AutomationVariable "{TableName}DCRId"
    │  • Custom table    → Create/find DCR dynamically, store immutable ID
    │
    ▼
[5] POST to DCE Logs Ingestion API
    │  POST {DCEUrl}/dataCollectionRules/{DCRId}/streams/Custom-MyTableRawData
    │      ?api-version=2021-11-01-preview
    │  Body: JSON array of log rows (chunked at 500 KB)
    │
    ▼
[6] DCR applies KQL transformation and routes to destination table
    │  transformKql: "source"  (pass-through for most tables)
    │
    ▼
[7] Log Analytics Workspace / Microsoft Sentinel
```

---

## Component Details

### Azure Workbook (UI)

The workbook is a multi-step form embedded in the Azure portal:

| Section | Parameters |
|---|---|
| **Input** | `filePath`, `fileFormat` (json/csv), `targetTable` |
| **Custom table** (conditional) | `customTableName` (must end in `_CL`), `existedSchemaLink` |
| **Start Date** | `startdate` (ISO 8601) — optional timestamp anchor |
| **Column Replacement** | Uses Function App to enumerate columns; user sets value → replacement pairs |
| **Replacement Preview** | KQL-rendered table showing active replacement rules |
| **Actions** | `Test` button (runs TestLogIngest) / `Ingest` button / `Schedule` button |

**Table dropdown (v1):** `["Syslog", "CommonSecurityLog", "SecurityEvent", "WindowsEvent", "ASimDnsActivityLogs", "Custom"]`

**Table dropdown (v2 target):** add 10 more entries (see [TABLES_REFERENCE.md](./TABLES_REFERENCE.md))

---

### Automation Account Runbooks

#### `CommonLogIngest.ps1`
- **Parameters:** `SamplePath`, `Format`, `targetTableName`, `existedDCRLink`, `Replacements`, `startDate`, `Test`
- Uses system-assigned managed identity (`Connect-AzAccount -Identity`)
- For custom tables: creates Log Analytics table + DCR on first run; reuses on subsequent runs
- For built-in tables: reads `{TableName}DCRId` and `DCEUrl` from Automation Variables
- Chunks payload at 500 KB before POSTing

#### `CommonScheduler.ps1`
- **Parameters:** `SamplePath`, `Format`, `targetTableName`, `existedDCRLink`, `Replacements`, `Recurring`
- Creates an `AzAutomationSchedule` and links it to `CommonLogIngest`
- Schedule name: `{TableName}-{filename}` (prevents duplicates)
- Supports: `1 hour`, `4 hours`, `8 hours`, `12 hours`, `Daily`, `Weekly`

#### `TestLogIngest.ps1`
- Same processing pipeline as `CommonLogIngest` but outputs the transformed JSON to the Automation job stream instead of POSTing to DCE
- Used for previewing data and validating replacements before ingestion

---

### Azure Function App

- **Runtime:** PowerShell ~7 on consumption plan
- **Function:** `GetSampleFields` — accepts `{ "templatePath": "...", "format": "csv|json" }`, returns field/value pairs from the first row of the file
- Used by the workbook to populate the "Select fields to replace" grid
- System-assigned managed identity with **Reader** role on workspace resource group

---

### Data Collection Endpoint (DCE)

- Single DCE per deployment
- URL stored as Automation Variable: `DCEUrl`
- Enables the Logs Ingestion API HTTPS endpoint

---

### Data Collection Rules (DCRs)

One DCR per built-in table, deployed in `azuredeploy.json`.

**Standard DCR structure for built-in tables:**

```json
{
  "streamDeclarations": {
    "Custom-MyTableRawData": {
      "columns": [ /* table schema columns */ ]
    }
  },
  "destinations": {
    "logAnalytics": [
      { "workspaceResourceId": "...", "name": "clv2ws1" }
    ]
  },
  "dataFlows": [
    {
      "streams": ["Custom-MyTableRawData"],
      "destinations": ["clv2ws1"],
      "transformKql": "source",
      "outputStream": "Microsoft-{TableName}"
    }
  ]
}
```

**Key point:** The `streamDeclarations` columns must match the columns in the sample data file. The `outputStream` value `Microsoft-{TableName}` routes to the built-in Log Analytics / Sentinel table.

The DCR immutable ID is stored as an Automation Variable: `{TableName}DCRId`

---

## Automation Variables (Required per Deployment)

| Variable Name | Value |
|---|---|
| `DCEUrl` | DCE logs ingestion endpoint URL |
| `WorkspaceRG` | Resource group of the Log Analytics workspace |
| `WorkspaceName` | Log Analytics workspace name |
| `DCRE_RG` | Resource group where DCRs are deployed |
| `DCEName` | Name of the Data Collection Endpoint resource |
| `AAName` | Automation Account name |
| `AARG` | Automation Account resource group |
| `SecurityEventDCRId` | Immutable ID of SecurityEvent DCR |
| `SyslogDCRId` | Immutable ID of Syslog DCR |
| `WindowsEventDCRId` | Immutable ID of WindowsEvent DCR |
| `CommonSecurityLogDCRId` | Immutable ID of CommonSecurityLog DCR |
| `ASimDnsActivityLogsDCRId` | Immutable ID of ASimDnsActivityLogs DCR |

**For v2 additions**, one new variable per new table: `{TableName}DCRId`

---

## RBAC Requirements (Post-Deployment)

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

---

## Custom Table Flow (On-Demand DCR)

When `targetTableName` starts with `Custom-`:

1. Check if `{CustomTableName}` table exists in Log Analytics
2. If not: create table from file schema (all strings) or from `existedSchemaLink` schema file
3. Check if DCR named `{CustomTableNameWithout_CL}` exists
4. If not: generate and deploy a DCR ARM template on the fly
5. Use the resulting DCR immutable ID for ingestion
6. Note: custom DCRs are **not** deleted after ingestion (reused on next run)
