# Endpoint-Containment-and-Response
## Overview
### 1. What Is Endpoint Containment?

Endpoint containment is the process of limiting the ability of a potentially compromised endpoint to communicate with other systems or continue harmful activity.

The objective is to prevent an incident from spreading while preserving the evidence needed for investigation.

Common containment actions include:

- Isolating an endpoint from the network.
- Disabling or restricting compromised accounts.
- Blocking malicious processes or connections.
- Preventing access to affected resources.

Containment should be based on an appropriate level of confidence and operational risk.

### 2. What Is Endpoint Remediation?

Remediation focuses on removing the cause of an incident and restoring the endpoint to a secure state.

Depending on the incident, remediation may include:

- Quarantining malicious files.
- Removing persistence mechanisms.
- Disabling unauthorized services or scheduled tasks.
- Patching exploited vulnerabilities.
- Resetting compromised credentials.
- Restoring affected systems.

Remediation should follow evidence collection and investigation. Removing artifacts too early can destroy useful forensic evidence.

### 3. Microsoft Defender Status

Microsoft Defender provides endpoint antivirus and protection capabilities.

PowerShell can be used to inspect its configuration:

```powershell
Get-MpComputerStatus
```

Important properties include:

| Property | Purpose |
|---|---|
| AMServiceEnabled | Reports whether the antimalware service is enabled. |
| AntivirusEnabled | Reports whether antivirus protection is enabled. |
| RealTimeProtectionEnabled | Reports real-time protection status. |
| BehaviorMonitorEnabled | Reports behavior monitoring status. |
| IoavProtectionEnabled | Reports IOAV protection status. |
| IsTamperProtected | Reports Tamper Protection status. |
| AntivirusSignatureVersion | Reports the installed signature version. |

A running Defender service does not necessarily mean every protection feature is enabled.

### 4. Defender Threat History

PowerShell provides commands for reviewing Defender threat information.

```powershell
Get-MpThreat
```

Displays threat information available through the Defender interface.

```powershell
Get-MpThreatDetection
```

Displays threat detection history.

An empty result means no records were returned by the command at the time of collection. It should not be treated as proof that no previous threat activity occurred.

### 5. Microsoft Defender Operational Events

The Windows Defender Operational event log records Defender activity.

Relevant event IDs include:

| Event ID | Description |
|---|---|
| 1116 | Malware or potentially unwanted software detected. |
| 1117 | Defender action taken. |
| 1118 | Defender action failed. |
| 1119 | Critical Defender action failure. |
| 5007 | Defender configuration changed. |

#### Event ID 5007

Event ID 5007 is especially useful when reviewing Defender configuration changes.

An analyst should examine the old value, new value, timestamp, and surrounding activity.

A configuration change does not automatically mean that an attacker disabled protection.

### 6. Evidence Preservation

Before taking response actions, relevant evidence should be preserved.

File metadata can be collected using:

```powershell
Get-Item $TestPath |
Select-Object FullName, Length, CreationTime, LastWriteTime
```

A SHA256 hash can be calculated using:

```powershell
Get-FileHash $TestPath -Algorithm SHA256
```

A hash helps identify file contents and verify integrity.

It does not determine whether the file is malicious.

### 7. Containment Decision

Before isolating an endpoint, an analyst should consider:

- Is there confirmed malicious activity?
- Is the endpoint communicating with suspicious infrastructure?
- Is there evidence of lateral movement?
- Could the endpoint affect other systems?
- Would isolation disrupt critical business operations?
- Is additional evidence collection required first?

The decision should be documented with its supporting evidence.

### 8. Remediation Decision

Before deleting or quarantining a file, the analyst should establish:

- Whether the file is malicious.
- Whether the file is associated with suspicious activity.
- Whether it is involved in persistence or execution.
- Whether evidence has been preserved.
- Whether remediation is authorized.

A suspicious filename alone is not sufficient justification for deletion.

### 9. Post-Response Verification

After response actions, the analyst should verify:

- Endpoint security service status.
- Defender protection configuration.
- Presence or absence of the investigated artifact.
- Whether intended containment actions were applied.
- Whether the endpoint has returned to its expected state.

Verification should be based on observable results, not assumptions.

### 10. Key Principle

Effective endpoint response is evidence-driven.

An analyst should not automatically isolate a machine or delete a file simply because something appears suspicious.

The correct sequence is:

**Collect evidence → Investigate → Assess risk → Decide → Respond → Verify**

This lab demonstrates the importance of documenting a decision not to perform containment or remediation when the evidence does not justify those actions.

This lab demonstrates a practical endpoint containment and response workflow using Windows PowerShell and Microsoft Defender.

The investigation focuses on collecting endpoint security information, reviewing Microsoft Defender threat history, examining Defender configuration events, preserving a controlled test artifact, and making evidence-based containment and remediation decisions.

The exercise uses a harmless text file to simulate an endpoint incident. No malware was executed, and no actual containment or remediation was performed.

