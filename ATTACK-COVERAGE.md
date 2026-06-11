# MITRE ATT&CK Coverage

Detection coverage in this repo, organized by [ATT&CK](https://attack.mitre.org/) tactic. Each rule targets a specific technique and documents the telemetry it needs.

| Tactic | Technique | Rule | Data source |
|--------|-----------|------|-------------|
| Execution | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) — PowerShell | [Encoded PowerShell command](rules/execution/powershell-encoded-command.yml) | Process creation |
| Persistence | [T1098](https://attack.mitre.org/techniques/T1098/) — Account Manipulation | [User added to admin group](rules/persistence/user-added-to-admin-group.yml) | Windows Security |
| Persistence | [T1053.005](https://attack.mitre.org/techniques/T1053/005/) — Scheduled Task | [Scheduled task created](rules/persistence/scheduled-task-created.yml) | Process creation |
| Privilege Escalation | [T1098](https://attack.mitre.org/techniques/T1098/) — Account Manipulation | [User added to admin group](rules/persistence/user-added-to-admin-group.yml) | Windows Security |
| Defense Evasion | [T1562.001](https://attack.mitre.org/techniques/T1562/001/) — Impair Defenses | [Disable Windows Defender](rules/defense-evasion/disable-windows-defender.yml) | Process creation |
| Defense Evasion | [T1070.001](https://attack.mitre.org/techniques/T1070/001/) — Clear Windows Event Logs | [Security log cleared](rules/defense-evasion/windows-security-log-cleared.yml) | Windows Security |
| Credential Access | [T1110](https://attack.mitre.org/techniques/T1110/) — Brute Force | [Excessive failed logins](rules/credential-access/excessive-failed-logins.yml) | Windows Security |
| Credential Access | [T1003.001](https://attack.mitre.org/techniques/T1003/001/) — LSASS Memory | [LSASS memory access](rules/credential-access/lsass-memory-access.yml) | Sysmon (Event ID 10) |
| Credential Access | [T1558.003](https://attack.mitre.org/techniques/T1558/003/) — Kerberoasting | [Kerberoasting](rules/credential-access/kerberoasting.yml) | Windows Security (Event ID 4769) |
| Discovery | [T1087.002](https://attack.mitre.org/techniques/T1087/002/) — Account Discovery · [T1482](https://attack.mitre.org/techniques/T1482/) — Domain Trust Discovery | [Active Directory recon](rules/discovery/active-directory-recon.yml) | Process creation |
| Lateral Movement | [T1021.002](https://attack.mitre.org/techniques/T1021/002/) — SMB/Admin Shares · [T1543.003](https://attack.mitre.org/techniques/T1543/003/) — Windows Service | [Suspicious service installed](rules/lateral-movement/suspicious-service-installed.yml) | Windows System (Event ID 7045) |

## Coverage summary

| Tactic | Rules |
|--------|:-----:|
| Execution | 1 |
| Persistence | 2 |
| Privilege Escalation | 1 |
| Defense Evasion | 2 |
| Credential Access | 3 |
| Discovery | 1 |
| Lateral Movement | 1 |

**Not yet covered:** Initial Access, Collection, Command & Control, Exfiltration, Impact. These are the next areas to build out — starting with Initial Access (valid-account / phishing signals) and Command & Control (beaconing patterns).
