# Network Intrusion Detection System (NIDS) using Snort

A hands-on lab project built during my Cyber Security internship at **Rhombix Technologies**, demonstrating how to set up, configure, and validate a Network Intrusion Detection System using **Snort 3** in a multi-VM environment.

## Overview

This project simulates a real-world network monitoring scenario using three virtual machines:

| Role | OS | Purpose |
|---|---|---|
| Attacker | Kali Linux | Launches simulated attacks (ICMP, SSH, Nmap scans) |
| IDS Sensor | Kali Linux | Runs Snort 3 to monitor and alert on traffic |
| Victim | Windows 10 / Server | Target of simulated attacks |

All three machines were connected on an isolated VirtualBox network so that Snort could monitor inter-VM traffic without interference from the host or internet.

## What This Demonstrates

- Configuring isolated lab networks in VirtualBox (Host-only networking)
- Installing and configuring **Snort 3** (Lua-based config, different from legacy Snort 2)
- Writing custom Snort detection rules from scratch
- Simulating real attack patterns (ping sweeps, SSH connection attempts, Nmap SYN scans)
- Validating detection in real time and reading alert output
- Troubleshooting common networking and tooling issues in a lab environment

## Detection Rules

Three custom rules were written and tested (full file in [`rules/local.rules`](./rules/local.rules)):

| Rule | Detects | SID |
|---|---|---|
| ICMP Ping Detected | Any ICMP traffic to the protected network | 1000001 |
| SSH Connection Attempt | TCP SYN to port 22 | 1000002 |
| Possible Nmap SYN Scan | 20+ SYN packets from one source within 60 seconds | 1000003 |

## Results

All three rules were validated against live simulated attacks:

- **ICMP rule** — fired on every ping packet in both directions (request + reply)
- **SSH rule** — fired immediately on SYN to port 22
- **Nmap SYN scan rule** — fired on every single port probed during a full `nmap -sS` scan (1000+ alerts logged)

See [`screenshots/`](./screenshots/) for evidence of each rule firing against the corresponding attack.

## Repo Structure

```
nids-snort-project/
├── README.md              ← this file
├── SETUP_GUIDE.md          ← full step-by-step instructions to replicate this lab
├── rules/
│   └── local.rules         ← custom Snort detection rules
└── screenshots/            ← evidence of rules firing during simulated attacks
```

## Tools Used

- VirtualBox
- Kali Linux
- Windows 10
- Snort 3.12.2.0
- Nmap

## Author

Maaz Ali — B.Sc. Cyber Security, KIET Karachi
Cyber Security Intern, Rhombix Technologies
[LinkedIn](https://linkedin.com/in/maaz-ali-4b81062b3) | [GitHub](https://github.com/maaaz32)
