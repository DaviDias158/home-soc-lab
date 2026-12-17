# Windows Local Discovery Detection and Correlation

## 1. Overview

This detection scenario was developed as part of the Home SOC Lab project.

Its purpose is to identify a sequence of Windows local discovery activities that may indicate reconnaissance performed by an attacker after gaining access to a system.

The implementation uses three individual detection rules and two correlation rules to identify a specific sequence of activities:

1. Current user identification using `whoami.exe`.
2. Local account enumeration using `Get-LocalUser`.
3. Local group membership enumeration using `Get-LocalGroupMember`.

The final correlation generates a Level 8 alert when the three activities occur in the configured order and within the specified time windows.

## 2. Environment

| Component | Version / Configuration |
|---|---|
| SIEM | Wazuh |
| Wazuh Manager | 4.14.11 |
| Wazuh Agent | 4.14.11 |
| Endpoint OS | Windows 11 Home |
| Process creation logging | Windows Security Event ID 4688 |
| PowerShell logging | PowerShell Operational Event ID 4104 |
| Rule configuration | `local_rules.xml` |

## 3. Detection Architecture

The detection logic is divided into three individual detection rules and two correlation stages.

```text
Windows Endpoint
       |
       +-- Process Creation (Event ID 4688)
       |       |
       |       +-- whoami.exe
       |               |
       |               v
       |          Rule 100100
       |               |
       |               |
       +-- PowerShell Script Block Logging (Event ID 4104)
               |
               +-- Get-LocalUser
               |       |
               |       v
               |   Rule 100101
               |       |
               |       v
               |   Rule 100104
               |   Correlation Stage 1
               |       |
               |       |
               +-- Get-LocalGroupMember
                       |
                       v
                   Rule 100102
                       |
                       v
                   Rule 100105
                   Final Correlation
                       |
                       v
                   Level 8 Alert
```

### 3.1. Detection Sequence

The expected sequence is:

`whoami.exe` -> `Get-LocalUser` -> `Get-LocalGroupMember`

Each correlation transition has a 90-second time window.

The complete sequence can therefore span up to approximately 180 seconds, provided that both transitions satisfy their respective time windows.

## 4. Individual Detection Rules

### 4.1. Rule 100100 - User Identification

**Detection:** Execution of `whoami.exe`.

| Property | Value |
|---|---|
| Rule ID | 100100 |
| Severity | 5 |
| Parent rule | 67027 |
| Windows Event ID | 4688 |
| MITRE ATT&CK | T1033 |
| Technique | System Owner/User Discovery |

The rule inspects Windows process creation events and matches the `win.eventdata.newProcessName` field against `whoami.exe`.

### 4.2. Rule 100101 - Local Account Enumeration

**Detection:** Execution of `Get-LocalUser`.

| Property | Value |
|---|---|
| Rule ID | 100101 |
| Severity | 5 |
| Parent rule | 91802 |
| Windows Event ID | 4104 |
| MITRE ATT&CK | T1087.001 |
| Technique | Account Discovery: Local Account |

The rule inspects PowerShell Script Block Logging events and searches for the `Get-LocalUser` command in the `win.eventdata.scriptBlockText` field.

### 4.3. Rule 100102 - Local Group Membership Enumeration

**Detection:** Execution of `Get-LocalGroupMember`.

| Property | Value |
|---|---|
| Rule ID | 100102 |
| Severity | 5 |
| Parent rule | 91802 |
| Windows Event ID | 4104 |
| MITRE ATT&CK | T1069.001 |
| Technique | Permission Groups Discovery: Local Groups |

The rule detects PowerShell commands used to enumerate members of local groups.

## 5. Correlation Rules

### 5.1. Rule 100104 - First Correlation Stage

This rule identifies the transition between user identification and local account enumeration.

Conditions:

- The current event must match rule `100101`.
- A previous event must have matched rule `100100`.
- The previous event must be within the 90-second correlation window.

Configuration:

| Property | Value |
|---|---|
| Rule ID | 100104 |
| Severity | 6 |
| Frequency | 2 |
| Timeframe | 90 seconds |
| Options | `no_log` |

The `no_log` option prevents this intermediate rule from generating a separate alert entry. It can still participate in the next correlation stage.

### 5.2. Rule 100105 - Final Correlation

This rule identifies the complete ordered sequence.

Conditions:

- The current event must match rule `100102`.
- A previous event must have matched rule `100104`.
- The previous event must be within the 90-second correlation window.

