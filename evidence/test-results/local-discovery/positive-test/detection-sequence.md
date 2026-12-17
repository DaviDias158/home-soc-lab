# Positive Test - Ordered Local Discovery Sequence

## 1. Objective

Validate that the Wazuh correlation rules identify three distinct Windows local discovery activities when executed in the configured order.

## 2. Test Sequence

The following commands were executed on the Windows 11 endpoint:

1. `whoami.exe` - Current user identification.
2. `Get-LocalUser` - Local account enumeration.
3. `Get-LocalGroupMember` - Local group membership enumeration.

## 3. Observed Results

| Stage | Rule ID | Detection | Result |
|---|---|---|---|
| 1 | 100100 | `whoami.exe` | Triggered |
| 2 | 100104 | First correlation stage | Matched |
| 3 | 100105 | Final ordered correlation | Triggered |

The intermediate rule `100104` uses `no_log`, so it does not produce a separate alert entry.

## 4. Final Alert

| Property | Observed Value |
|---|---|
| Rule ID | 100105 |
| Severity | 8 |
| Frequency | 2 |
| Windows Event ID | 4104 |
| MITRE ATT&CK | T1033, T1087.001, T1069.001 |
| Timestamp (UTC) | 2026-12-16 22:18:39.716 |

The final alert contained the `Get-LocalGroupMember` command in its event data.

The first recorded detection (`100100`) occurred at 22:17:37.564 UTC. The final correlation alert occurred at 22:18:39.716 UTC, approximately 62 seconds later.

## 5. Dashboard Evidence

Screenshot: `evidence/dashboard/local-discovery/positive-correlation-100105.png`

Structured alert data: `positive-test/sequence-alert.json`

## 6. Conclusion

The test successfully demonstrated that the Wazuh correlation logic can identify the configured ordered sequence of local discovery activities.

**Result: PASSED**
