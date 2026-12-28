# Security-Journey

My 2027 security journey, from 1 January to 31 December 2027: red team (penetration testing) first, then purple (attack and defence together) from August, with Red Hat Linux along the way.

Two hours every weekday. One commit every weekday. One write-up every Friday.

## Rules

Every lab is written up as the method and the fix: how the weakness was found and used, and how a defender closes it.

Nothing is backdated. Every commit is made on the day the work was done. A missed day stays missed and is caught up in the next catch-up week.

I practise only on training platforms, my own lab, and systems whose owner has given written permission.

Never stored here: flags, passwords, credentials, client data, internal IP addresses or anything confidential. Client work appears only as an anonymised summary.

## Daily commit

One commit per weekday, small and real: a note, a cheat sheet line, a script, a lab write-up.

Commit message format: `W03 D2: Bandit levels 0 to 3` (week number, day of the week from D1 Monday to D5 Friday, what was done).

Friday: the week's write-up in `writeups/2027/week-NN.md` from the template, and one line in [PROGRESS.md](PROGRESS.md).

## Layout

| Folder or file | What goes in it |
|---|---|
| [ROADMAP.md](ROADMAP.md) | The 52-week plan and the December targets |
| [PROGRESS.md](PROGRESS.md) | One line per week |
| writeups/2027/ | Friday write-ups (week-01.md ...) and quarter reviews |
| templates/ | The weekly write-up template |
| notes/ | Study notes by topic (networking, linux, methodology, ad ...) |
| cheatsheets/ | Quick references (ports, nmap, Linux, OWASP Top 10 ...) |
| scripts/ | My own Bash and Python scripts |
| labs/ | Lab write-ups (bandit, tryhackme, portswigger, vulnhub, ad, soc, dfir) and the home lab build log |
| reports/ | Pentest and incident reports from my own lab |
| detections/ | Detection rules, each with the attack that tests it (from August) |
| ir-playbooks/ | Incident response playbooks (from November) |
| purple/ | Purple capstone and tabletop exercise (from November) |

Folders appear when their first piece of work does.

## Roadmap

| Phase | Weeks | Months | Focus | Where |
|---|---|---|---|---|
| 1 | 1 to 13 | Jan to Mar | Networking, Linux, Red Hat basics, Bash, Python, recon, first boxes | Browser |
| 2 | 14 to 21 | Apr to May | Web hacking: PortSwigger Web Security Academy | Browser |
| 3 | 22 to 26 | Jun | Linux laptop, home lab with Kali and Red Hat, first VulnHub box, buffer overflows | Linux laptop |
| 4 | 27 to 33 | Jul to mid Aug | Active Directory: build, attack, report | Home lab |
| 5 | 34 to 45 | mid Aug to Nov | Purple: logging, SIEM on RHEL, detections, SOC, forensics, incident response | Home lab |
| 6 | 46 to 52 | Nov to Dec | Purple capstone, tabletop, portfolio, year review | Home lab |

Full week by week plan: [ROADMAP.md](ROADMAP.md).

## Where I am

See [PROGRESS.md](PROGRESS.md).

Earlier start: [December 2026 prelude](writeups/2026-prelude.md).
