# Setup Guide: Building a NIDS Lab with Snort 3

This guide walks through every step to replicate this Network Intrusion Detection System lab from scratch, including the issues you're likely to hit and how to fix them.

## Prerequisites

- VirtualBox installed on your host machine
- A Kali Linux VM (this will host Snort and act as the attacker)
- A second VM to act as the victim (Windows 10/Server used here, but any OS works)

---

## 1. Network Setup

Snort needs to Ssee traffic between the attacker and victim, so all VMs must share a network that isn't NAT (NAT isolates each VM and only allows outbound internet access).

### Configure VirtualBox networking

For **each VM** (attacker, IDS sensor, victim):

1. Shut the VM down
2. Go to **Settings → Network**
3. Set **Adapter 1** to **Host-only Adapter** (default name: `vboxnet0`)
4. Start the VM

> If your Snort VM also needs internet access (e.g. to install packages or push to GitHub later), add a **second adapter** set to **NAT**. Keep Adapter 1 on Host-only for the lab traffic.

### Assign static IPs

VirtualBox's Host-only network has no DHCP server by default, so assign IPs manually.

On Kali (attacker/IDS machine):
```bash
sudo ip addr add 192.168.56.102/24 dev eth0
sudo ip link set eth0 up
```

On Windows victim:
1. Open **Network Connections** (`ncpa.cpl`)
2. Right-click the relevant adapter → Properties
3. Select **IPv4** → Properties
4. Set a static IP manually, e.g.:
   - IP address: `192.168.56.101`
   - Subnet mask: `255.255.255.0`
   - Leave gateway blank

### Verify connectivity

From Kali:
```bash
ping 192.168.56.101
```
You should see 0% packet loss. If not, double check both VMs are on the **same** Host-only network name in VirtualBox settings — this is the most common point of failure.

---

## 2. Install Snort

```bash
sudo apt update
sudo apt install snort -y
```

Verify the install:
```bash
snort -V
```

> **Note on Snort versions:** Newer Kali releases ship **Snort 3**, which uses a Lua-based config (`/etc/snort/snort.lua`) instead of the older `snort.conf` text format used by Snort 2. Commands and rule syntax differ slightly — this guide uses Snort 3 syntax throughout.

---

## 3. Write Custom Detection Rules

Edit the local rules file:
```bash
sudo nano /etc/snort/rules/local.rules
```

Add the following (Snort 3 syntax — note the spaced parentheses):

```
alert icmp any any -> $HOME_NET any ( msg:"ICMP Ping Detected"; sid:1000001; rev:1; )
alert tcp any any -> $HOME_NET 22 ( msg:"SSH Connection Attempt"; sid:1000002; rev:1; )
alert tcp any any -> $HOME_NET any ( flags:S; msg:"Possible Nmap SYN Scan"; sid:1000003; rev:1; detection_filter:track by_src, count 20, seconds 60; )
```

Save and exit (`Ctrl+O`, Enter, `Ctrl+X`).

---

## 4. Run Snort with Custom Rules

```bash
sudo snort -i eth0 -c /etc/snort/snort.lua -R /etc/snort/rules/local.rules -A alert_fast -q -l /var/log/snort
```

- `-i eth0` — interface to monitor
- `-c` — main Snort 3 config file
- `-R` — your custom rules file
- `-A alert_fast` — print alerts to console in real time
- `-q` — quiet mode (suppress startup banner)
- `-l` — also save alerts to a log file

Leave this running in its own terminal/tab.

---

## 5. Simulate Attacks

In a **second terminal** (or from the attacker VM), trigger each rule:

**ICMP rule:**
```bash
ping -c 5 192.168.56.101
```

**SSH rule:**
```bash
ssh kali@192.168.56.101
```
(Connection will likely fail since the victim isn't running SSH — that's fine, the SYN packet alone triggers the alert.)

**Nmap SYN scan rule:**
```bash
sudo apt install nmap -y    # if not already installed
sudo nmap -sS 192.168.56.101
```

Watch the Snort terminal — alerts should print live as each attack runs.

---

## 6. Review Logged Alerts

```bash
sudo cat /var/log/snort/alert
```

Or check the log directory structure:
```bash
ls -la /var/log/snort/
```

---

## Troubleshooting Notes

| Issue | Cause | Fix |
|---|---|---|
| `dhclient: command not found` | Removed in newer Kali versions | Use `ip addr add` for static IPs instead |
| No IP on `eth0` after enabling Host-only | VirtualBox Host-only has no DHCP server | Assign static IPs manually on all VMs |
| `snort -v` shows no live packet output | Snort 3 doesn't print per-packet detail like Snort 2 did with `-v` | Use `-A alert_fast` with loaded rules instead — check the summary stats on exit to confirm packets were captured |
| `Temporary failure resolving 'http.kali.org'` | No internet — VM is on isolated Host-only network | Add a second NAT adapter for internet access, keep Host-only for lab traffic |
| Alerts not firing despite traffic flowing | Rules file wasn't loaded into the running Snort process | Always include `-R /etc/snort/rules/local.rules` (or reference it inside `snort.lua`) when launching |

---

## Recording Evidence

To capture proof of detection for reporting purposes:

- **Kali (GNOME):** `Ctrl+Shift+Alt+R` to start/stop screen recording (saves to `~/Videos`)
- **Windows host:** `Win+Shift+S` for screenshots, or `Win+Alt+R` for screen recording via Game Bar
- Best practice: capture both the attack command and the resulting alert in the same frame by arranging VM windows side-by-side and recording the host desktop, rather than recording inside each VM separately.
