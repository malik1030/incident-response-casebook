# Incident Response Casebook

Investigations I've written up from start to finish, the way a SOC analyst would hand them to a team lead: from the first alert through to lessons learned.

> **Every case here is a simulation.** I ran the "attack" myself against my own lab VMs, then investigated it using only the evidence the tools collected. No real organisation, person or incident is involved. Each case says at the top exactly what was simulated and how.

Why simulate instead of just describing? Writing a report from evidence I actually collected (alerts, logs, packets) forces me to do the real work: finding the first sign, building the timeline, deciding what to contain. Making the results up would skip all of that.

> **Status: Phase 1, structure.** The method, report template and case list are ready. Cases are written in Phase 4, once the SOC and network labs are producing real alerts.

## Planned cases

| ID | Scenario | Main evidence | ATT&CK | Status |
|---|---|---|---|---|
| IR-001 | SSH brute force against a Linux server, ending in a successful login | sshd logs, Wazuh alerts, Suricata | T1110.001, T1078 | Planned |
| IR-002 | Encoded PowerShell launched on a Windows workstation | Sysmon 1, PowerShell 4104 | T1059.001, T1027 | Planned |
| IR-003 | New local administrator account created | Windows 4720, 4732 | T1136.001, T1098 | Planned |
| IR-004 | Workstation beaconing to an unusual external host | Sysmon 3/22, DNS logs, Suricata | T1071, T1571 | Planned |
| IR-005 | Internal port scan from a compromised staff laptop | Suricata, pfSense blocked-traffic logs | T1046 | Planned |

## How each case is structured

Every case follows [the template](templates/incident-report-template.md):

1. Incident overview
2. Initial alert
3. Evidence collection
4. Investigation steps
5. Timeline
6. Findings
7. MITRE ATT&CK mapping
8. Containment
9. Eradication
10. Recovery
11. Lessons learned

The method behind it is in [docs/methodology.md](docs/methodology.md).

## Related repositories

- [soc-analyst-homelab](https://github.com/malik1030/soc-analyst-homelab): where the endpoint alerts come from
- [network-security-monitoring-lab](https://github.com/malik1030/network-security-monitoring-lab): where the network evidence comes from
