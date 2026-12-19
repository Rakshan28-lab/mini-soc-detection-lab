Mini SOC Lab — Incident Report 001

1. Incident Overview

Incident Name: Suspicious PowerShell Execution

Detection Source: Splunk Enterprise

Log Source: Windows Sysmon

Event ID: 1 — Process Creation

Severity: Medium

Status: Investigating

2. Detection Details

The SIEM detected PowerShell execution containing potentially suspicious command-line indicators, including hidden execution and no-profile options.

3. Observed Activity

Executable: powershell.exe

User: DESKTOP-3DC1KGO\raksh

Command-line indicators: -NoProfile, -WindowStyle Hidden

Test activity: Harmless SOC Lab Detection Test

4. Investigation

The activity was generated intentionally to validate the detection rule.

The command executed a harmless Write-Output statement. No evidence of malicious activity was established from this test.

5. MITRE ATT&CK Mapping

Tactic: Execution

Technique: T1059.001 — PowerShell

6. Response

Reviewed the process creation event.

Identified the user and parent process.

Confirmed the activity was part of authorized lab testing.

No containment action required.

7. Conclusion

The detection successfully identified suspicious PowerShell execution indicators. The lab demonstrates how Sysmon telemetry and Splunk SPL can support SOC investigations.

Final Classification: Benign — Authorized Lab Activity
