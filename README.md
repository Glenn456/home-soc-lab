# Home SOC Lab

Build a working security operations capability on hardware you already own, then use it to write and test real detections.

The gap between reading about SIEM and running one is enormous. This closes it for the cost of a spare machine.

---

## What you end up with

- **Wazuh** collecting and correlating from every host
- **Sysmon** giving real endpoint telemetry on Windows
- **Zeek** producing structured network logs including DNS
- Two victim machines you can safely attack
- Detections you wrote yourself, tested against attacks you ran yourself

---

## Hardware

Minimum viable: one machine with 16GB RAM and 250GB disk. It will be slow and it will work.

Comfortable: 32GB RAM, SSD, and a second NIC for span traffic.

Everything runs as VMs. No dedicated hardware required.

---

## Build order

The order matters. Most people install the SIEM first and then have nothing to send it.

**1. Network.** Isolated host-only network so nothing you detonate reaches your real LAN. This is not optional.

**2. Wazuh manager.** Single-node install on Ubuntu Server. Roughly 15 minutes.

**3. Windows victim + Sysmon.** Install with a well-tuned config; the SwiftOnSecurity baseline is the standard starting point. Point the Wazuh agent at your manager.

**4. Linux victim.** Wazuh agent, auditd rules for command execution.

**5. Zeek.** On the network segment, so you get DNS, connection and file logs. DNS is the highest-value log source most people never collect.

**6. Attack.** Atomic Red Team gives you individual technique executions mapped to MITRE ATT&CK. Run one, watch what appears in your logs, write a rule for it.

---

## The part that actually teaches you

Running the install is the easy half. The value is in this loop:

1. Pick a MITRE technique
2. Execute it with Atomic Red Team
3. Find it in your logs, by hand
4. Write a detection rule
5. Execute it again and confirm the rule fires
6. Execute something benign that looks similar and see whether you get a false positive
7. Tune

Do that twenty times and you understand detection engineering in a way no course delivers.

---

## Suggested first ten techniques

| Technique | Why start here |
|---|---|
| T1110 Brute force | Noisy, easy to detect, builds confidence |
| T1059.001 PowerShell | Teaches you command line auditing matters |
| T1053.005 Scheduled task | Persistence, clean signal |
| T1003.001 LSASS dump | The one every SOC must catch |
| T1490 Shadow copy deletion | Highest fidelity rule you will ever write |
| T1071.004 DNS C2 | Teaches you why DNS logging matters |
| T1136.001 Create account | Persistence and insider overlap |
| T1021.001 RDP | Lateral movement |
| T1562.001 Disable tools | Precursor to everything else |
| T1567.002 Exfil to cloud | Teaches you outbound monitoring |

---

## License

MIT. Maintained by [Ongalo Glenn](https://glenn456.github.io) — security analyst, Nairobi.
