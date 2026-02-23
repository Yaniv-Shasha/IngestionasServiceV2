# How to Add a New Table — Step-by-Step Guide

This guide is the authoritative reference for extending Ingestion-as-a-Service with a new built-in Sentinel/Log Analytics table.

Follow these steps **in order**. Each step references which file(s) to modify.

---

## Prerequisites

Before adding a table, verify:

1. The table appears on the [Tables with ingestion-time transformation support](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/tables-feature-support) page  
2. The table has a schema reference at https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/{tablename}  
3. You have a sample data file (JSON or CSV) whose columns match a subset of the table schema  
4. The sample data file is accessible from a public GitHub raw URL or a SAS-protected Blob URL

---

## Step 1 — Define the DCR Column Schema

From the table's schema reference page, identify the columns you want to support.

**Rules:**
- Every DCR must include `TimeGenerated` as type `datetime`
- Column names must exactly match the table schema (case-sensitive)
- Column types map as follows:

| Log Analytics Type | DCR Type |
|---|---|
| `string` | `string` |
| `datetime` | `datetime` |
| `int` / `long` | `int` |
| `real` / `double` | `real` |
| `bool` | `boolean` |
| `dynamic` (JSON object/array) | `dynamic` |
| `guid` | `string` (use `string` in DCR) |

- `dynamic` columns (like `Entities`, `Properties`, `ExtendedProperties`) should be included as `dynamic` type — they allow nested JSON objects  
- Omit columns that will always be empty in your sample data (keeps DCR small)  
- Do NOT include system-generated columns: `_ResourceId`, `_SubscriptionId`, `TenantId`, `Type`

---

## Step 2 — Create the DCR in `azuredeploy.json`

In `LogIngestion/azuredeploy.json`, add a new `Microsoft.Resources/deployments` resource for your table's DCR.

Use an existing DCR deployment block as a template (e.g., `DeployDCRsef` for CommonSecurityLog).

**Required changes:**

```jsonc
{
  "type": "Microsoft.Resources/deployments",
  "apiVersion": "2020-10-01",
  "name": "DeployDCR{TableName}",        // e.g. "DeployDCRSigninLogs"
  "properties": {
    "mode": "Incremental",
    "parameters": {
      "dataCollectionRuleName": { "value": "{TableName}" },  // e.g. "SigninLogs"
      "outTable": { "value": "Microsoft-{TableName}" },       // e.g. "Microsoft-SigninLogs"
      // ...
    },
    "template": {
      // same inner template as existing DCRs
      "resources": [{
        "type": "Microsoft.Insights/dataCollectionRules",
        "properties": {
          "streamDeclarations": {
            "Custom-MyTableRawData": {
              "columns": [
                // ← Your column definitions from Step 1
              ]
            }
          },
          "destinations": { /* same as existing */ },
          "dataFlows": [{
            "streams": ["Custom-MyTableRawData"],
            "destinations": ["clv2ws1"],
            "transformKql": "source",
            "outputStream": "Microsoft-{TableName}"   // ← set this
          }]
        }
      }]
    }
  }
}
```

**Add to `dependsOn`** of the DCR deployment:
- `deployDCE`
- `deployLAW` or `lawexist`

---

## Step 3 — Store the DCR Immutable ID as an Automation Variable

In `azuredeploy.json`, in the Automation Account variables section, add:

```json
{
  "type": "Microsoft.Automation/automationAccounts/variables",
  "name": "[concat(parameters('automationAccountName'), '/{TableName}DCRId')]",
  "properties": {
    "value": "[concat('\"', reference('DeployDCR{TableName}').outputs.DCRImmutableId.value, '\"')]",
    "isEncrypted": false
  }
}
```

Or, if the DCR output provides the immutable ID:

```json
// In the DCR inner template outputs:
"outputs": {
  "DCRImmutableId": {
    "type": "string",
    "value": "[reference(resourceId('Microsoft.Insights/dataCollectionRules', parameters('dataCollectionRuleName'))).immutableId]"
  }
}
```

> **Note:** Check whether your inner template already exposes `outputs.dataCollectionRuleId.value`. The immutable ID comes from `.properties.immutableId`, not `.id`.

---

## Step 4 — Add the Table to the Workbook Dropdown

In `azuredeploy.json`, inside the `Deployworkbook` resource, find the `jsonData` property of the `targetTable` parameter:

**Before (v1):**
```json
"jsonData": "[\"Syslog\", \"CommonSecurityLog\", \"SecurityEvent\", \"WindowsEvent\", \"ASimDnsActivityLogs\", \"Custom\"]"
```

