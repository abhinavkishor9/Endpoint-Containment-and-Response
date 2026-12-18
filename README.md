# Endpoint Containment and Response
## Overview

This lab demonstrates a practical endpoint containment and response workflow using Windows PowerShell and Microsoft Defender.

The investigation focuses on collecting endpoint security information, reviewing Microsoft Defender threat history, examining Defender configuration events, preserving a controlled test artifact, and making evidence-based containment and remediation decisions.

The exercise uses a harmless text file to simulate an endpoint incident. No malware was executed, and no actual containment or remediation was performed.

## Lab Environment

| Component | Details |
|---|---|
| Endpoint | DESKTOP-9MMM37V |
| Operating System | Windows 10 Pro |
| Windows Version | 2009 |
| OS Build | 26300 |
| Shell | PowerShell 7.7.1 |
| Endpoint Security | Microsoft Defender |
| Endpoint Monitoring | Sysmon |
| Log Collection | Windows Defender Operational Log |
| Additional Agent | Wazuh Agent |

## Investigation Workflow

The lab covered the following activities:

1. Workspace preparation.
2. Endpoint security baseline collection.
3. Microsoft Defender threat history review.
4. Defender Operational event log review.
5. Controlled artifact creation and evidence preservation.
6. Containment decision.
7. Remediation decision.
8. Post-response endpoint health verification.
9. Investigation timeline and evidence inventory generation.

## Key Findings

### 1. Endpoint Security Baseline

The initial Defender status showed:

| Setting | Result |
|---|---|
| AMServiceEnabled | True |
| AntivirusEnabled | True |
| RealTimeProtectionEnabled | False |
| BehaviorMonitorEnabled | False |
| IoavProtectionEnabled | False |
| IsTamperProtected | True |
| AntivirusSignatureVersion | 1.467.44.0 |

The WinDefend, Sysmon64, and WazuhSvc services were running.

The WdNisSvc service was stopped and configured for manual startup.

The disabled Defender protection settings were recorded as an endpoint security posture finding. Their cause was not established during this exercise.

### 2. Defender Threat History

The following PowerShell commands were used:

```powershell
Get-MpThreat

Get-MpThreatDetection
```

Both exported files were empty.

No threat records were returned by these commands during collection. This does not establish that the endpoint has never experienced a threat.

### 3. Defender Event Log Review

The investigation queried these event IDs:

- 1116 – Malware or potentially unwanted software detected.
- 1117 – Defender action taken.
- 1118 – Defender action failed.
- 1119 – Critical Defender action failure.
- 5007 – Defender configuration changed.

The PowerShell query returned 500 records, all of which were Event ID 5007.

The extracted Defender event export separately reported 243 Event ID 5007 entries spanning 15 November to 18 December 2026. These are treated as separate reported datasets.

Event ID 5007 indicates a configuration change. It does not automatically establish malicious activity.

### 4. Controlled Artifact

A harmless investigation artifact was created:

```text
C:\EPP-EDR-Labs\Step02-Lab05\evidence\simulated-incident\suspicious-demo.txt
```

File details:

| Attribute | Value |
|---|---|
| File size | 130 bytes |
| Created | 18-Dec-2026 07:27:47 |
| Last modified | 18-Dec-2026 07:27:47 |
| Hash algorithm | SHA256 |

SHA256:

```text
762A8BB449148D59319BFF6A4AE536EE359BCB221374DFC3BD1EC8D7F0608FCC
```

The file explicitly identifies itself as a harmless investigation artifact and does not contain executable malware.

### 5. Containment Decision

**Decision: SIMULATED**

No actual network isolation was performed.

The artifact was harmless, and no confirmed malicious activity had been established.

The decision was to preserve evidence and continue investigation rather than isolate the endpoint without sufficient justification.

### 6. Remediation Decision

**Decision: NOT REQUIRED FOR THIS SIMULATION**

The following actions were performed:

- File metadata collection.
- SHA256 hash calculation.
- Evidence preservation.

The following actions were not performed:

- File deletion.
- Quarantine.
- System configuration changes.

### 7. Post-Response Verification

The endpoint security status was collected again.

`Compare-Object` returned no differences between the initial and post-response Defender status files.

`Test-Path` confirmed that the controlled artifact remained present.

These checks confirm that the compared Defender status values remained unchanged and the test file was not removed. They do not prove that the endpoint is malware-free.

## Investigation Duration

| Detail | Value |
|---|---|
| Start | 18-Dec-2026 07:22:36 |
| End | 18-Dec-2026 07:36:12 |
| Duration | 13 minutes 36 seconds |

## Key Learning Outcomes

- Establishing an endpoint security baseline before response.
- Reviewing Microsoft Defender threat history using PowerShell.
- Filtering and interpreting Defender Operational events.
- Understanding Event ID 5007 and configuration changes.
- Preserving file metadata and SHA256 evidence.
- Distinguishing simulated containment from actual isolation.
- Making remediation decisions based on verified evidence.
- Verifying endpoint state after response activities.

## Conclusion

This exercise demonstrates that endpoint response is not simply about isolating a machine or deleting a suspicious file.

An analyst must first establish what happened, preserve relevant evidence, assess the available telemetry, and determine whether containment or remediation is justified.

In this simulation, no confirmed malicious activity was established. Therefore, the appropriate decision was to preserve the evidence and avoid unnecessary system changes.
