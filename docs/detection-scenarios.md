# Detection Scenarios

This document provides an overview of the detection scenarios implemented in the Home SOC Lab.

Each scenario focuses on identifying specific security-relevant activities, validating detection rules, and documenting the results through controlled tests.

## Implemented Scenarios

### 1. Windows Local Discovery Detection and Correlation

**Status:** Implemented and tested

**Platform:** Windows 11 Home

**SIEM:** Wazuh 4.14.11

**Description:**

This scenario detects a sequence of Windows local discovery activities that may indicate reconnaissance performed on a compromised endpoint.

The implementation combines individual detection rules with time-based correlation to identify an ordered sequence of activities.

**Detection Sequence:**

1. `whoami.exe` - Current user identification.
2. `Get-LocalUser` - Local account enumeration.
3. `Get-LocalGroupMember` - Local group membership enumeration.

**Custom Rules:**

| Rule ID | Detection | Level |
|---|---|---|
| 100100 | Process creation: `whoami.exe` | 5 |
| 100101 | Local account enumeration | 5 |
| 100102 | Local group membership enumeration | 5 |
| 100104 | First correlation stage | 6 |
| 100105 | Final ordered correlation | 8 |

**MITRE ATT&CK Coverage:**

| Technique ID | Technique |
|---|---|
| T1033 | System Owner/User Discovery |
| T1087.001 | Account Discovery: Local Account |
| T1069.001 | Permission Groups Discovery: Local Groups |

**Validation:**

- Individual detection rules successfully tested.
- Negative test: isolated local account enumeration did not trigger the final correlation.
- Positive test: the complete ordered sequence generated a Level 8 alert.

**Documentation and Evidence:**

- [Detailed technical documentation](detections/local-discovery-correlation.md)
- [Custom Wazuh rules](../configurations/wazuh/custom-rules/local-discovery-rules.xml)
- [Positive test report](../evidence/test-results/local-discovery/positive-test/detection-sequence.md)
- [Negative test report](../evidence/test-results/local-discovery/negative-test/expected-behavior.md)
- [Positive Dashboard evidence](../evidence/dashboard/local-discovery/positive-correlation-100105.png)
- [Negative Dashboard evidence](../evidence/dashboard/local-discovery/negative-isolated-get-localuser.png)

**Detection Scope and Limitations:**

The correlation requires the specific execution order defined in the rules. Each transition uses a 90-second correlation window.

The detection is a behavioral signal and does not independently establish malicious activity.

---

## Planned Scenarios

Additional detection scenarios will be documented here as they are implemented and validated.
