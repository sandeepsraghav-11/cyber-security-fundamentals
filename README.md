# Cybersecurity Fundamentals: 30-Day Home Lab Roadmap

A 30-day, hands-on path through cybersecurity fundamentals, built in my own isolated home lab. Each day has a short write-up, evidence (screenshots, captures, scripts) and a defence note. The goal is to build the skills for a SOC analyst role, followed by VAPT.

## Lab setup

| Machine | Role | OS |
|---|---|---|
| Laptop 1 (host) | Hosts the virtual machines | Windows |
| Kali VM | Attacker and analysis machine | Kali Linux |
| Windows VM | Target and log source | Windows 10/11 |
| Laptop 2 | Target and defender box (SSH, Apache, FTP, Docker) | Ubuntu 24.04 |

- Both laptops connect to a router used as a switch, with nothing plugged into the WAN port.
- Subnet: `192.168.50.0/24` (private, lab only).
- All testing happens on machines I own. Nothing is aimed at public or third-party systems.

A network diagram will be added after Day 1.

## Daily structure

Each day has about 10 hours of work:

1. **Story:** a short cybersecurity history story and summary
2. **Learn:** videos, reading and notes
3. **Lab:** build, break and fix on the home lab
4. **Interview questions:** 30 minutes on SOC and VAPT interview practice
5. **Write-up:** a README for the day, pushed to this repo

## Progress

| Week | Days | Focus | Status |
|---|---|---|---|
| 1 | 1-7 | IT, Linux, Windows and networking foundations | In progress |
| 2 | 8-14 | Security concepts, cryptography, web security, Python | Not started |
| 3 | 15-21 | Recon, firewalls, IDS, exploitation, attack and defend | Not started |
| 4 | 22-30 | Logging, malware, phishing, cloud, GRC, forensics, capstone | Not started |

## Mini projects

| # | Project | Day | Status |
|---|---|---|---|
| 1 | Lab network diagram | 1 | Planned |
| 2 | Packet analysis report: clear-text vs encrypted protocols | 7 | Planned |
| 3 | Python TCP port scanner | 14 | Planned |
| 4 | Vulnerability assessment report | 17 | Planned |
| 5 | Attack and defend exercise (before/after report) | 21 | Planned |
| 6 | Suricata detection of Nmap and SSH brute force | 21 | Planned |
| 7 | Phishing analysis report with IOCs | 24 | Planned |
| 8 | Capstone: secure the home lab and prove it | 29-30 | Planned |

## Skills (updated weekly)

| Area | Tools and topics |
|---|---|
| Networking | OSI, TCP/IP, subnetting, Wireshark, TShark |
| Systems | Linux, Windows, PowerShell, Active Directory basics |
| Security | CIA, MITRE ATT&CK, cryptography, hardening |
| Offensive | Nmap, Burp Suite, Metasploit, Hydra |
| Defensive | Suricata, Wazuh, Sysmon, log analysis |
| Scripting | Bash, Python |
| Reporting | Vulnerability reports, IOC lists, incident response plans |

## Repository layout

```
cyber-security-fundamentals/
├── README.md
├── day-01-lab-setup/
│   ├── README.md
│   ├── evidence/
│   └── scripts/
├── ...
└── projects/
    └── mp3-port-scanner/
```

## Ethics and safety

- All work is done in an isolated lab on systems I own.
- No passwords, personal data or real public IP addresses are published here.
- The content is for learning and defence.

## Contact

Add your LinkedIn link here.