**After (example — adding SigninLogs):**
```json
"jsonData": "[\"Syslog\", \"CommonSecurityLog\", \"SecurityEvent\", \"WindowsEvent\", \"ASimDnsActivityLogs\", \"SigninLogs\", \"Custom\"]"
```

> **Important:** `"Custom"` must always be the **last** entry because the workbook has a conditional visibility block tied to `targetTable == 'Custom'`.

---

## Step 5 — Update `CommonLogIngest.ps1`

The runbook reads the DCR ID via `Get-AutomationVariable -Name "$($targetTableName)DCRId"`.

Since you added the Automation Variable in Step 3, **no code change is needed** — the lookup is already dynamic.

However, verify that the `targetTableName` passed from the workbook body matches the Automation Variable name exactly.

**Workbook body template:**
```json
"targetTableName": "''{targetTable}-{customTableName}''"
```

For built-in tables, `customTableName` is irrelevant and the `-` split in the script handles this:
```powershell
$targetTableName = $targetTableName.Split('-')[0]   # strips any "-Custom" suffix
$DCRId = Get-AutomationVariable -Name "$($targetTableName)DCRId"
```

✅ No changes needed to `CommonLogIngest.ps1` for a new built-in table.

---

## Step 6 — Create Sample Data File

Create a sample data file that matches the table's schema.

**Requirements:**
- JSON array of objects, or CSV with header row
- Include `TimeGenerated` field (or any field that looks like a timestamp — the script will auto-detect)
- Include only columns present in your DCR schema
- At minimum 5–20 rows for meaningful demo data
- Do NOT include `_ResourceId`, `TenantId`, `Type`, `MG` columns

**Naming convention:**  
`Sample_Data/{TableName}/{ScenarioName}.json`  
e.g., `Sample_Data/SigninLogs/ImpossibleTravel.json`

**Hosting:** Push to the public GitHub repo so the raw URL works:  
`https://raw.githubusercontent.com/{org}/{repo}/main/Sample_Data/{TableName}/{ScenarioName}.json`

---

## Step 7 — Create an Automation Rule (Optional but Recommended)

For tables that produce security alerts (e.g., `SecurityAlert`), create an Automation Rule in ARM to:
- Auto-assign incidents to a triage owner
- Auto-add tags to incidents for easier demo filtering
- Trigger a Playbook (Logic App) for automated response demo

Add to `azuredeploy.json`:

```json
{
  "type": "Microsoft.SecurityInsights/automationRules",
  "apiVersion": "2022-12-01-preview",
  "name": "[guid('IngestionAutomationRule-{TableName}')]",
  "properties": {
    "displayName": "Ingestion-as-a-Service: {TableName} triage",
    "order": 100,
    "triggeringLogic": {
      "isEnabled": true,
      "triggersOn": "Incidents",
      "triggersWhen": "Created"
    },
    "actions": [
      {
        "order": 1,
        "actionType": "ModifyProperties",
        "actionConfiguration": {
          "severity": "Medium",
          "status": "Active",
          "label": { "labelName": "IngestionDemoData" }
        }
      }
    ]
  }
}
```

---

## Step 8 — Update `TABLES_REFERENCE.md`

Add an entry for the new table in [TABLES_REFERENCE.md](./TABLES_REFERENCE.md) following the existing format.

---

## Step 9 — Test the New Table

1. Deploy the updated `azuredeploy.json` (incremental deployment — safe to re-run)  
2. Verify the new DCR appears in the Azure portal (Monitor → Data Collection Rules)  
3. Open the Workbook and confirm the new table appears in the dropdown  
4. Select your sample data file, choose your new table, click **Test** — verify the JSON output  
5. Click **Ingest** — verify logs appear in Log Analytics within 5 minutes:

```kql
{TableName}
| where TimeGenerated > ago(1h)
| limit 50
```

---

## Checklist Summary

```
[ ] Step 1: Column schema documented in TABLES_REFERENCE.md
[ ] Step 2: DCR deployment block added to azuredeploy.json
[ ] Step 3: Automation Variable for DCR immutable ID added to azuredeploy.json
[ ] Step 4: Table name added to Workbook dropdown jsonData
[ ] Step 5: Verify CommonLogIngest.ps1 lookup works (usually no change needed)
[ ] Step 6: Sample data file created and hosted
[ ] Step 7: Automation Rule defined (if applicable)
[ ] Step 8: TABLES_REFERENCE.md updated
[ ] Step 9: End-to-end test passed
```
