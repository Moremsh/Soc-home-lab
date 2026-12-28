# Incident Report: Backdoor Admin Account Created on Victim-01

**Date:** 24 December 2026
**Analyst:** `TODO: your name`
**Machine affected:** Victim-01
**Severity:** High
**Verdict:** True Positive (this was my own simulated attack)

---

## What Happened

Wazuh showed that a new user called `support01` was created on Victim-01, and two minutes later it was added to the **sudo** (admin) group. Both actions were done from the `victim` account.

When I looked further back, I found that someone had logged in to the `victim` account over Secure Shell (SSH) from `TODO: Kali IP`, after several failed login attempts.

So an attacker got into the machine with a real account and then created a hidden admin account to keep access.

---

## Timeline

Times are from the Wazuh dashboard (UTC+3).

| Time | What happened |
|---|---|
| `TODO` | Port scan from `TODO: Kali IP` (Wazuh did not detect this) |
| `TODO` | Failed SSH login attempts |
| `TODO` | Successful SSH login as `victim` |
| 18:20:59 | New user account created: `support01` (low) |
| 18:21:29 | Sudo command run by `victim` (low) |
| 18:22:59 | Sudo command run by `victim` (low) |
| 18:22:59 | `support01` added to the sudo group (medium) |

---

## Indicators of Compromise (IOCs)

- **Attacker IP:** `TODO`
- **Account used by the attacker:** `victim`
- **Backdoor account:** `support01`

---

## MITRE ATT&CK

| What the attacker did | Technique |
|---|---|
| Scanned for open ports | T1046 Network Service Discovery |
| Guessed passwords | T1110 Brute Force |
| Logged in with a real account | T1078 Valid Accounts |
| Created a new user | T1136 Create Account |
| Added the user to the sudo group | T1098 Account Manipulation |

---

## How I Investigated

1. There were 48 findings, so first I filtered out the informational ones (normal system activity).
2. The finding that stood out was **"User added to privileged group sudo"**, because it was the only medium one.
3. I looked at the findings just before it and saw the new user was created two minutes earlier, using the same account.
4. Then I searched for SSH activity to find out how the attacker got in, and found the login from `TODO: Kali IP`.

---

## What Should Be Done

- Lock and delete the `support01` account
- Change the password for `victim`
- Block the attacker's IP
- Check for other backdoors (SSH keys, cron jobs)
- Turn off SSH password login and use SSH keys instead
- Escalate to Level 2 (L2) to confirm nothing else was changed

---

## What Could Be Better

- Wazuh didn't detect the port scan. Adding Suricata would fix this.
- Creating a new user was only rated "low". A rule that raises the alert level when a new user gets sudo right after being created would help catch this faster.

---

## Screenshots

- `images/02-failed-ssh.png`: failed SSH logins
- `images/03-ssh-success.png`: successful login
- `images/04-new-user.png`: new user created
- `images/05-sudo-group.png`: user added to the sudo group
- `images/06-timeline.png`: all the findings in order