## Lab Objectives

### Primary Objective

Practice a structured endpoint response workflow using Windows PowerShell and Microsoft Defender, with an emphasis on evidence preservation and justified response decisions.

### Learning Objectives

By completing this lab, the analyst should be able to:

1. Prepare an organized endpoint investigation workspace.
2. Collect basic endpoint system information.
3. Review Microsoft Defender protection settings.
4. Inspect endpoint security service status.
5. Retrieve Defender threat information using PowerShell.
6. Query the Microsoft Defender Operational event log.
7. Identify and interpret relevant Defender event IDs.
8. Understand the significance and limitations of Event ID 5007.
9. Create a harmless controlled investigation artifact.
10. Collect file metadata and calculate its SHA256 hash.
11. Document a containment decision based on available evidence.
12. Document whether remediation is required.
13. Compare initial and post-response endpoint security status.
14. Generate an investigation timeline.
15. Create an evidence inventory and hash report.
16. Distinguish simulated response actions from actions actually performed.

### Expected Deliverables

- Endpoint security baseline.
- Defender threat history output.
- Defender event log export.
- Controlled artifact and file metadata.
- SHA256 hash record.
- Containment decision.
- Remediation decision.
- Post-response verification.
- Investigation timeline.
- Evidence inventory.
- Evidence hash report.

### Success Criteria

The lab is considered complete when:

- Endpoint baseline information is collected.
- Defender threat history is reviewed.
- Relevant Defender events are exported and examined.
- The controlled artifact is preserved with metadata and a SHA256 hash.
- Containment and remediation decisions are documented.
- Post-response checks are completed.
- The investigation timeline and evidence reports are generated.

### Important Constraint

This is a controlled simulation.

No executable malware is used, and actual endpoint isolation, file quarantine, deletion, or system configuration changes are outside the scope of this exercise.


## Lab Scenario

### Scenario

A SOC analyst is asked to review a Windows endpoint after concerns are raised about its security posture.

The endpoint has Microsoft Defender, Sysmon, and a Wazuh agent installed.

The analyst must establish the current endpoint security state, review Defender threat information, examine relevant Defender configuration events, and preserve a controlled investigation artifact.

The objective is to determine whether the available evidence justifies containment or remediation.

### Incident Reference

```text
LAB05-SIMULATED-001
```

### Endpoint

```text
Hostname: DESKTOP-9MMM37V
Operating System: Windows 10 Pro
PowerShell: 7.7.1
```

### Initial Conditions

The analyst begins by collecting:

- Endpoint system information.
- Microsoft Defender protection status.
- Security service status.
- Sysmon service status.
- Defender threat history.

The initial Defender baseline reports that the antivirus service and antivirus component are enabled, but real-time protection, behavior monitoring, and IOAV protection are disabled.

The reason for these settings is unknown.

### Investigation Tasks

#### Task 1 – Establish Endpoint Baseline

Collect system information and determine the current state of Defender, Sysmon, and Wazuh services.

#### Task 2 – Review Defender Threat History

Use PowerShell to retrieve available threat and detection history.

Record whether any entries are returned.

#### Task 3 – Review Defender Operational Events

Examine relevant event IDs:

- 1116
- 1117
- 1118
- 1119
- 5007

Review the event timestamps and configuration changes.

#### Task 4 – Preserve a Controlled Artifact

Create a harmless text file to represent an investigation artifact.

Collect:

- File path.
- File size.
- Creation time.
- Last modified time.
- SHA256 hash.

#### Task 5 – Assess Containment

Determine whether the available evidence justifies endpoint isolation.

Document the decision and its reasoning.

#### Task 6 – Assess Remediation

Determine whether the artifact should be deleted or quarantined.

Document the decision and the actions that were not performed.

#### Task 7 – Verify Endpoint State

Collect Defender status again and compare it with the initial baseline.

Confirm whether the controlled artifact remains present.

#### Task 8 – Document the Investigation

Generate the response timeline, evidence inventory, and hash report.

### Actual Lab Outcome

The controlled artifact was harmless and did not contain executable malware.

The threat-history commands returned no records.

The Defender event review showed configuration-change activity, but no confirmed malicious activity was established through the available evidence.

The endpoint's Defender baseline showed several disabled protection settings. Their cause was not established.

### Response Decision

#### Containment

**SIMULATED – No actual network isolation performed.**

The decision was to preserve evidence and continue investigation.

#### Remediation

**NOT REQUIRED FOR THIS SIMULATION.**

No deletion, quarantine, or system configuration changes were performed.

### Expected Analyst Conclusion

The analyst should distinguish between an endpoint security weakness and a confirmed security incident.

Disabled protection settings warrant investigation and policy review, but they do not independently prove compromise.

Likewise, Defender Event ID 5007 records configuration changes but does not automatically establish malicious modification.

The appropriate response in this simulation is to preserve the available evidence, document the security posture, and avoid unnecessary containment or remediation actions without supporting evidence.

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

