# Ingestion-as-a-Service v2 — Project Overview

## What Is This Project?

**Ingestion-as-a-Service** is a Microsoft Sentinel solution that lets security engineers, partners, and customers ingest sample/synthetic log data into Microsoft Sentinel on demand or on a recurring schedule — without needing live devices.

It uses the **Azure Monitor Logs Ingestion API** (DCR-based) to push raw events into both built-in Sentinel tables and custom tables, with optional field-level transformation.

> Original blog post: https://techcommunity.microsoft.com/blog/microsoftsentinelblog/new-ingestion-sampledata-as-a-service-solution-for-a-great-demos-and-simulation/3598500  
> Original GitHub repo: https://github.com/Contoso-Hotels-Security-old/LogIngestion

---

## Core Use Cases

| Use Case | Description |
|---|---|
| **Detection Simulation** | Ingest controlled events to test KQL-based analytic rules and validate alert firing |
| **Demo Lab** | Continuously populate a Sentinel workspace with realistic incidents and workbook data |
| **End-to-End Testing** | Verify ingestion latency, rule engine health, automation rules, and incident creation |
| **Training / Onboarding** | Provide SOC analysts a live environment with diverse, realistic log data |

---

## Key Capabilities

- **One-time or scheduled ingestion** (1h / 4h / 8h / 12h / Daily / Weekly)
- **JSON and CSV file formats** — source files hosted on GitHub or Azure Blob Storage (SAS)
- **Field-level value replacement** — overwrite specific column values before ingestion (e.g., substitute IP addresses, usernames)
- **Automatic timestamp management** — shifts log timestamps to "now" while preserving relative time gaps
- **Custom table support** — auto-creates Log Analytics table + DCR from file schema or existing schema link
- **Built-in table support** — pre-deployed DCRs map sample data to standard Sentinel tables

---

## Tables Supported — v1 (Original)

| Table | Type | Notes |
|---|---|---|
| `SecurityEvent` | Built-in | Windows Security Event Log (4xxx events) |
| `Syslog` | Built-in | Linux syslog |
| `WindowsEvent` | Built-in | Raw Windows Event Log (XML) |
| `CommonSecurityLog` | Built-in | CEF-formatted logs from network devices |
| `ASimDnsActivityLogs` | Built-in | ASIM DNS normalized schema |
| `Custom-*_CL` | Custom | Any user-defined table |

---

## Tables Supported — v2 Target (10 New Tables)

See [TABLES_REFERENCE.md](./TABLES_REFERENCE.md) for full schema details.

| Table | Category | Why It Matters |
|---|---|---|
| `SigninLogs` | Identity | AAD interactive sign-ins — core for identity attack scenarios |
| `AuditLogs` | Identity | AAD directory / admin change events |
| `AzureActivity` | Cloud Audit | Azure resource management audit trail |
| `OfficeActivity` | Cloud Audit | Microsoft 365 workload operations |
| `SecurityAlert` | Detections | Unified alert table across all Sentinel data connectors |
| `ASimNetworkSessionLogs` | ASIM Network | Normalized network sessions (firewall, NDR) |
| `ASimAuthenticationEventLogs` | ASIM Identity | Normalized authentication events |
| `ASimProcessEventLogs` | ASIM Endpoint | Process creation / EDR telemetry |
| `ASimFileEventLogs` | ASIM Endpoint | File operations (DLP / exfiltration scenarios) |
| `ThreatIntelligenceIndicator` | Threat Intel | IOC ingestion for TI-match analytics |

---

## Technology Stack

| Component | Azure Service | Purpose |
|---|---|---|
| UI Layer | **Azure Workbook** | User-facing form — input, column replacement, trigger |
| Ingestion Engine | **Azure Automation Account** | Runbooks that process and POST log data |
| Schema Helper | **Azure Function App** | Returns list of columns from a sample file |
| Transport | **Data Collection Endpoint (DCE)** | HTTPS endpoint for the Logs Ingestion API |
| Routing | **Data Collection Rules (DCRs)** | One per table — schema mapping + stream routing |
| Storage | **Log Analytics Workspace** | Final destination (Microsoft Sentinel) |

---

## Deployment Model

The entire solution deploys from a single ARM template (`azuredeploy.json`), which creates:

1. Azure Automation Account + 3 Runbooks
2. Azure Function App (schema helper)
3. Log Analytics Workspace (new or existing)
4. Data Collection Endpoint
5. Data Collection Rules (one per built-in table)
6. Azure Workbook

Post-deployment RBAC assignments are required on both managed identities (Automation Account + Function App).

---

## Source Files

```
LogIngestion/
├── LogIngestion/
│   └── azuredeploy.json          # Main ARM template (all resources)
├── scripts/
│   ├── CommonLogIngest.ps1       # Main ingestion runbook
│   ├── CommonScheduler.ps1       # Schedule creation runbook
│   ├── TestLogIngest.ps1         # Test/preview runbook
│   └── func01.zip                # Azure Function code (PowerShell)
├── images/
│   └── RBAC-LogIngestion.png
└── README.md
```
