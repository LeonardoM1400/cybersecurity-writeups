---
platform: HTB
room: Dancing
difficulty: Easy
os: Windows, Linux
category: Machine
date_completed: 2026-12-20
time_spent: ~30 minutes
status: Completed
tags: [writeup, htb, windows, linux, smb, enumeration, misconfiguration]
---

# Dancing — HTB

**Platform:** HackTheBox
**Difficulty:** Easy
**OS:** Windows, Linux
**Completed:** 2026-12-20
**Proof of completion:** https://labs.hackthebox.com/achievement/machine/4351210/395

> Spoiler-free writeup. No flags, credentials, file paths, usernames, or step-by-step solutions. This covers the tools, concepts and lessons from the box.

---

## Summary

Dancing is an introduction to SMB (Server Message Block). It shows what can happen when a technician makes mistakes while setting up the service, and how an attacker can take advantage of them.

## Skills / Concepts Practiced

- Port scanning and service version detection
- SMB share enumeration
- Initial access via a misconfigured network share

**MITRE ATT&CK tactics touched:** Reconnaissance, Initial Access, Collection

## Tools Used

| Tool | What I used it for |
|------|--------------------|
| nmap | Finding open ports and service versions |
| smbclient | Listing SMB shares, connecting to them, and downloading files |

## Methodology (High Level)

1. **Recon:** I scanned the target to see which ports were open and which service versions were running.
2. **Enumeration:** I listed the available SMB shares and tried to connect to each one.
3. **Foothold:** One share had weak access controls because of a setup mistake, so I was able to get in. I then looked through its folders and downloaded what I needed.
4. **Privilege Escalation:** Not needed for this box.

## Challenges / Where I Got Stuck

The smbclient syntax for pointing it at the target IP was a little confusing at first. Aside from that, I didn't struggle with this box.

## What I Learned

- What SMB is and how the client and server use it to talk to each other
- A little about the seven layers of the OSI model

## Defensive Takeaways (Blue Team Angle)

- **Prevention:** Double-check the configuration when setting up a service, and test it before making it public.
