---
platform: HTB
room: Redeemer
difficulty: Easy
os: Linux
category: Machine
date_completed: 2026-12-21
time_spent: ~45 minutes
status: Completed
tags: [writeup, htb, linux, redis, database, enumeration]
---

# Redeemer — HTB

**Platform:** HackTheBox
**Difficulty:** Easy
**OS:** Linux
**Completed:** 2026-12-21
**Proof of completion:** https://labs.hackthebox.com/achievement/machine/4351210/472

> Spoiler-free writeup. No flags, credentials, file paths, usernames, or step-by-step solutions. This covers the tools, concepts and lessons from the box.

---

## Summary

Redeemer is about Redis and how it differs from traditional database servers. Redis keeps its data in memory, which makes access faster but suits data that is only needed for a short time. In software development, for example, it can hold short-lived data and take some of the heavy load off a server or app. The box shows how to access a Redis server and move around inside it.

## Skills / Concepts Practiced

- Connectivity testing
- Port scanning and service version detection
- Connecting to a Redis server and finding my way around it
- In-memory databases and when to use them

**MITRE ATT&CK tactics touched:** Reconnaissance, Discovery, Collection

## Tools Used

| Tool | What I used it for |
|------|--------------------|
| ping | Checking that I could reach the target before starting |
| nmap | Finding open ports and service versions |
| redis-cli | Connecting to the Redis server and looking through its data |

## Methodology (High Level)

1. **Recon:** I checked that I could reach the target, then ran a service version scan, which showed that Redis was open.
2. **Foothold:** I connected to the Redis server with its command-line client, using the target's IP address.
3. **Enumeration:** I looked at the server's information to understand what was on it and saw that it held four keys. Redis databases are selected by index, so I switched to the right one, listed what was stored there, and retrieved what I needed.
4. **Privilege Escalation:** Not needed for this box.

## Challenges / Where I Got Stuck

I didn't get stuck on this one. The lab was pretty straightforward.

## What I Learned

- What Redis is and how it differs from a traditional database server
- How servers and clients work together

## Defensive Takeaways (Blue Team Angle)

- **Prevention:** Add an extra layer of protection in front of the server, such as a VPN or a password. I'm not sure yet how to apply these to Redis specifically.