Configuration:

| Property | Value |
|---|---|
| Rule ID | 100105 |
| Severity | 8 |
| Frequency | 2 |
| Timeframe | 90 seconds |
| Ignore | 300 seconds |

When the conditions are satisfied, Wazuh generates a Level 8 alert.

The final alert includes the MITRE ATT&CK mappings associated with the three detection stages.

## 6. MITRE ATT&CK Mapping

| Technique ID | Technique Name | Detection |
|---|---|---|
| T1033 | System Owner/User Discovery | `whoami.exe` |
| T1087.001 | Account Discovery: Local Account | `Get-LocalUser` |
| T1069.001 | Permission Groups Discovery: Local Groups | `Get-LocalGroupMember` |

These techniques represent different aspects of local system reconnaissance.

## 7. Validation and Testing

The rules were tested using real Windows events collected by the Wazuh Agent.

### 7.1. Individual Detection Tests

Each detection was independently tested:

- `whoami.exe` generated rule `100100`.
- `Get-LocalUser` generated rule `100101`.
- `Get-LocalGroupMember` generated rule `100102`.

All three individual detections were successfully validated.

### 7.2. Negative Test

**Scenario:** Execute `Get-LocalUser` without a preceding `whoami.exe` event within the correlation window.

Expected behavior:

- Rule `100101` generates its individual detection.
- The final correlation rule `100105` does not trigger.

Observed result:

- Rule `100101` generated a Level 5 alert.
- No `100105` alert was generated.

**Result: PASSED**

### 7.3. Positive Test

**Scenario:** Execute the three discovery activities in the expected order.

Test commands:

```powershell
# Stage 1 - User identification
Start-Process -FilePath "$env:WINDIR\System32\whoami.exe" -Wait

# Stage 2 - Local account enumeration
Get-LocalUser | Select-Object Name, Enabled

# Stage 3 - Local group membership enumeration
$adminGroup = Get-LocalGroup |
    Where-Object { $_.SID.Value -match '-544$' } |
    Select-Object -First 1

Get-LocalGroupMember -Group $adminGroup.Name |
    Select-Object Name, ObjectClass, PrincipalSource
```

Observed result:

- Rule `100100` generated an alert for `whoami.exe`.
- Rule `100104` satisfied the first correlation stage.
- Rule `100105` generated the final Level 8 alert.

The first and final recorded alert timestamps were approximately 62 seconds apart.

The final alert contained the PowerShell event associated with `Get-LocalGroupMember`.

**Result: PASSED**

### 7.4. Test Summary

| Test | Expected Result | Observed Result |
|---|---|---|
| Individual process detection | Rule 100100 | Passed |
| Individual account discovery | Rule 100101 | Passed |
| Individual group discovery | Rule 100102 | Passed |
| Isolated local account enumeration | No final correlation | Passed |
| Complete ordered sequence | Rule 100105, Level 8 | Passed |

## 8. Design Decisions and Limitations

### 8.1. Ordered Detection

The implemented correlation specifically requires the following sequence:

`whoami.exe` -> `Get-LocalUser` -> `Get-LocalGroupMember`

Other execution orders are not covered by this implementation.

### 8.2. Time Windows

Each correlation transition has a 90-second window. The complete sequence is therefore limited by two consecutive temporal conditions.

### 8.3. Intermediate Rule Visibility

Rule `100104` uses `no_log`. Its absence from `alerts.json` is expected and does not mean that the intermediate correlation failed.

### 8.4. Generic Correlation Retired

An earlier rule, ID `100103`, used group-based frequency correlation.

It was removed from the active configuration after testing revealed ambiguous event attribution. The ordered correlation implemented through rules `100104` and `100105` provides more specific behavioral detection.

### 8.5. Detection Context

These activities can occur during legitimate administrative operations.

The final alert indicates a sequence consistent with local reconnaissance, not proof of malicious activity.

Additional investigation and contextual analysis are required before classifying an event as malicious.

## 9. Configuration Reference

The version-controlled XML configuration is available at:

`configurations/wazuh/custom-rules/local-discovery-rules.xml`

It contains the five active custom rules associated with this detection scenario.

## 10. Conclusion

This implementation demonstrates how individual endpoint detections can be combined into a time-based, ordered correlation rule in Wazuh.

The resulting detection moves beyond isolated command identification and provides an additional behavioral signal for investigating Windows local reconnaissance activity.
