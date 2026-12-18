
# Investigation Notes – Endpoint Containment and Response

## 1. Incident Information

| Field | Details |
|---|---|
| Incident ID | LAB05-SIMULATED-001 |
| Endpoint | DESKTOP-9MMM37V |
| Operating System | Windows 10 Pro |
| OS Build | 26300 |
| PowerShell | 7.7.1 |
| Investigation Date | 18-Dec-2026 |
| Start Time | 07:22:36 |
| End Time | 07:36:12 |
| Duration | 00:13:36.0433366 |

## 2. Investigation Scope

The objective was to examine endpoint security status, review Microsoft Defender threat information, inspect configuration-change events, preserve a controlled file artifact, and document response decisions.

No real malware was introduced.

No actual endpoint isolation, quarantine, or remediation was performed.

## 3. Endpoint Baseline

### Defender Configuration

Command:

```powershell
Get-MpComputerStatus |
Select-Object AMServiceEnabled,
              AntivirusEnabled,
              RealTimeProtectionEnabled,
              BehaviorMonitorEnabled,
              IoavProtectionEnabled,
              IsTamperProtected,
              AntivirusSignatureVersion
```

Observed output:

| Setting | Value |
|---|---|
| AMServiceEnabled | True |
| AntivirusEnabled | True |
| RealTimeProtectionEnabled | False |
| BehaviorMonitorEnabled | False |
| IoavProtectionEnabled | False |
| IsTamperProtected | True |
| AntivirusSignatureVersion | 1.467.44.0 |

### Service Status

Command:

```powershell
Get-Service WinDefend, WdNisSvc, WazuhSvc |
Select-Object Name, Status, StartType
```

Observed:

| Service | Status | Startup Type |
|---|---|---|
| WinDefend | Running | Automatic |
| WdNisSvc | Stopped | Manual |
| WazuhSvc | Running | Automatic |
| Sysmon64 | Running | Automatic |

### Initial Assessment

The Defender antivirus service was running, but three protection settings were disabled:

- Real-time protection.
- Behavior monitoring.
- IOAV protection.

This is a significant security posture finding.

The investigation did not establish why these settings were disabled. The configuration should be reviewed against the endpoint's intended security policy.

## 4. Defender Threat History

Commands:

```powershell
Get-MpThreat |
Format-List *

Get-MpThreatDetection |
Format-List *
```

Both commands returned no visible records during collection.

The following evidence files were generated:

```text
evidence/defender/detected-threats.txt
evidence/defender/threat-detection-history.txt
```

Both files had a size of zero bytes.

### Assessment

No threat records were returned by these queries during this collection.

This is not proof that no previous threat activity occurred on the endpoint.

## 5. Defender Operational Event Review

The following event IDs were queried:

```powershell
$DefenderEvents = Get-WinEvent -FilterHashtable @{
    LogName = "Microsoft-Windows-Windows Defender/Operational"
    Id = 1116, 1117, 1118, 1119, 5007
} -MaxEvents 500 -ErrorAction SilentlyContinue
```

The results were exported:

```powershell
$DefenderEvents |
Select-Object TimeCreated, Id, LevelDisplayName, Message |
Export-Csv "$BasePath\logs\defender-events.csv"
```

The query returned:

| Event ID | Records |
|---|---:|
| 5007 | 500 |
| Total returned | 500 |

All 500 records returned by this query were Event ID 5007.

### Event ID 5007

Event ID 5007 indicates that Microsoft Defender Antivirus configuration changed.

Examples observed in the extracted event data included:

- UX configuration changes.
- Defender configuration hash changes.
- Defender initialization progress.
- Product application data path changes.
- Defender platform and feature configuration changes.

These entries require contextual analysis.

A configuration-change event alone does not establish that an attacker modified Defender settings.

### Separate Extracted Event Export

The Google AI Mode extraction also described a Defender event export containing:

- 243 Event ID 5007 records.
- Earliest reported event: 15-Nov-2026 14:22:15.
- Latest reported event: 18-Dec-2026 07:17:31.

This count differs from the 500 records returned by the original PowerShell query.

