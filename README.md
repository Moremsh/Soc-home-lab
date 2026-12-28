# My First SOC Home Lab with Wazuh

This is my first Security Operations Center (SOC) home lab. I built it to practice what a Level 1 (L1) SOC analyst does: watch alerts in a Security Information and Event Management (SIEM) tool, notice an attack, and investigate it.

I used **Wazuh 5.0** as the SIEM, an Ubuntu server as the victim, and Kali Linux as the attacker. Then I attacked my own victim machine and checked what Wazuh caught.

> Everything here was done in an isolated lab on my own virtual machines.

---

## Lab Setup

![Network diagram](images/network-diagram.png)

I ran three virtual machines in VMware Workstation on my Windows laptop. They were all connected to the same NAT network, so they could reach each other.

| Machine | OS | What it does | IP |
|---|---|---|---|
| Wazuh Server | Ubuntu Server 26.04 | Runs Wazuh (collects logs and shows alerts) | `TODO` |
| Victim-01 | Ubuntu Server `TODO` | The machine I attacked. Runs the Wazuh agent | `TODO` |
| Kali Linux | Kali `TODO` | The attacker | `TODO` |

I opened the Wazuh dashboard from my Windows browser and managed the servers over Secure Shell (SSH) from Windows Terminal.

---

## How I Built It

**1. Installed Wazuh on the server**
```bash
curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh
sudo bash ./wazuh-install-5.0.0.sh -a -id
```

**2. Connected the victim to Wazuh**
In the Wazuh dashboard I used **Deploy new agent**, ran the command it gave me on the victim, and started the agent. After a minute, Victim-01 showed as **Active**.

**3. Prepared Kali**
I just updated it. Kali already has the tools I needed (`nmap` and `ssh`).

---

## The Attack I Simulated

From Kali, I did these steps in order:

1. **Scanned the victim** to find open ports: `sudo nmap -sV -O <victim-IP>`
2. **Tried to log in over SSH** with wrong passwords several times
3. **Logged in** with the real `victim` account
4. **Created a backdoor user:** `sudo useradd -m support01`
5. **Gave it admin rights:** `sudo usermod -aG sudo support01`

---

## What Wazuh Detected

| Step | Detected? | Wazuh finding |
|---|---|---|
| Port scan | No | n/a |
| Failed SSH logins | `TODO` | `TODO` |
| Successful SSH login | `TODO` | `TODO` |
| New user created | Yes | New user account created (low) |
| Admin rights given | Yes | User added to privileged group sudo (medium) |

![Findings](images/06-timeline.png)

At first there were 48 findings, and most of them were normal system activity, like a service starting and stopping. I filtered them out with this search:
```
NOT wazuh.rule.level: informational
```
After that, only the attack was left.

My full investigation is in **[incident-report.md](incident-report.md)**.

---

## Problems I Ran Into

- **VMware wouldn't start the Ubuntu VM.** I had downloaded the ARM version of Ubuntu by mistake. I downloaded the amd64 version and it worked.
- **The Kali installer failed.** `TODO: what you did to fix it`
- **The Wazuh install script was "not found".** I typed `curl -s0` (zero) instead of `curl -sO` (capital O), so the script never got saved.
- **I couldn't copy and paste in the VMware window.** I switched to SSH from Windows Terminal, which made everything easier.

---

## What I Learned

- Wazuh didn't detect the port scan, because a scan doesn't leave anything in the victim's logs. To catch it, I'd need a network tool like Suricata.
- Creating a user was only rated "low". It only looked serious once I connected it with the login and the sudo change. Connecting events like this is a big part of an analyst's job.
- Most alerts are noise. Filtering them out is the first thing to do.
- Wazuh 5.0 is quite different from 4.x, so a lot of older tutorials didn't match what I saw.

---

## What I Want to Try Next

- Add Suricata so port scans are detected
- Add a Windows machine with Sysmon
- Make Wazuh block the attacker's IP automatically
