# Pradnyesh Khairnar — Portfolio

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat&logo=greensock&logoColor=white)
![Status](https://img.shields.io/badge/System-ONLINE-00ff66?style=flat)

> ```
> visitor@archive:~$ whoami
> Pradnyesh Praveen Khairnar — Cybersecurity Specialist · Full-Stack Developer · Data Analyst
> ```

A hacker-themed, fully responsive personal portfolio built as a single self-contained
page (`pdn.html`). Dark terminal aesthetic, neon-green matrix rain, glassmorphism nav,
and a stack of interactive widgets — including a **live simulated vulnerability scanner**
based on my flagship project, VenomWeb Scanner.

**Live sections:** Hero · About (`WHO AM I??`) · Interactive Terminal · Skills ·
Live Scanner Demo · Projects · Experience · Certifications · Contact

---

## About

IT graduate (**B.Sc IT, Mumbai University — CGPI 8.6**) based in **Navi Mumbai, India**,
with hands-on experience across three domains:

- **Cybersecurity** — vulnerability assessment & penetration testing (Burp Suite, Nmap,
  Metasploit, OWASP ZAP, Wireshark, Kali Linux, Wazuh SIEM)
- **Full-stack web development (MERN + Flask)** — building secure, data-driven applications
- **Data analytics** — SQL, Python (Pandas/NumPy) and Power BI dashboards over 50,000+ records

Seeking entry-level opportunities in cybersecurity, data analytics, or web development.

---

## Features

| Feature | Description |
|---|---|
| Boot sequence | Terminal-style loading intro (click to skip) |
| Matrix rain hero | Slowed binary/hex rain (~18 fps) that **brightens around your cursor** |
| Typed roles | Rotating `whoami` text — *Cybersecurity Specialist → Penetration Tester → …* |
| Animated stats | Logical, resume-backed counters: 500 max scan threads · 6 certifications · 50k+ records · 15 REST endpoints · 8.6 CGPI |
| WHO AM I card | `uname -a` terminal profile with a **flip pfp card** (photo ⇄ stats panel) |
| Interactive terminal | Typeable shell — `help`, `whoami`, `skills`, `certs`, `projects`, `scan [target]`, `contact`, `socials`, `echo`, `clear` (+ ↑/↓ history) |
| Live scanner demo | Simulated VenomWeb scan: port enumeration, OWASP checks, NIST NVD CVE lookup, severity scoring |
| Spotlight & magnetic FX | Cursor-tracking glow on cards; primary buttons pull toward the mouse (desktop) |
| Easter egg | Type `sudo hire` anywhere for a hidden *"ACCESS GRANTED"* popup |
| Live session panel | Real clock, session ID and uptime timer in the navbar/footer |
| Project visuals | Terminal-output mock (VenomWeb), SIEM donut dashboard (Wazuh), KPI chart (Power BI) |
| Lightbox gallery | Click-to-enlarge image viewer with captions |
| Fully responsive | Hamburger nav < 1024px, stacked layouts, 16px mobile inputs (no iOS zoom) |

---

## Projects

### VenomWeb Scanner *(flagship)*
Full-stack, self-hosted web & network vulnerability scanner — multi-threaded TCP port
scanning (100–500 threads), BFS web crawling, OWASP Top-10 testing (XSS, SQLi, SSL/header
checks, directory enumeration), real-time NIST NVD CVE enrichment with local caching,
SQLite persistence, and PDF/HTML/JSON/CSV report exports.
**Stack:** Python · Flask · SQLite · NIST NVD API v2 · ThreadPoolExecutor

### Wazuh SIEM Home Lab
Deployed and configured a Wazuh SIEM server on Kali Linux (VirtualBox) with a Windows 11
endpoint — centralized log collection, alerting and a live SOC dashboard in a self-built
home security operations centre. **Stack:** Wazuh SIEM · Kali Linux · Syslog

### Power BI Analytics Suite
SQL + Python (Pandas/NumPy) pipelines over **50,000+ records** feeding interactive Power BI
dashboards for KPI tracking and trend analysis — improving analysis accuracy by **35%**.
**Stack:** SQL · Power BI · Pandas · Google Colab

---

## Certifications

| Certification | Issuer |
|---|---|
| ISO/IEC 27001:2022 Information Security Associate | ISO/IEC 27001:2022 |
| Cyber Security and Ethical Hacking Certification | FutureSkills Prime |
| Cyber Threat Intelligence 101 | ArcX Cyber Security |
| Foundations of Cyber Threat Intelligence | AcademyAttacker |
| Cyber Security Threat and Governance | MyGreatLearning |
| Full Stack Web Development Certification | 30DaysCoding |

---

## Experience

- **Data Analyst & Data Science Trainee** — Imarticus Learning, Thane *(Jun 2025 – Sep 2025)*
  SQL analysis on 50,000+ records, Python preprocessing (+35% accuracy), Power BI dashboards.
- **Cybersecurity & Ethical Hacking Trainee** — InternShipStudio, Navi Mumbai *(May 2025 – Jul 2025)*
  VA/PT with Burp Suite, Nmap & Metasploit; documented SQLi/XSS/CSRF with OWASP-aligned remediation.

---

## Tech Stack (this site)

- **Markup/Style:** HTML5 · Tailwind CSS (CDN) · custom CSS (clip-path cut corners, glitch, hex badges)
- **JavaScript:** Vanilla JS · GSAP + ScrollTrigger · Typed.js
- **Icons:** Devicon · Font Awesome
- **Fonts:** Orbitron · Share Tech Mono · Inter

## Run Locally

```bash
git clone https://github.com/nw0nk/PDN.git
cd PDN
# option 1: just open pdn.html in any browser
# option 2: serve it
python -m http.server 8000
# then visit http://localhost:8000/pdn.html
```

> Internet access is needed once for the CDN libraries (Tailwind, GSAP, Typed.js, fonts).

## Repository Structure

```
PDN/
├── pdn.html                  # the complete portfolio (single file)
├── pfp.jpg                   # profile picture (nav avatar, hero, about, contact)
├── PradnyeshK_resume.docx    # downloadable résumé ("Exfiltrate Resume" button)
└── README.md                 # this file
```

## Contact

| Channel | Link |
|---|---|
| Email | pradnyeshk5605@gmail.com |
| Phone | +91 97691 99274 |
| LinkedIn | [linkedin.com/in/pradnyesh-khairnar-158081286](https://www.linkedin.com/in/pradnyesh-khairnar-158081286/) |
| GitHub | [github.com/nw0nk](https://github.com/nw0nk) |
| Location | Navi Mumbai, India |

---

© 2026 Pradnyesh Praveen Khairnar. Personal portfolio — all rights reserved.
Built with a terminal, too much coffee, and an unhealthy love of the color `#00ff66`.
