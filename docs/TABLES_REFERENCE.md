# Tables Reference — Current + v2 Additions

This document is the canonical reference for every table supported by Ingestion-as-a-Service.  
For each table it records: DCR stream column schema, ARM template `outputStream` value, sample data file location, and any special notes.

---

## How to Read This File

Each table entry has:
- **`outputStream`** — the value for `dataFlows[].outputStream` in the DCR
- **`streamName`** — always `Custom-MyTableRawData` (shared across all DCRs)
- **DCR Schema** — the columns declared in `streamDeclarations["Custom-MyTableRawData"].columns`
- **AutomationVariable** — the Automation Account variable that holds the DCR immutable ID
- **Sample Data** — a known-good sample data file path

---

## ✅ Currently Supported Tables (v1)

### 1. SecurityEvent

| Property | Value |
|---|---|
| `outputStream` | `Microsoft-SecurityEvent` |
| `AutomationVariable` | `SecurityEventDCRId` |
| Schema Ref | https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityevent |
| Sample Data | `https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Sample%20Data/Custom/SecurityEvents.json` |

**Key DCR columns:** `TimeGenerated`, `EventID`, `Account`, `AccountType`, `Computer`, `SubjectUserSid`, `SubjectUserName`, `SubjectDomainName`, `SubjectLogonId`, `TargetUserSid`, `TargetUserName`, `TargetDomainName`, `TargetLogonId`, `LogonType`, `LogonProcessName`, `AuthenticationPackageName`, `WorkstationName`, `LogonGuid`, `TransmittedServices`, `LmPackageName`, `KeyLength`, `ProcessId`, `ProcessName`, `IpAddress`, `IpPort`, `ImpersonationLevel`, `RestrictedAdminMode`, `RemoteInteractiveLogonSD`, `ElevatedToken`, `TargetOutboundUserName`, `TargetOutboundDomainName`, `VirtualAccount`, `TargetLinkedLogonId`, `ElevatedToken`, `Activity`, `Channel`, `Task`, `Level`, `Keywords`, `EventData`

---

### 2. Syslog

| Property | Value |
|---|---|
| `outputStream` | `Microsoft-Syslog` |
| `AutomationVariable` | `SyslogDCRId` |
| Schema Ref | https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/syslog |
| Sample Data | `https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Sample%20Data/Syslog/LinuxSyslog.json` |

**Key DCR columns:** `TimeGenerated`, `Computer`, `HostIP`, `HostName`, `SeverityLevel`, `Facility`, `ProcessName`, `ProcessID`, `SyslogMessage`

---

### 3. WindowsEvent

| Property | Value |
|---|---|
| `outputStream` | `Microsoft-WindowsEvent` |
| `AutomationVariable` | `WindowsEventDCRId` |
| Schema Ref | https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/windowsevent |
| Sample Data | `https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Sample%20Data/Custom/WindowsEvent.json` |

**Key DCR columns:** `TimeGenerated`, `Computer`, `Channel`, `Provider`, `EventID`, `Version`, `Level`, `Task`, `Opcode`, `Keywords`, `SystemActivityId`, `RelatedActivityId`, `ProcessId`, `ThreadId`, `SystemUserId`, `TimeCreated`, `EventRecordId`, `Correlation`, `EventOriginId`, `EventData`, `UserData`

---

### 4. CommonSecurityLog (CEF)

| Property | Value |
|---|---|
| `outputStream` | `Microsoft-CommonSecurityLog` |
| `AutomationVariable` | `CommonSecurityLogDCRId` |
| Schema Ref | https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/commonsecuritylog |
| Sample Data | `https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Sample%20Data/CEF/AkamaiSIEM.csv` |

**Key DCR columns:** `TimeGenerated`, `DeviceVendor`, `DeviceProduct`, `DeviceVersion`, `DeviceEventClassID`, `Activity`, `LogSeverity`, `SourceIP`, `DestinationIP`, `SourcePort`, `DestinationPort`, `SourceUserName`, `DestinationUserName`, `Protocol`, `RequestURL`, `RequestMethod`, `FileName`, `FileHash`, `Message`, `AdditionalExtensions` (+ ~60 more CEF extension fields)

---

### 5. ASimDnsActivityLogs

| Property | Value |
|---|---|
| `outputStream` | `Microsoft-ASimDnsActivityLogs` |
| `AutomationVariable` | `ASimDnsActivityLogsDCRId` |
| Schema Ref | https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/asimdnsactivitylogs |
| Sample Data | `https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Sample%20Data/ASIM/ASimDns.json` |

