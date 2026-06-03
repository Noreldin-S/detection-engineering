# Detection Engineering

Methodology notes and example [Sigma](https://github.com/SigmaHQ/sigma) detection rules I maintain while building **[Sablewatch](https://sablewatch.com)** — an autonomous Managed Detection & Response (MDR) platform — and sharpening my detection-engineering practice.

> [!NOTE]
> These are **reference / learning detections** written against common, well-understood attacker techniques and mapped to [MITRE ATT&CK](https://attack.mitre.org/). They are vendor-neutral Sigma rules meant to be readable and explainable — not production rules from Sablewatch.

## Approach

Good detections are precise, explainable, and tied to real adversary behavior — not noisy keyword alerts. Every rule here aims to:

- target a **specific ATT&CK technique**,
- keep logic **tight** to minimize false positives,
- **document** the data source it needs and how to tune it.

## Rules

| Rule | Technique | Tactic | Data source |
|------|-----------|--------|-------------|
| [Excessive failed logins](rules/credential-access/excessive-failed-logins.yml) | [T1110](https://attack.mitre.org/techniques/T1110/) — Brute Force | Credential Access | Windows Security |
| [Security event log cleared](rules/defense-evasion/windows-security-log-cleared.yml) | [T1070.001](https://attack.mitre.org/techniques/T1070/001/) — Clear Windows Event Logs | Defense Evasion | Windows Security |
| [Encoded PowerShell command](rules/execution/powershell-encoded-command.yml) | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) — PowerShell | Execution | Process Creation |
| [User added to admin group](rules/persistence/user-added-to-admin-group.yml) | [T1098](https://attack.mitre.org/techniques/T1098/) — Account Manipulation | Persistence | Windows Security |

## Detection lifecycle

1. **Hypothesis** — pick an ATT&CK technique and the telemetry that would reveal it.
2. **Logic** — write the narrowest rule that still catches the behavior.
3. **Test** — validate against benign *and* malicious samples; tune to cut false positives.
4. **Document** — record the data source, assumptions, and known gaps.
5. **Maintain** — revisit as the environment and the technique evolve.

## Validate

These are standard Sigma — lint or convert them with [sigma-cli](https://github.com/SigmaHQ/sigma-cli):

```bash
pip install sigma-cli
sigma check rules/
```

---

Maintained by **Noreldin Saad** · Founder & Security Engineer, [Sablewatch](https://sablewatch.com) · [LinkedIn](https://www.linkedin.com/in/noreldin-saad-835930108/)
