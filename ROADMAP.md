# Roadmap: 2 January to 31 December 2027

Red team first, then purple. Two hours every weekday (a morning lesson and an evening lab), one commit every weekday, one write-up every Friday. Saturday is an optional bonus block and nothing on a weekday depends on it.

Until June everything runs in the browser (TryHackMe free rooms and AttackBox, PortSwigger Web Security Academy, OverTheWire), and commits are made with GitHub's web editor. The dedicated Linux laptop arrives in June (week 22), and the home lab, Active Directory, Red Hat and SIEM work runs on it from then.

Every resource is free. Paid exams are optional and not needed to finish the year.

**Day 0, Sat 2 Jan:** free accounts and the first Pre Security room. (1 January is a family day.)


## Phase 1: Foundations (January to March, browser only)

| Week | Dates | Focus | Work lands in |
|---|---|---|---|
| 1 | 4 to 8 Jan | Networking basics | notes/networking, cheatsheets/ports.md |
| 2 | 11 to 15 Jan | Networking deeper: DNS, DHCP, HTTP | notes/networking, notes/web |
| 3 | 18 to 22 Jan | Linux 1 and Red Hat basics | notes/linux, labs/bandit |
| 4 | 25 to 29 Jan | Linux 2: networking, services, packages | notes/linux, cheatsheets/linux-network.md |
| 5 | 1 to 5 Feb | Bash scripting | scripts/bash, labs/bandit |
| 6 | 8 to 12 Feb | Python 1 | scripts/python |
| 7 | 15 to 19 Feb | Python 2: build a port scanner | scripts/python, writeups/2027/week-07.md |
| 8 | 22 to 26 Feb | Pentest method and passive recon | notes/methodology, labs/bandit |
| 9 | 1 to 5 Mar | Active recon and scanning | cheatsheets/nmap.md, notes/tools |
| 10 | 8 to 12 Mar | Enumeration | labs/tryhackme, cheatsheets/enumeration-checklist.md |
| 11 | 15 to 19 Mar | Exploitation basics | labs/tryhackme, notes/exploitation |
| 12 | 22 to 26 Mar | Windows target and Q1 capstone | notes/windows, labs/tryhackme |
| 13 | 29 Mar to 2 Apr | Catch up and Q1 review | writeups/2027/q1-review.md |

## Phase 2: Web hacking (April and May, browser only)

| Week | Dates | Focus | Work lands in |
|---|---|---|---|
| 14 | 5 to 9 Apr | Web hacking 1: SQL injection | labs/portswigger |
| 15 | 12 to 16 Apr | Web hacking 2: authentication and path traversal | labs/portswigger |
| 16 | 19 to 23 Apr | Web hacking 3: command injection and access control | labs/portswigger |
| 17 | 26 to 30 Apr | Web hacking 4: cross site scripting | labs/portswigger |
| 18 | 3 to 7 May | Web hacking 5: CSRF and SSRF | labs/portswigger |
| 19 | 10 to 14 May | Web hacking 6: file upload, disclosure, logic | labs/portswigger |
| 20 | 17 to 21 May | Web hacking 7: Practitioner level | labs/portswigger |
| 21 | 24 to 28 May | Web review and laptop choice | cheatsheets/owasp-top10.md, labs/home-lab/laptop-choice.md |

## Phase 3: Laptop and home lab (June)

| Week | Dates | Focus | Work lands in |
|---|---|---|---|
| 22 | 31 May to 4 Jun | Laptop week: Active Directory theory | labs/home-lab, notes/ad |
| 23 | 7 to 11 Jun | Home lab build: Linux, Kali, Red Hat | labs/home-lab |
| 24 | 14 to 18 Jun | First real box: Kioptrix | labs/vulnhub, reports |
| 25 | 21 to 25 Jun | Buffer overflows | notes/bof, scripts/bof |
| 26 | 28 Jun to 2 Jul | Catch up and mid year review | writeups/2027/mid-year-review.md |

## Phase 4: Active Directory attack (July to mid August)

| Week | Dates | Focus | Work lands in |
|---|---|---|---|
| 27 | 5 to 9 Jul | AD lab build | labs/home-lab/ad-build.md |
| 28 | 12 to 16 Jul | Initial AD attacks | labs/ad |
| 29 | 19 to 23 Jul | IPv6 and other AD vectors | labs/ad |
| 30 | 26 to 30 Jul | Post compromise enumeration | labs/ad |
| 31 | 2 to 6 Aug | Post compromise attacks | labs/ad |
| 32 | 9 to 13 Aug | Post exploitation and reporting | reports/ad-lab-pentest-report.md |
| 33 | 16 to 20 Aug | Red team checkpoint: 3 boxes, no walkthroughs | labs/checkpoint |

## Phase 5: Purple (mid August to November)

| Week | Dates | Focus | Work lands in |
|---|---|---|---|
| 34 | 23 to 27 Aug | Purple starts: logging | detections/logging-baseline.md |
| 35 | 30 Aug to 3 Sep | SIEM build: Wazuh on RHEL | labs/home-lab/wazuh.md |
| 36 | 6 to 10 Sep | Detect your own attacks 1 | detections |
| 37 | 13 to 17 Sep | Detect your own attacks 2 | detections |
| 38 | 20 to 24 Sep | SOC skills 1 | labs/soc |
| 39 | 27 Sep to 1 Oct | Catch up and Q3 review | writeups/2027/q3-review.md |
| 40 | 4 to 8 Oct | SOC skills 2 | labs/soc |
| 41 | 11 to 15 Oct | SOC skills 3 | labs/soc |
| 42 | 18 to 22 Oct | Phishing and email | labs/soc/phishing.md |
| 43 | 25 to 29 Oct | Network traffic analysis | labs/soc |
| 44 | 1 to 5 Nov | Endpoint and memory forensics | labs/dfir |
| 45 | 8 to 12 Nov | Incident response | ir-playbooks |

## Phase 6: Capstone and launch (November and December)

| Week | Dates | Focus | Work lands in |
|---|---|---|---|
| 46 | 15 to 19 Nov | Purple capstone 1 | purple/capstone-timeline.md |
| 47 | 22 to 26 Nov | Purple capstone 2 | reports/purple-capstone.md |
| 48 | 29 Nov to 3 Dec | Tabletop with my cofounder | purple/tabletop.md |
| 49 | 6 to 10 Dec | Optional exam window or portfolio | README.md portfolio section |
| 50 | 13 to 17 Dec | Second health check (anonymised summary only) | writeups/2027 |
| 51 | 20 to 24 Dec | Portfolio | README.md portfolio section |
| 52 | 27 to 31 Dec | Year review | writeups/2027/year-review.md |

## December 2027 targets

1. At least 230 daily commits in this repo, every date real.
2. All Apprentice labs in 12 PortSwigger topics, plus 25 Practitioner labs.
3. At least 12 machines rooted (TryHackMe free rooms, VulnHub), each written up with the fix.
4. An Active Directory lab taken over end to end, with a professional pentest report.
5. At least 15 detection rules, each tested by replaying my own attack and mapped to MITRE ATT&CK.
6. Three incident response playbooks and a purple capstone report.
7. A RHEL server I built, hardened and run my SIEM on.
8. A portfolio section someone can read in 10 minutes.
