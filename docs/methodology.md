# Methodology

## Framework

I follow the incident handling lifecycle from **NIST SP 800-61**:

```mermaid
flowchart LR
    P["Preparation"] --> D["Detection &<br/>Analysis"]
    D --> C["Containment, Eradication<br/>& Recovery"]
    C --> L["Post-Incident<br/>Activity"]
    L -. "lessons feed back" .-> P
    C -. "new evidence" .-> D
```

Revision 2 of SP 800-61 is where this four-phase lifecycle comes from. Revision 3 (2025) reorganises the guidance around the NIST Cybersecurity Framework 2.0 functions (Govern, Identify, Protect, Detect, Respond, Recover). The four phases are still the clearest way to structure a single investigation, so my reports use them, and the lessons-learned section notes which CSF function each improvement belongs to.

## Rules I follow in every case

**Time.** Every timestamp is in **UTC** and every source is converted to it. Mixing time zones is one of the easiest ways to get a timeline wrong.

**Evidence handling.**
- Export the original evidence (alert JSON, log extract, pcap) first, before doing anything else.
- Record a SHA-256 hash of each file at collection time: `sha256sum file` on Linux, `Get-FileHash file` in PowerShell.
- Work on copies. If an original's hash changes, it can't be trusted as evidence.
- Record who collected what, when, and from where.

**Facts vs. conclusions.** Findings separate what the evidence shows ("4625 logged 37 times from 10.10.10.50 between 14:02 and 14:04 UTC") from what I conclude ("this was an automated password-guessing attack"). Where something is a guess, I say so.

**Scope honestly.** If I couldn't confirm something, the report says "not determined" and explains why.

## Severity scale

| Level | Meaning | Example |
|---|---|---|
| Low | Suspicious activity, no sign of success | Failed brute force, blocked port scan |
| Medium | An attacker action succeeded but stayed contained | Successful login with no follow-on activity |
| High | Confirmed compromise of a host or account | Attacker running commands, persistence installed |
| Critical | Spread across hosts, data accessed, or business impact | Lateral movement to the finance segment |

## Simulation disclosure

Every case starts with a box stating what I simulated, from which VM, with which tool, and when. That keeps the "attacker's" view, which I knew in advance, separate from the analyst's work, which used only the evidence.
