---
platform: HTB | THM
room: <Machine / Room Name>
difficulty: Easy | Medium | Hard | Insane
os: Linux | Windows | N/A
category: Machine | Challenge | Sherlock | Room | Path
date_completed: YYYY-MM-DD
time_spent: ~X hrs
status: Completed
tags: [writeup, htb, thm, linux, web, privesc]
---

# <Machine / Room Name> — <Platform>

**Platform:** HackTheBox / TryHackMe
**Difficulty:** Easy
**OS:** Linux
**Completed:** YYYY-MM-DD
**Proof of completion:** https://labs.hackthebox.com/achievement/machine/4351210/393 

> Spoiler-free writeup. No flags, credentials, file paths, usernames, or step-by-step solutions. This covers the tools, concepts and lessons from the box.

---

## Summary

2–3 sentences on what the box was about at a high level.

Example: "A Linux box built around a misconfigured web application and weak internal service permissions. The main skills were thorough service enumeration, web application testing, and local privilege escalation through a misconfiguration."

## Skills / Concepts Practiced

- Network and service enumeration
- Web application testing (e.g., input validation, authentication weaknesses)
- Initial access via <general category, e.g., "a known vulnerability class">
- Linux privilege escalation via <general category, e.g., "misconfigured permissions">
- <add / remove as needed>

**MITRE ATT&CK tactics touched:** Reconnaissance, Initial Access, Privilege Escalation, ...

## Tools Used

| Tool | What I used it for |
|------|--------------------|
| nmap | Port and service discovery |
| gobuster / ffuf | Web content discovery |
| Burp Suite | Intercepting and modifying web requests |
| netcat | Catching a shell |
| linpeas / winpeas | Local enumeration for privesc vectors |
| <tool> | <general purpose, not the exact command> |

## Methodology (High Level)

Describe your process at the *phase* level, not the exact steps.

1. **Recon:** How you approached discovery (e.g., full TCP scan, then service/version detection).
2. **Enumeration:** What kinds of things you looked at and why.
3. **Foothold:** The *class* of weakness, not the specific one or how to trigger it.
4. **Privilege Escalation:** The *class* of misconfiguration and how you found it (manual checks vs. automated scripts).

## Challenges / Where I Got Stuck

Be honest; employers like this part.

- Example: "Spent too long on a rabbit hole in the web app before going back and enumerating more services. Lesson: finish enumeration before going deep on one path."

## What I Learned

- New tool, technique, or concept
- Something I'd do differently next time
- How this connects to real-world work

## Defensive Takeaways (Blue Team Angle)

How would you detect or prevent what you exploited?

- **Prevention:** e.g., "Patch management, least privilege on service accounts"
- **Detection:** e.g., "Unusual outbound connections from a web server process; logging for privilege changes"
- **Relevant controls:** e.g., CIS benchmark item, hardening guideline

---

### Pre-publish spoiler checklist

- [ ] No flags or flag hashes
- [ ] No usernames, passwords, hashes, or keys
- [ ] No exact CVE / exploit name if that gives away the box (use "a known vulnerability in a web service" instead)
- [ ] No file paths, hostnames, or specific endpoints
- [ ] No exact commands with box-specific arguments
- [ ] Screenshots show only the completion / profile page, not the solution
- [ ] Box is allowed to be written about (HTB: retired content only for detailed writeups)