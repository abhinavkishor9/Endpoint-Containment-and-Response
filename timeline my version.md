# Investigation Timeline
## Activity Timeline

The available execution transcript records the overall start and end times and the sequence of workflow activities. Exact timestamps are included below only where they were explicitly recorded.

| Sequence | Activity | Status | Details |
|---:|---|---|---|
| 1 | Workspace preparation | Completed | Created evidence, logs, analysis, and reports directories. |
| 2 | Investigation start | Completed | Recorded start time: 07:22:36. |
| 3 | Endpoint baseline collection | Completed | Collected system, Defender, and service information. |
| 4 | Defender threat history review | Completed | Queried Get-MpThreat and Get-MpThreatDetection. Both output files were empty. |
| 5 | Defender event log review | Completed | Queried selected Defender event IDs. The PowerShell query returned 500 Event ID 5007 records. |
| 6 | Controlled artifact creation | Completed | Created suspicious-demo.txt at 07:27:47. |
| 7 | Evidence preservation | Completed | Collected file metadata and SHA256 hash. |
| 8 | Containment decision | Simulated | No actual network isolation performed. |
| 9 | Remediation decision | Simulated | No deletion, quarantine, or configuration changes. |
| 10 | Endpoint health verification | Completed | Compared Defender status files and confirmed the test file remained present. |
| 11 | Investigation end | Completed | Recorded end time: 07:36:12. |

## Controlled Artifact Details

| Attribute | Value |
|---|---|
| File | suspicious-demo.txt |
| Creation Time | 07:27:47 |
| Last Write Time | 07:27:47 |
| Size | 130 bytes |
| SHA256 | 762A8BB449148D59319BFF6A4AE536EE359BCB221374DFC3BD1EC8D7F0608FCC |

