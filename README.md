# ⚔ Cyber Assassins — Red Teaming Roadmap

<div align="center">

![Red Teaming](https://img.shields.io/badge/Red%20Teaming-Roadmap-e8192c?style=for-the-badge&logo=target&logoColor=white)
![Offensive Security](https://img.shields.io/badge/Offensive-Security-1e2330?style=for-the-badge&logo=kalilinux&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner%20→%20Elite-f59e0b?style=for-the-badge)
![Made by](https://img.shields.io/badge/Made%20by-Shivam-a855f7?style=for-the-badge)

**The most complete, structured roadmap for becoming a professional Red Teamer.**  
From absolute zero to elite offensive security practitioner.

[View Interactive Roadmap →](https://red-teaming.netlify.app/)

</div>

---

## ⚠️ Legal Disclaimer

> **This roadmap is strictly for educational purposes and authorized security testing only.**  
> Unauthorized access to computer systems is a criminal offence under laws including the CFAA (US), Computer Misuse Act (UK), and IT Act (India). Always obtain **written authorization** before testing any system you do not own.

---

## 📋 What's Inside

This roadmap covers **everything** a red teamer needs to know — from foundational networking to elite malware development — structured into 13 phases with:

- ✅ **Theory vs Practical** split for every topic
- 🧰 **Tools** you must master at each phase
- 📊 **Time estimates** for each phase
- 🏆 **Certification roadmap** from beginner to expert
- 📚 **Book, course & resource recommendations**
- 🧪 **Lab setup guidance**

---

## 🗺️ Roadmap Phases

| Phase | Topic | Duration |
|-------|-------|----------|
| **00** | Mindset, Methodology & Legal | 1–2 weeks |
| **01** | Networking, OS & Programming Foundations | 4–8 weeks |
| **02** | OSINT, Scanning & Attack Surface Mapping | 3–5 weeks |
| **03** | Web Application Attacks & API Hacking | 6–10 weeks |
| **04** | Network Pentesting & Internal Operations | 5–8 weeks |
| **05** | Active Directory Attacks & Domination | 8–12 weeks ⭐ |
| **06** | Vulnerability Research & Exploit Development | 10–16 weeks |
| **07** | Malware Dev, C2 & EDR/AV Bypass | 8–14 weeks |
| **08** | Cloud Red Teaming (AWS, Azure, GCP) | 6–10 weeks |
| **09** | Social Engineering & Phishing Ops | 3–5 weeks |
| **10** | Physical Intrusion & Wireless Attacks | 2–4 weeks |
| **11** | Reporting, Documentation & Debrief | Ongoing |
| **12** | Certifications | By phase |
| **13** | Books, Labs & Community Resources | Ongoing |

---

## 🚀 Quick Start

### Who is this for?
- **Beginners** with zero security background who want a structured path
- **IT professionals** transitioning into offensive security
- **Developers** who want to understand how attackers think
- **Intermediate pentesters** looking to level up to red team operations
- **CTF players** who want to move into professional security

### How to use this roadmap
1. **Don't skip phases** — each builds on the previous
2. **80% hands-on** — read just enough theory, then practice immediately
3. **Build a home lab** — a $300–500 PC with VirtualBox is enough
4. **Do CTFs** — HackTheBox, TryHackMe, PicoCTF
5. **Join communities** — Discord servers, r/netsec, Twitter/X InfoSec community
6. **Document everything** — maintain a notes repo from day one

---

## 🧰 Core Tools by Category

### Reconnaissance
| Tool | Use |
|------|-----|
| Nmap | Port scanning, service detection |
| Amass | Subdomain enumeration |
| Shodan | Internet-exposed asset discovery |
| theHarvester | Email, subdomain, IP intel |
| Maltego | Link analysis and visualization |

### Web Application
| Tool | Use |
|------|-----|
| Burp Suite Pro | Web app testing platform |
| SQLMap | SQL injection automation |
| FFUF | Web fuzzing |
| Nuclei | Template-based vulnerability scanning |
| XSStrike | XSS detection and exploitation |

### Network & Active Directory
| Tool | Use |
|------|-----|
| Metasploit | Exploitation framework |
| Impacket | SMB/Kerberos/NTLM attacks |
| CrackMapExec | Windows/AD lateral movement |
| Responder | LLMNR/NBT-NS poisoning |
| BloodHound | AD attack path visualization |
| Mimikatz | Credential extraction |
| Rubeus | Kerberos ticket manipulation |

### C2 & Malware
| Tool | Use |
|------|-----|
| Cobalt Strike | Industry-standard C2 |
| Sliver | Open-source C2 |
| Havoc C2 | Modern open-source C2 |
| msfvenom | Payload generation |

---

## 🏆 Certification Path

```
Beginner          Intermediate        Advanced          Expert
   │                   │                 │                │
eJPT / Sec+  →   CEH / PNPT  →  OSCP / CRTO  →  OSED / OSEP / OSWE
(Month 1-3)      (Month 4-8)   (Month 9-14)      (Year 2-3)
```

### Recommended Certifications (in order)
1. **CompTIA Security+** — Required for many entry roles
2. **eJPT** (eLearnSecurity) — First practical cert
3. **PNPT** (TCM Security) — Best value practical cert
4. **OSCP** (OffSec) — The industry gold standard ⭐
5. **CRTO** (Zero-Point Security) — Red team ops with Cobalt Strike
6. **CRTE/CRTP** (Altered Security) — Active Directory specialist
7. **OSED/OSEP/OSWE** (OffSec) — Elite-level specializations

---

## 📚 Essential Books

| Book | Author | Focus |
|------|--------|-------|
| The Hacker Playbook 3 | Peter Kim | Red team tactics, AD attacks |
| Penetration Testing | Georgia Weidman | Complete pentest methodology |
| Red Team Development & Operations | Joe Vest | Running red team programs |
| The Web Application Hacker's Handbook | Stuttard & Pinto | Web app security |
| Hacking: The Art of Exploitation | Jon Erickson | Exploit development |
| Evading EDR | Matt Hand | Modern AV/EDR bypass |

---

## 🧪 Practice Labs

| Platform | Best For | Cost |
|----------|----------|------|
| HackTheBox | Real-world simulation, career paths | Free / Paid |
| TryHackMe | Guided beginner-friendly learning | Free / Paid |
| PortSwigger Web Academy | Web application attacks | Free ⭐ |
| Proving Grounds | OSCP preparation | Paid |
| VulnHub | Downloadable offline VMs | Free |
| PentesterLab | Web exploitation | Free / Paid |

---

## 📂 Repository Structure

```
.
├── redteam-roadmap.html     # Interactive visual roadmap (open in browser)
└── README.md                # This file
```

---

## 🤝 Contributing

Found an outdated tool? Know a better resource? PRs are welcome.

1. Fork this repository
2. Create a branch: `git checkout -b add-your-improvement`
3. Commit your changes: `git commit -m 'Add: better resource for X'`
4. Push and open a Pull Request

---

## ⭐ Support

If this roadmap helped you, please **star the repository** — it helps others find it.

Share it with anyone starting their red team journey.

---

## 🌐 Connect With Me

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-0D1117?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Shivam-pro-hacker)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=0A66C2)](https://www.linkedin.com/in/%E3%85%A4-%E3%85%A4-ab9868377/)
[![Instagram](https://img.shields.io/badge/Instagram-0D1117?style=for-the-badge&logo=instagram&logoColor=E4405F)](https://www.instagram.com/shivam_pro_hi/)
[![Instagram](https://img.shields.io/badge/Instagram-0D1117?style=for-the-badge&logo=instagram&logoColor=E4405F)](https://www.instagram.com/cyber.assassins/)

</div>

---

<div align="center">

**Made with ⚔ by Shivam**

*For authorized security professionals and learners only.*

</div>