**Key DCR columns:** `TimeGenerated`, `EventType`, `EventSubType`, `EventResult`, `EventResultDetails`, `EventOriginalResultDetails`, `EventSeverity`, `EventCount`, `DvcIpAddr`, `DvcHostname`, `DvcOs`, `DvcOsVersion`, `DvcMacAddr`, `EventVendor`, `EventProduct`, `EventSchema`, `EventSchemaVersion`, `SrcIpAddr`, `SrcHostname`, `SrcDomain`, `DnsQuery`, `DnsQueryType`, `DnsQueryTypeName`, `DnsResponseCode`, `DnsResponseCodeName`, `DnsResponseName`, `DnsFlagsAuthenticated`, `DnsFlags`, `TransactionIdHex`, `NetworkProtocol`, `NetworkDuration`, `DstIpAddr`, `DstPortNumber`, `Domain`, `DomainCategory`, `ThreatCategory`, `ThreatName`, `ThreatRiskLevel`

---

## 🆕 Proposed New Tables (v2)

### 6. SigninLogs

| Property | Value |
|---|---|
| `outputStream` | `Microsoft-SigninLogs` |
| `AutomationVariable` | `SigninLogsDCRId` |
| Schema Ref | https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/signinlogs |
| Priority | ⭐⭐⭐ Critical — top table for identity attack simulations |

**Why add:** Azure AD interactive sign-in logs are the most widely used data source for identity-based attack scenarios: brute force, impossible travel, MFA bypass, Conditional Access testing.

**Key DCR columns:** `TimeGenerated`, `Identity`, `UserDisplayName`, `UserPrincipalName`, `UserId`, `AppDisplayName`, `AppId`, `IPAddress`, `IPAddressFromResourceProvider`, `ClientAppUsed`, `ConditionalAccessStatus`, `IsInteractive`, `OriginalTransferMethod`, `TokenIssuerType`, `TokenIssuerName`, `ResourceDisplayName`, `ResourceId`, `ResultType`, `ResultDescription`, `ResultSignature`, `RiskDetail`, `RiskLevelAggregated`, `RiskLevelDuringSignIn`, `RiskState`, `RiskEventTypes`, `Status`, `MfaDetail`, `DeviceDetail`, `NetworkLocationDetails`, `AuthenticationDetails`, `AuthenticationRequirement`, `AuthenticationMethodsUsed`, `Location`, `AutonomousSystemNumber`, `HometenantId`, `TenantId`, `CorrelationId`, `UniqueTokenIdentifier`, `SessionLifetimePolicies`, `AuthenticationContextClassReferences`, `IncomingTokenType`, `CrossTenantAccessType`, `ServicePrincipalId`, `ServicePrincipalName`, `FederatedCredentialId`, `UserType`, `OriginalRequestId`, `UserAgentDetail`, `AppliedConditionalAccessPolicies`

---

### 7. AuditLogs

| Property | Value |
|---|---|
| `outputStream` | `Microsoft-AuditLogs` |
| `AutomationVariable` | `AuditLogsDCRId` |
| Schema Ref | https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/auditlogs |
| Priority | ⭐⭐⭐ Critical — AAD admin changes, user provisioning, MFA changes |

**Why add:** Captures all Azure Active Directory (Entra ID) directory changes — user creation/deletion, group membership changes, MFA method updates, app consent grants. Essential for insider threat and admin compromise scenarios.

**Key DCR columns:** `TimeGenerated`, `OperationName`, `OperationVersion`, `Category`, `ResultType`, `ResultSignature`, `ResultDescription`, `DurationMs`, `CorrelationId`, `Resource`, `ResourceGroup`, `ResourceProvider`, `Identity`, `Level`, `Location`, `InitiatedBy`, `TargetResources`, `AdditionalDetails`, `Id`, `LoggedByService`, `Result`, `AADTenantId`, `AADOperationType`

---

### 8. AzureActivity

| Property | Value |
|---|---|
| `outputStream` | `Microsoft-AzureActivity` |
| `AutomationVariable` | `AzureActivityDCRId` |
| Schema Ref | https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/azureactivity |
| Priority | ⭐⭐⭐ Critical — Azure control plane audit log |

**Why add:** Records every Azure control-plane operation — resource creation, deletion, policy changes, role assignments. Used for cloud resource abuse, crypto-mining detection, and lateral movement in Azure.

**Key DCR columns:** `TimeGenerated`, `OperationName`, `OperationNameValue`, `Level`, `ActivityStatus`, `ActivityStatusValue`, `ActivitySubstatus`, `ActivitySubstatusValue`, `Caller`, `CallerIpAddress`, `CorrelationId`, `CategoryValue`, `Category`, `ResourceGroup`, `ResourceProviderValue`, `ResourceProvider`, `Resource`, `ResourceId`, `SubscriptionId`, `TenantId`, `HTTPRequest`, `Properties`, `Hierarchy`, `Authorization`, `Claims`, `EventSubmissionTimestamp`, `EventDataId`

---

### 9. OfficeActivity