The two counts are retained separately because the available extracts do not establish that they represent an identical collection or export.

## 6. Controlled Artifact Creation

File:

```text
C:\EPP-EDR-Labs\Step02-Lab05\evidence\simulated-incident\suspicious-demo.txt
```

Content:

```text
Controlled endpoint response simulation.
This file is a harmless investigation artifact.
It does not contain executable malware.
```

### File Metadata

| Attribute | Value |
|---|---|
| Size | 130 bytes |
| Creation Time | 18-Dec-2026 07:27:47 |
| Last Write Time | 18-Dec-2026 07:27:47 |

### SHA256

```text
762A8BB449148D59319BFF6A4AE536EE359BCB221374DFC3BD1EC8D7F0608FCC
```

The hash identifies the collected file contents. It does not establish whether a file is malicious.

## 7. Containment Assessment

Incident reference:

```text
LAB05-SIMULATED-001
```

Decision:

**SIMULATED – No actual network isolation performed.**

Reason:

- The test artifact was harmless.
- No confirmed malicious activity was established.
- There was insufficient evidence to justify actual isolation.

Analyst action:

- Preserve evidence.
- Continue investigation.
- Review relevant endpoint telemetry.
- Escalate if genuine indicators of compromise are identified.

## 8. Remediation Assessment

Decision:

**NOT REQUIRED FOR THIS SIMULATION.**

Actions completed:

- File metadata collected.
- SHA256 calculated.
- Evidence preserved.

Actions not performed:

- No file deletion.
- No quarantine operation.
- No system configuration changes.

The decision was based on the absence of confirmed malicious activity in the controlled exercise.

## 9. Post-Response Verification

Defender status was collected again using:

```powershell
Get-MpComputerStatus |
Select-Object AMServiceEnabled,
              AntivirusEnabled,
              RealTimeProtectionEnabled,
              BehaviorMonitorEnabled,
              IoavProtectionEnabled,
              IsTamperProtected,
              AntivirusSignatureVersion
```

The initial and post-response files were compared:

```powershell
Compare-Object `
    (Get-Content "$BasePath\evidence\baseline\defender-status.txt") `
    (Get-Content "$BasePath\evidence\baseline\post-response-defender-status.txt")
```

No differences were returned.

The controlled file was checked:

```powershell
Test-Path $TestPath
```

Result:

```text
True
```

### Assessment

- No textual differences were found in the compared Defender status files.
- The controlled artifact remained present.
- No actual remediation was performed.

These checks do not establish that the endpoint is free from malware.

## 10. Evidence Inventory

The following evidence was generated:

```text
evidence/
├── baseline/
│   ├── defender-status.txt
│   ├── post-response-defender-status.txt
│   ├── post-response-services.txt
│   ├── security-services.txt
│   ├── sysmon-status.txt
│   └── system-information.txt
│
├── defender/
│   ├── detected-threats.txt
│   └── threat-detection-history.txt
│
└── simulated-incident/
    ├── file-hash.txt
    ├── file-metadata.txt
    └── suspicious-demo.txt

logs/
└── defender-events.csv

analysis/
├── containment-decision.txt
├── end-time.txt
├── investigation-duration.txt
├── remediation-decision.txt
├── response-timeline.csv
└── start-time.txt

reports/
├── evidence-hashes.csv
└── evidence-inventory.csv
```

Evidence inventory and SHA256 reports were generated.

The existence of these reports confirms that the collection commands ran; it does not independently validate every hash entry in the generated inventory.

## 11. Investigation Conclusion

The investigation identified a Defender configuration posture requiring attention:

- Real-time protection was disabled.
- Behavior monitoring was disabled.
- IOAV protection was disabled.

No threat records were returned by the threat-history queries.

The Defender event review showed configuration-change activity, but Event ID 5007 entries alone do not establish malicious modification.

The controlled artifact was harmless and its metadata and SHA256 were preserved.

No confirmed malicious activity was established. Therefore, containment and remediation were documented as simulated decisions, with no actual system changes.

The main lesson is that response actions must be proportionate to verified evidence. Unnecessary isolation or deletion can disrupt systems and destroy useful evidence.
