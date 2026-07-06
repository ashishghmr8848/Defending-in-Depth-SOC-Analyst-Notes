# Defending-in-Depth-SOC-Analyst-Notes
Defending in depth soc analyst notes.
<div align="center">

# 🛡️ Defending in Depth — SOC Analyst Notes

**A blue team field journal: live SOC investigations, detection engineering, and threat intel — written from the console, not the classroom.**

[![Read the Blog](https://img.shields.io/badge/READ-ashishtalks.hashnode.dev-00E5FF?style=for-the-badge&logo=hashnode&logoColor=00E5FF&labelColor=0A0E27)](https://ashishtalks.hashnode.dev/)
[![Posts](https://img.shields.io/badge/POSTS-13-00FF9C?style=for-the-badge&labelColor=0A0E27)](https://ashishtalks.hashnode.dev/archive)
[![Focus](https://img.shields.io/badge/FOCUS-Blue_Team_%2F_SOC-00FF9C?style=for-the-badge&labelColor=0A0E27)](https://ashishtalks.hashnode.dev/)

</div>

---

> These aren't tutorials rehashed from documentation. Each post is a walk through real investigation logic — alert to triage to verdict — showing the queries, the pivots, and the reasoning a defender actually uses under pressure. If you want to see how I think, not just what I've memorized, start here.

```bash
$ whoami
Ashish "Ace" Ghimire — Senior Network & Security Engineer

$ cat ~/.profile
role      : Cybersecurity Engineer | Network Security | SOC / Blue Team
certs     : OSCP · CCNP · AWS SAA · AZ-500 · RHCSA · SailPoint · Saviynt (CISSP in progress)
stack     : Splunk · Palo Alto · FortiGate · F5 · Cisco · Azure · AWS
trajectory: Security Engineer → DevSecOps → Cloud Security → CISO
method    : study → build → publish. Every investigation ships as a writeup.
```

---

## 📡 What's Inside

### 🔍 Live SOC Investigations & Case Studies
Real triage flows — the detection logic, the pivots, and the verdict.

| Date | Investigation | What it covers |
|------|---------------|----------------|
| Jun 2026 | [From One PowerShell Login to a SOAR Ticket](https://ashishtalks.hashnode.dev/defending-in-depth-from-one-powershell-login-to-a-soar-ticket) | End-to-end trace of a single suspicious PowerShell logon escalated into an automated SOAR case. |
| Nov 2025 | [Investigating Data Exfiltration with Splunk, Palo Alto & TI](https://ashishtalks.hashnode.dev/investigating-data-exfiltration-with-splunk-palo-alto-and-threat-intelligence-tools) | Hunting outbound exfil by correlating Splunk searches, firewall logs, and threat-intel enrichment. |
| Nov 2025 | [Escalated SOC Level II Investigation — High-Severity Alert 🔥](https://ashishtalks.hashnode.dev/escalated-soc-level-ii-investigation-high-severity-alert) | Working a high-severity alert through L2 escalation, scoping, and containment decisions. |
| Nov 2025 | [Unusual Network Volume? Here's How I Tracked It Down 🌐](https://ashishtalks.hashnode.dev/unusual-network-volume-heres-how-i-tracked-it-down) | Chasing an anomalous traffic spike from first signal to root cause. |
| Nov 2025 | [Solved a SOC Puzzle That Had Us on High Alert 🔍](https://ashishtalks.hashnode.dev/solved-a-soc-puzzle-that-had-us-on-high-alert) | Pulling apart a high-alert incident that wasn't what it first looked like. |
| May 2025 | [Static Email Analysis During a Reported Phishing Attempt 🎣](https://ashishtalks.hashnode.dev/static-email-analysis-during-a-reported-phishing-attempt) | Header, URL, and attachment analysis on a reported phish — without detonating it. |
| May 2025 | [Handling "Unfamiliar Sign-In Properties" Alerts 🛡️](https://ashishtalks.hashnode.dev/soc-investigation-case-study-handling-unfamiliar-sign-in-properties-alerts) | Triaging identity-based alerts — separating risky logons from benign behavior. |
| May 2025 | [From Suspicion to Confirmation: Catching a True Positive 🎯](https://ashishtalks.hashnode.dev/from-suspicion-to-confirmation-how-i-caught-a-true-positive-in-a-live-soc-environment) | Turning a vague signal into a confirmed true positive in a live SOC. |

### 🌐 Threat Intelligence & Tooling
Building repeatable detection and intel workflows.

| Date | Post | What it covers |
|------|------|----------------|
| Jun 2026 | [Daily Cyber Threat Intelligence — Briefing System 🌐](https://ashishtalks.hashnode.dev/daily-cyber-threat-intelligence-briefing-system) | Standing up a repeatable daily CTI briefing pipeline. |

### 📜 Certification Playbooks
Study strategy and resources — what actually moved the needle.

| Date | Post | What it covers |
|------|------|----------------|
| May 2025 | [How I Passed CompTIA Network+ (N10-009) 📡](https://ashishtalks.hashnode.dev/how-i-passed-the-comptia-network-n10-009-exam-my-study-strategy-and-resources) | Study plan, resources, and exam approach. |
| May 2025 | [How I Passed CompTIA CySA+](https://ashishtalks.hashnode.dev/how-i-passed-the-comptia-cysa-certification) | Analyst-focused prep and what to prioritize. |
| May 2025 | [How I Passed CompTIA Security+](https://ashishtalks.hashnode.dev/how-i-passed-comptia-security-my-journey-from-aspiration-to-certification) | The journey from aspiration to certification. |

### 🎓 Origin Story
| Date | Post | What it covers |
|------|------|----------------|
| May 2025 | [Defending the Digital Campus: My Journey as a Student SOC Analyst](https://ashishtalks.hashnode.dev/defending-the-digital-campus-my-journey-as-a-student-soc-analyst) | Where the blue team work started. |

---

## 🧰 Tooling & Stack Covered

![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=00E5FF&labelColor=0A0E27)
![Palo Alto](https://img.shields.io/badge/Palo_Alto-000000?style=flat-square&logoColor=00FF9C&labelColor=0A0E27)
![FortiGate](https://img.shields.io/badge/FortiGate-000000?style=flat-square&logo=fortinet&logoColor=00FF9C&labelColor=0A0E27)
![Azure](https://img.shields.io/badge/Azure_Sentinel-000000?style=flat-square&logo=microsoftazure&logoColor=00E5FF&labelColor=0A0E27)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-000000?style=flat-square&logoColor=00FF9C&labelColor=0A0E27)
![Threat Intel](https://img.shields.io/badge/Threat_Intel-000000?style=flat-square&logoColor=00E5FF&labelColor=0A0E27)

---

## 🔗 Connect

[![Blog](https://img.shields.io/badge/Blog-Hashnode-00E5FF?style=flat-square&logo=hashnode&logoColor=00E5FF&labelColor=0A0E27)](https://ashishtalks.hashnode.dev/)
[![X](https://img.shields.io/badge/X-@PingAshish-00FF9C?style=flat-square&logo=x&logoColor=00FF9C&labelColor=0A0E27)](https://x.com/PingAshish)

---

<div align="center">

**Enumerate everything. Trust nothing. Try harder.**

</div>