| Property | Value |
|---|---|
| `outputStream` | `Microsoft-OfficeActivity` |
| `AutomationVariable` | `OfficeActivityDCRId` |
| Schema Ref | https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/officeactivity |
| Priority | ⭐⭐ High — M365 workload activity for data exfiltration / BEC |

**Why add:** Captures SharePoint, OneDrive, Exchange, Teams operations. Popular for BEC (Business Email Compromise), data exfiltration, and mass-download detection scenarios.

**Key DCR columns:** `TimeGenerated`, `OfficeWorkload`, `RecordType`, `Operation`, `ResultStatus`, `UserType`, `UserKey`, `UserId`, `ClientIP`, `OrganizationId`, `OrganizationName`, `ItemType`, `Site`, `SiteUrl`, `ListId`, `ListItemUniqueId`, `SourceFileExtension`, `SourceFileName`, `SourceRelativeUrl`, `ObjectId`, `TargetUserOrGroupName`, `TargetUserOrGroupType`, `EventDepth`, `ExchangeMetaData`

---

### 10. SecurityAlert

| Property | Value |
|---|---|
| `outputStream` | `Microsoft-SecurityAlert` |
| `AutomationVariable` | `SecurityAlertDCRId` |
| Schema Ref | https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityalert |
| Priority | ⭐⭐⭐ Critical — drives incident creation and automation rules |

**Why add:** Ingesting into SecurityAlert directly triggers the Sentinel incident creation engine. This is the key table for demonstrating automation rules, playbooks, and SOAR workflows.

**Key DCR columns:** `TimeGenerated`, `AlertName`, `AlertSeverity`, `AlertType`, `ProviderName`, `VendorName`, `VendorOriginalId`, `SystemAlertId`, `Description`, `Entities`, `ExtendedProperties`, `ExtendedLinks`, `Tactics`, `Techniques`, `CompromisedEntity`, `ProcessingEndTime`, `RemediationSteps`, `ConfidenceLevel`, `ConfidenceScore`, `ConfidenceReasons`, `IsIncident`, `StartTime`, `EndTime`, `ProductName`, `ProductComponentName`, `Status`, `WorkspaceSubscriptionId`, `WorkspaceResourceGroup`

---

### 11. ASimNetworkSessionLogs

| Property | Value |
|---|---|
| `outputStream` | `Microsoft-ASimNetworkSessionLogs` |
| `AutomationVariable` | `ASimNetworkSessionLogsDCRId` |
| Schema Ref | https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/asimnetworksessionlogs |
| Priority | ⭐⭐ High — normalized network activity for NDR/firewall scenarios |

**Why add:** ASIM-normalized network sessions let a single workbook and analytics rule work across Palo Alto, Cisco ASA, Fortinet, Azure Firewall, etc. Great for C2 beaconing and exfiltration demos.

**Key DCR columns:** `TimeGenerated`, `EventType`, `EventSubType`, `EventResult`, `EventSeverity`, `NetworkProtocol`, `NetworkDuration`, `NetworkBytes`, `NetworkPackets`, `SrcIpAddr`, `SrcPortNumber`, `SrcUsername`, `SrcHostname`, `DstIpAddr`, `DstPortNumber`, `DstUsername`, `DstHostname`, `ThreatName`, `ThreatCategory`, `ThreatRiskLevel`, `EventVendor`, `EventProduct`, `EventSchemaVersion`, `DvcIpAddr`, `DvcHostname`, `DvcOs`, `Url`, `HttpVersion`, `HttpContentType`, `HttpRequestMethod`, `HttpStatusCode`, `HttpContentFormat`, `TcpFlagsText`

---

### 12. ASimAuthenticationEventLogs

| Property | Value |
|---|---|
| `outputStream` | `Microsoft-ASimAuthenticationEventLogs` |
| `AutomationVariable` | `ASimAuthenticationEventLogsDCRId` |
| Schema Ref | https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/asimauthenticationeventlogs |
| Priority | ⭐⭐ High — normalized auth across on-prem, cloud, VPN |

**Why add:** ASIM authentication normalization allows writing analytics rules that work across Linux PAM, Windows Logon, Okta, Azure AD, and VPN logs simultaneously. Powerful for lateral movement scenarios.

**Key DCR columns:** `TimeGenerated`, `EventType`, `EventSubType`, `EventResult`, `EventResultDetails`, `EventSeverity`, `EventCount`, `ActorUsername`, `ActorUserId`, `ActorUserType`, `ActorOriginalUserType`, `SrcIpAddr`, `SrcHostname`, `TargetUsername`, `TargetUserId`, `TargetUserType`, `Application`, `LogonMethod`, `LogonProtocol`, `DvcHostname`, `DvcIpAddr`, `DvcOs`, `EventVendor`, `EventProduct`, `EventSchemaVersion`, `TargetAppName`, `TargetAppId`, `TargetAppType`

