# Incident Report: Backdoor Admin Account Created on Victim-01

**Date:** 24 December 2026
**Machine affected:** Victim-01
**Severity:** High
**Verdict:** True Positive (this was my own simulated attack)

---

## What Happened

Wazuh showed that a new user called `support01` was created on Victim-01, and two minutes later it was added to the **sudo** (admin) group. Both actions were done from the `victim` account.

Before this, the attacker had scanned the machine from Kali Linux and logged in to the `victim` account over Secure Shell (SSH) after a few wrong password attempts.

So the attacker got into the machine with a real account and then created a hidden admin account to keep access.

---

## Timeline

Times are from the Wazuh dashboard (UTC+3).

| Time | What happened |
|---|---|
| 18:20:59 | New user account created: `support01` (low) |
| 18:21:29 | Sudo command run by `victim` (low) |
| 18:22:59 | Sudo command run by `victim` (low) |
| 18:22:59 | `support01` added to the sudo group (medium) |

---

## Indicators of Compromise (IOCs)

- **Attacker machine:** Kali Linux (in the lab network)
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
4. That told me someone with access to the `victim` account was setting up a way to come back later as an admin.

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

- `images/04-new-user.png`: new user created
- `images/05-sudo-group.png`: user added to the sudo group
- `images/06-timeline.png`: all the findings in order
