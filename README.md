<div align="center">

# Sampuran Gill

**SOC & Log Analysis · Detection · Penetration Testing**

![CompTIA Security+](https://img.shields.io/badge/CompTIA-Security%2B-C8202F?style=flat-square) *
![Splunk](https://img.shields.io/badge/Splunk-SPL-000000?style=flat-square) *
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-D32F2F?style=flat-square) *
![ISO 27001](https://img.shields.io/badge/ISO%2FIEC-27001-1F6FEB?style=flat-square) *
![OWASP Top 10](https://img.shields.io/badge/OWASP-Top%2010-6E7681?style=flat-square)

[LinkedIn](https://www.linkedin.com/in/sampuran-gill)

</div>

---

## About

USC cybersecurity graduate (B.A., Intelligence and Cyber Operations) with CompTIA Security+.

What I have done: analyzed 330,000+ log events in Splunk and flagged 12 brute-force sources. Found a critical remote code execution flaw in a web application penetration test. Co-authored a 71-page ISO 27001 security management system. Deployed network devices on my own at large business sites across upstate New York.

Years of customer-facing work, from shift lead at Jersey Mike’s to solo field work as an exterminator and IT field technician, taught me to explain technical risk in plain language and to make decisions on my own.

---

## Featured Project

### [SOC Home Lab: SSH Brute-Force Detection in Splunk](https://github.com/sampurangill/soc-home-lab-splunk)

I investigated 330,000+ sample log events in Splunk, built detections with thresholds chosen from the data’s own distribution, put the results on a dashboard, and wrote an analyst-style triage note. I also tested a web-scanning hypothesis and rejected it when the numbers did not support it, and documented why.

```
SOURCE       87.194.216.51 (external)
FAILURES     2,528 failed SSH logins over about 7 days
USERNAMES    140 distinct (root, operator, mail, db, mailman ...)
SUCCESS      0 (no successful login from this source)
ASSESSMENT   Automated dictionary-style guessing (MITRE T1110). No compromise.
```

- **Detection 1:** SSH brute force. 12 of 185 source IPs flagged at 700+ failures, a cutoff just above the 90th percentile.
- **Detection 2:** Success after failures. No external IP flagged. The three internal hosts with successful logins behave like normal users.
- **Detection 3:** Web scanning. Tested two signals, found no support, and did not build an alert.
- **Next:** a live-log version with a VM I attack myself, using rate-based detections and alerts.

**Skills:** Splunk · SPL · log analysis · detection tuning · incident triage · MITRE ATT&CK

---

## More Projects

| Project | What I did | Tools and frameworks |
|---|---|---|
| [**Web Application Penetration Test**](https://github.com/sampurangill/web-application-penetration-test) | Assessed a web application against the OWASP Top 10 and found 10 vulnerabilities, including a critical CVSS 9.8 remote code execution flaw. Documented exploit evidence, root cause, business impact, and remediation for each. | Burp Suite, OWASP Top 10, CVSS |
| [**Internal Network Penetration Test**](https://github.com/sampurangill/internal-network-penetration-test) | Enumerated services, validated vulnerabilities, and documented exploitation paths including SMB exploits, remote code execution, and privilege escalation, with remediation steps. | Kali Linux, Nmap, Metasploit |
| [**Information Security Management System**](https://github.com/sampurangill/information-security-management-system) | Co-authored a 71-page ISMS for a simulated multinational operating across the UK, US, and India: risk register, incident response plan, patch management and phishing awareness policies, and control recommendations. | ISO/IEC 27001, NIST |

---

## How I Work

- **Thresholds come from the data.** I look at the distribution before I choose a cutoff, and I say when a cutoff is a prioritization tool and not a tuned production rule.
- **A negative result is still a result.** When a hypothesis does not hold up, I document it instead of forcing a detection.
- **Every project states its limits.** Sample data, thin baselines, and approximate geolocation all go in the write-up.
- **I explain risk in plain language.** Customer-facing work and an international relations degree taught me to make technical findings useful to people who are not technical.

---

## Technical Skills

| Area | Skills |
|---|---|
| **SOC and Detection** | Splunk · SPL · log analysis · detection tuning · threshold baselining · incident triage · dashboards · MITRE ATT&CK |
| **Security Assessment** | Burp Suite · Nmap · Metasploit · Kali Linux · OWASP Top 10 · CVSS scoring · vulnerability reporting |
| **Governance and Risk** | ISO/IEC 27001 · NIST CSF · NIST SP 800-53 · risk assessment · incident response planning · policy writing |
| **Networking and Systems** | TCP/IP · DNS · HTTP/HTTPS · firewalls (FortiGate, Cisco Meraki) · VPNs · Windows · Linux · macOS |
| **Languages and Tools** | Python · Bash · PostgreSQL · regex · Git/GitHub |

---

## What’s Next

- Phase 2 of the Splunk lab: live authentication logs from a virtual machine I attack myself, with a rate-based detection and an alert tuned against a real baseline
- Cloud security fundamentals (AWS) after that

---

## Connect

**LinkedIn:** [linkedin.com/in/sampuran-gill](https://www.linkedin.com/in/sampuran-gill)
