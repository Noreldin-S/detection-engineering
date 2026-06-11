# Detection Engineering

[![Validate Sigma Rules](https://github.com/Noreldin-S/detection-engineering/actions/workflows/sigma-lint.yml/badge.svg)](https://github.com/Noreldin-S/detection-engineering/actions/workflows/sigma-lint.yml)

Methodology notes and example [Sigma](https://github.com/SigmaHQ/sigma) detection rules I maintain while building **[Sablewatch](https://sablewatch.com)** — an autonomous Managed Detection & Response (MDR) platform — and sharpening my detection-engineering practice.

> [!NOTE]
> These are **reference / learning detections** written against common, well-understood attacker techniques and mapped to [MITRE ATT&CK](https://attack.mitre.org/). They are vendor-neutral Sigma rules meant to be readable and explainable — not production rules from Sablewatch.

## Approach

Good detections are precise, explainable, and tied to real adversary behavior — not noisy keyword alerts. Every rule here aims to:

- target a **specific ATT&CK technique**,
- keep logic **tight** to minimize false positives,
- **document** the data source it needs and how to tune it.

## Rules

Ten rules across seven ATT&CK tactics — full matrix in **[ATTACK-COVERAGE.md](ATTACK-COVERAGE.md)**.

| Rule | Technique | Tactic |
|------|-----------|--------|
| [Excessive failed logins](rules/credential-access/excessive-failed-logins.yml) | [T1110](https://attack.mitre.org/techniques/T1110/) — Brute Force | Credential Access |
| [LSASS memory access](rules/credential-access/lsass-memory-access.yml) | [T1003.001](https://attack.mitre.org/techniques/T1003/001/) — LSASS Memory | Credential Access |
| [Kerberoasting](rules/credential-access/kerberoasting.yml) | [T1558.003](https://attack.mitre.org/techniques/T1558/003/) — Kerberoasting | Credential Access |
| [Active Directory recon](rules/discovery/active-directory-recon.yml) | [T1087.002](https://attack.mitre.org/techniques/T1087/002/) — Account Discovery | Discovery |
| [Encoded PowerShell command](rules/execution/powershell-encoded-command.yml) | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) — PowerShell | Execution |
| [Disable Windows Defender](rules/defense-evasion/disable-windows-defender.yml) | [T1562.001](https://attack.mitre.org/techniques/T1562/001/) — Impair Defenses | Defense Evasion |
| [Security event log cleared](rules/defense-evasion/windows-security-log-cleared.yml) | [T1070.001](https://attack.mitre.org/techniques/T1070/001/) — Clear Windows Event Logs | Defense Evasion |
| [User added to admin group](rules/persistence/user-added-to-admin-group.yml) | [T1098](https://attack.mitre.org/techniques/T1098/) — Account Manipulation | Persistence |
| [Scheduled task created](rules/persistence/scheduled-task-created.yml) | [T1053.005](https://attack.mitre.org/techniques/T1053/005/) — Scheduled Task | Persistence |
| [Suspicious service installed](rules/lateral-movement/suspicious-service-installed.yml) | [T1543.003](https://attack.mitre.org/techniques/T1543/003/) — Create/Modify Service | Lateral Movement |

## Detection lifecycle

1. **Hypothesis** — pick an ATT&CK technique and the telemetry that would reveal it.
2. **Logic** — write the narrowest rule that still catches the behavior.
3. **Test** — validate against benign *and* malicious samples; tune to cut false positives.
4. **Document** — record the data source, assumptions, and known gaps.
5. **Maintain** — revisit as the environment and the technique evolve.

## Validate

Every rule is linted in CI with [sigma-cli](https://github.com/SigmaHQ/sigma-cli) (`sigma check`). Run it yourself:

```bash
pip install sigma-cli
sigma check rules/

# convert a rule to your SIEM (e.g. Splunk):
sigma plugin install splunk
sigma convert -t splunk -p splunk_windows rules/execution/powershell-encoded-command.yml
```

---

Maintained by **Noreldin Saad** · Founder & Security Engineer, [Sablewatch](https://sablewatch.com) · [LinkedIn](https://www.linkedin.com/in/noreldin-saad-835930108/)
