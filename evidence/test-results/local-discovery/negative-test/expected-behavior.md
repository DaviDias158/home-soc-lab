# Negative Test - Isolated Local Account Enumeration

## 1. Objective

Verify that executing `Get-LocalUser` without a preceding `whoami.exe` event does not trigger the final ordered correlation rule.

## 2. Test Scenario

The Wazuh Manager was restarted before the test to clear previous in-memory correlation state.

The following command was executed on the Windows endpoint:

```powershell
Get-LocalUser | Select-Object Name, Enabled
```

No preceding `whoami.exe` activity was generated within the correlation window.

## 3. Expected Behavior

- Rule `100101` should identify the PowerShell command.
- Rule `100104` should not satisfy its correlation condition.
- Rule `100105` should not generate a final correlation alert.

## 4. Observed Results

| Property | Observed Value |
|---|---|
| Individual Rule ID | 100101 |
| Severity | 5 |
| Windows Event ID | 4104 |
| MITRE ATT&CK | T1087.001 |
| Timestamp (UTC) | 2026-12-16 03:36:31.757 |
| Final correlation | 100105 |
| Final correlation triggered | No |

The individual detection was successfully generated, while the final correlation rule remained inactive.

## 5. Dashboard Evidence

Screenshot: `evidence/dashboard/local-discovery/negative-isolated-get-localuser.png`

Structured alert data: `negative-test/isolated-detection.json`

## 6. Conclusion

The test demonstrated that isolated local account enumeration does not satisfy the configured ordered correlation sequence.

**Result: PASSED**
