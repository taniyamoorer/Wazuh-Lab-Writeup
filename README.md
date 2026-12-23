# Wazuh SIEM Lab: Detecting SSH Brute Force and Privilege Escalation

A home lab where I set up Wazuh in Hyper-V, connected a Windows 11 endpoint, and ran two attacks against it to see what the SIEM would catch.

## Lab setup

- **Hyper-V host:** Windows 11 laptop, 32 GB RAM
- **Wazuh server:** Ubuntu 22.04 VM, Wazuh 4.x (all-in-one install: indexer, server, dashboard)
- **Endpoint:** Windows 11 laptop with the Wazuh agent installed
- **Network:** both machines on Ethernet, same local network

The Wazuh server ran at `192.168.1.156`. The endpoint (`Laptop`, agent ID 001) was at `192.168.1.112`.

## Attack 1: SSH failed logins

**What I did:** Installed the OpenSSH Server on the Windows endpoint, then tried to SSH into it from my other laptop with a username that doesn't exist (`NOUSER`), entering a wrong password several times.

**What Wazuh caught:** Windows event ID **4625** (failed logon) on the Security channel.

Key fields from the alert:

| Field | Value |
|---|---|
| Event ID | 4625 |
| Logon type | 8 (NetworkCleartext, used by SSH) |
| Process | `C:\Windows\System32\OpenSSH\sshd.exe` |
| Target username | NOUSER |
| Failure reason | %%2313 (bad username or password) |
| Status | 0xc000006d |
| Sub status | 0xc0000064 (user does not exist) |

**Why it matters:** This is what a credential attack looks like on the endpoint. The process name and logon type confirm it came in over SSH, not from someone at the keyboard.

## Attack 2: Privilege escalation

**What I did:** On the endpoint, created a local account and added it to the Administrators group, then removed it and deleted the account to clean up.

```
net user hacker P@ssw0rd123 /add
net localgroup administrators hacker /add
```

**What Wazuh caught:** Windows event ID **4732** (member added to a security-enabled local group).

| Field | Value |
|---|---|
| Event ID | 4732 |
| Subject | Taniy (TANIYA-LAPTOP) |
| Target group | Administrators (S-1-5-32-544) |
| Member SID | S-1-5-21-...-1007 |

**Cleanup:** Event ID **4733** (member removed from a security-enabled local group) showed the same member SID being removed from Administrators a few minutes later.

## Timeline

| Time | Event | Event ID |
|---|---|---|
| 11:53 | SSH failed logon | 4625 |
| 12:19 | Account added to Administrators | 4732 |
| 12:24 | Account removed from Administrators | 4733 |

## What I learned

- **Filtering matters.** The endpoint sends a lot of noise (service events, app crashes, normal logons). Filtering by agent name and rule level was the difference between 700+ alerts and the three that mattered.
- **Know the event IDs.** 4625 for failed logons, 4732/4733 for group membership changes. Searching by event ID is faster than reading descriptions.
- **The raw fields tell the story.** Logon type 8 and `sshd.exe` proved the SSH failures were network-based. The member SID tied the add and remove events together.
- **Cleanup is part of the test.** Removing the account afterward confirmed the SIEM catches both directions, not just the attack.

## Tools used

- Wazuh 4.x (indexer, server, dashboard)
- Hyper-V
- Ubuntu 22.04
- Windows 11, OpenSSH Server, PowerShell
