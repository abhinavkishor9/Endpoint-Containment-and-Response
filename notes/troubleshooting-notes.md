
# Troubleshooting Notes – Endpoint Containment and Response

## 1. PowerShell Execution Environment

The lab was executed using PowerShell 7.7.1.

The working directory was:

```powershell
C:\EPP-EDR-Labs\Step02-Lab05
```

The lab directories were created using `New-Item` with `-Force`.

This allowed the folder structure to be created without manually creating each directory.

## 2. Empty Defender Threat History

Commands:

```powershell
Get-MpThreat
Get-MpThreatDetection
```

Both commands returned no visible records.

The corresponding output files were empty.

### Interpretation

An empty result means no records were returned by those commands during collection.

It does not prove that the endpoint has never experienced a threat.

The correct approach is to document the empty result without treating it as proof of a clean endpoint.

## 3. Defender Event Query

The event query used:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = "Microsoft-Windows-Windows Defender/Operational"
    Id = 1116, 1117, 1118, 1119, 5007
} -MaxEvents 500 -ErrorAction SilentlyContinue
```

The query returned 500 records, all Event ID 5007.

### Important Limitation

`-MaxEvents 500` limits the number of returned records.

The result should not be interpreted as the complete history of all Defender events.

The extracted event export separately reported 243 Event ID 5007 records. The difference between these counts was not reconciled by the available evidence.

## 4. Understanding Event ID 5007

Event ID 5007 records Microsoft Defender configuration changes.

Examples included changes to:

- UX configuration.
- Defender configuration hashes.
- Initialization progress.
- Product application data paths.
- Feature configuration.

### Common Interpretation Mistake

A 5007 event should not automatically be classified as malicious.

An analyst should examine:

1. The changed setting.
2. The old and new values.
3. The event timestamp.
4. Related system and Defender activity.
5. Whether the change is expected or authorized.

The event should be correlated with other telemetry before making an incident determination.

## 5. Export-Csv Warning

During export, PowerShell displayed:

```text
WARNING: Parameter 'NoTypeInformation' is obsolete.
This parameter is obsolete and has no effect.
```

The warning appeared because `-NoTypeInformation` is obsolete in the PowerShell version used.

The CSV files were still generated.

### Recommended Command

Use:

```powershell
$DefenderEvents |
Select-Object TimeCreated, Id, LevelDisplayName, Message |
Export-Csv "$BasePath\logs\defender-events.csv"
```

The default PowerShell behavior already excludes type information.

## 6. Defender Protection Settings

The collected baseline showed:

```text
AMServiceEnabled          : True
AntivirusEnabled          : True
RealTimeProtectionEnabled : False
BehaviorMonitorEnabled    : False
IoavProtectionEnabled     : False
IsTamperProtected         : True
```

### Interpretation

The Defender service and antivirus component reported as enabled, but several protection capabilities were disabled.

A running WinDefend service does not necessarily mean every Defender protection feature is active.

The cause of these disabled settings was not established during the lab.

Do not change the configuration during evidence collection unless the investigation scope specifically requires it.

## 7. Service Status Interpretation

The initial service output showed:

| Service | Status |
|---|---|
| WinDefend | Running |
| WdNisSvc | Stopped |
| WazuhSvc | Running |
| Sysmon64 | Running |

A stopped service should be interpreted in the context of its startup configuration and endpoint security architecture.

The lab recorded the status but did not establish why WdNisSvc was stopped.

## 8. Evidence Preservation

The controlled artifact was created with a fixed text payload.

Metadata was collected using:

```powershell
Get-Item $TestPath |
Select-Object FullName, Length, CreationTime, LastWriteTime
```

SHA256 was calculated using:

```powershell
Get-FileHash $TestPath -Algorithm SHA256
```

The resulting hash was:

```text
762A8BB449148D59319BFF6A4AE536EE359BCB221374DFC3BD1EC8D7F0608FCC
```

A hash is useful for integrity verification and comparison.

It is not a malware verdict.

## 9. Compare-Object Returned No Output

The initial and post-response Defender status files were compared:

```powershell
Compare-Object `
    (Get-Content "$BasePath\evidence\baseline\defender-status.txt") `
    (Get-Content "$BasePath\evidence\baseline\post-response-defender-status.txt")
```

No output was returned.

### Interpretation

No textual differences were found between the two files.

This is consistent with the decision not to change Defender configuration during the simulation.

## 10. Evidence Inventory and Hash Export

The lab generated:

```text
reports/evidence-inventory.csv
reports/evidence-hashes.csv
```

These files provide an inventory of collected files and a record of calculated hashes.

When generating a hash inventory, exclude the hash report itself to avoid attempting to hash a file while it is being generated.

## 11. Key Lessons

- Empty threat history output must be interpreted carefully.
- Event ID 5007 is a configuration-change event, not automatic proof of compromise.
- A capped event query is not necessarily a complete historical review.
- Running security services do not guarantee all protection features are active.
- Hashes preserve file identity and support integrity checks.
- Containment should be based on evidence and operational risk.
- Remediation should not be performed merely because a file appears suspicious.