---

### 13. ASimProcessEventLogs

| Property | Value |
|---|---|
| `outputStream` | `Microsoft-ASimProcessEventLogs` |
| `AutomationVariable` | `ASimProcessEventLogsDCRId` |
| Schema Ref | https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/asimprocesseventlogs |
| Priority | ⭐⭐ High — normalized process events for EDR/endpoint scenarios |

**Why add:** Normalized process creation events allow writing detections for LOLBins, PowerShell abuse, malware execution, and lateral movement techniques across CrowdStrike, Defender, Sysmon, and Linux auditd.

**Key DCR columns:** `TimeGenerated`, `EventType`, `EventSubType`, `EventResult`, `EventSeverity`, `DvcHostname`, `DvcIpAddr`, `DvcOs`, `DvcOsVersion`, `ActorUsername`, `ActorUserId`, `ActorUserType`, `ActorSessionId`, `ParentProcessName`, `ParentProcessId`, `ParentProcessGuid`, `ActingProcessName`, `ActingProcessId`, `ActingProcessGuid`, `ActingProcessCommandLine`, `ActingProcessMD5`, `ActingProcessSHA1`, `ActingProcessSHA256`, `TargetProcessName`, `TargetProcessId`, `TargetProcessGuid`, `TargetProcessCommandLine`, `TargetProcessMD5`, `TargetProcessSHA256`, `EventVendor`, `EventProduct`, `EventSchemaVersion`

---

### 14. ASimFileEventLogs

| Property | Value |
|---|---|
| `outputStream` | `Microsoft-ASimFileEventLogs` |
| `AutomationVariable` | `ASimFileEventLogsDCRId` |
| Schema Ref | https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/asimfileeventlogs |
| Priority | ⭐ Medium — file access events for DLP / exfiltration demos |

**Why add:** Captures file create/delete/rename/copy operations normalized across Windows, Linux, and cloud storage. Useful for data staging and exfiltration detection scenarios.

**Key DCR columns:** `TimeGenerated`, `EventType`, `EventSubType`, `EventResult`, `EventSeverity`, `DvcHostname`, `DvcIpAddr`, `DvcOs`, `ActorUsername`, `ActorUserId`, `ActorUserType`, `ActorSessionId`, `TargetFileName`, `TargetFilePath`, `TargetFileSize`, `TargetFileMD5`, `TargetFileSHA256`, `TargetFileExtension`, `SrcFileName`, `SrcFilePath`, `SrcFileSize`, `EventVendor`, `EventProduct`, `EventSchemaVersion`, `NetworkApplicationProtocol`, `TargetUrl`

---

### 15. ThreatIntelligenceIndicator

| Property | Value |
|---|---|
| `outputStream` | `Microsoft-ThreatIntelligenceIndicator` |
| `AutomationVariable` | `ThreatIntelligenceIndicatorDCRId` |
| Schema Ref | https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/threatintelligenceindicator |
| Priority | ⭐⭐ High — enables TI-match analytics rules for demo incidents |

**Why add:** Ingesting known-bad IOCs (IPs, domains, file hashes) enables all TI-match analytics rules to fire when other sample data contains those IOCs. Dramatically increases realism of demo incidents without requiring live threat intel.

**Key DCR columns:** `TimeGenerated`, `SourceSystem`, `IndicatorId`, `ThreatType`, `TrafficLightProtocolLevel`, `Tags`, `Active`, `Confidence`, `Description`, `DomainName`, `EmailEncoding`, `EmailFromAddress`, `EmailFromName`, `EmailLanguage`, `EmailReplyToAddress`, `EmailSenderAddress`, `EmailSenderName`, `EmailSourceDomain`, `EmailSourceIpAddress`, `EmailSubject`, `EmailXMailer`, `ExpirationDateTime`, `ExternalIndicatorId`, `FileCompileDateTime`, `FileCreatedDateTime`, `FileHashType`, `FileHashValue`, `FileMutexName`, `FileName`, `FilePacker`, `FilePath`, `FileSize`, `FileType`, `KillChainActions`, `MalwareFamilyNames`, `NetworkCidrBlock`, `NetworkDestinationAsn`, `NetworkDestinationCidrBlock`, `NetworkDestinationIPv4`, `NetworkDestinationIPv6`, `NetworkDestinationPort`, `NetworkIPv4`, `NetworkIPv6`, `NetworkPort`, `NetworkProtocol`, `NetworkSourceAsn`, `NetworkSourceCidrBlock`, `NetworkSourceIPv4`, `NetworkSourceIPv6`, `NetworkSourcePort`, `NetworkUrl`, `UserAgent`, `Action`, `AdditionalInformation`, `AzureTenantId`
