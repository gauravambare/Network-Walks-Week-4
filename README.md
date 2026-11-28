🔐 Penetration Testing & Vulnerability Assessment

Week 04 | Cybersecurity Training | NetworkWalks

Welcome to my Week 04 cybersecurity project repository!

This project focuses on Penetration Testing and Vulnerability Assessment of the Mediroza General Hospital lab environment as part of my ongoing Cybersecurity and Ethical Hacking training with NetworkWalks.

The assessment involved network reconnaissance, port scanning, web application security testing, password auditing, and identifying potential sensitive data exposure.

---

🎯 Project Objectives

- Perform domain reconnaissance and information gathering.
- Identify open ports and running services.
- Assess web application authentication security.
- Investigate SQL injection vulnerabilities in the authorised lab environment.
- Examine exposed directories and database backups.
- Analyse potential security risks.
- Prepare a penetration testing report with remediation recommendations.

🛠️ Tools & Technologies Used

Tool| Purpose
Kali Linux| Cybersecurity testing environment
WHOIS| Domain information gathering
WhatWeb| Website technology identification
Nslookup| DNS lookup
cURL| HTTP response header analysis
Wafw00f| WAF detection
DNSRecon| DNS enumeration
Nmap / Zenmap| Network and port scanning
John the Ripper| Password auditing
PDF Hash Extractor| PDF hash extraction
Web Browser| Web application assessment

---

🔍 Activities Performed

1. Reconnaissance & Footprinting

- Collected domain registration information.
- Identified website technologies.
- Performed DNS enumeration.
- Analysed HTTP response headers.
- Investigated potential web application firewall protection.

2. Network Scanning

- Resolved the target IP address.
- Performed network scanning using Nmap and Zenmap.
- Identified open ports and running services.

3. Web Application Security Assessment

- Examined the patient portal authentication mechanism.
- Identified an SQL injection vulnerability in the authorised lab environment.
- Investigated potential exposure of confidential patient reports.

4. Password Auditing

- Extracted password hashes from encrypted PDF files.
- Explored password recovery using John the Ripper.
- Examined password security weaknesses.

5. Database Exposure Analysis

- Inspected the website's "robots.txt" file.
- Investigated an accessible directory listing.
- Identified an exposed SQL database backup.
- Examined employee and shareholder database information.

6. Risk Assessment & Reporting

- Documented identified vulnerabilities.
- Evaluated likelihood and potential impact.
- Prepared security recommendations.

---

⚠️ Key Security Findings

Vulnerability| Likelihood| Risk
Patient Portal SQL Injection| High| Critical
Insufficient Authentication Controls| High| Critical
Exposed Directory Information| High| Medium
Public Directory Listing| High| High
Exposed Database Backup| High| High
Potential Staff Account Information Exposure| Medium| High

Risk classifications are based on the findings documented in the assessment report.

---

🛡️ Security Recommendations

1. Implement parameterised SQL queries.
2. Apply proper server-side input validation.
3. Strengthen authentication and access controls.
4. Disable public directory browsing.
5. Remove database backups from public directories.
6. Store sensitive backups outside the public web root.
7. Monitor server access logs.
8. Protect confidential information through encryption and appropriate access controls.

---

📸 Project Screenshots

Assessment screenshots are organised in the "Screenshots/" directory.

Evidence categories:

- Patient portal and laboratory report assessment.
- PDF report and file exposure investigation.
- SQL database backup analysis.
- Employee and shareholder data exposure assessment.

Sensitive information must be redacted before any screenshots are published publicly.

📄 Project Report

The complete eight-page penetration testing report is available here:

📥 "View Penetration Testing Report (PDF)" (Penetration_Testing_Report.pdf)

---

📚 Key Learning Outcomes

- Practical experience with Kali Linux.
- Understanding domain reconnaissance and DNS enumeration.
- Learning network scanning and service discovery.
- Understanding SQL injection and authentication weaknesses.
- Exploring password auditing techniques.
- Identifying exposed directories and database backups.
- Developing vulnerability assessment and reporting skills.

---

🙏 Acknowledgement

Special thanks to NetworkWalks and Waqas Karim (CCIE) for providing the learning environment, practical exposure, and guidance throughout this cybersecurity training.

---

👨‍💻 Author

Gaurav Ambare

- Program: Cybersecurity Training – NetworkWalks
- Batch: B084-Networkwalks
- Week: 04
- Modules: M1 – Initial Access | M2 – Data Extraction | M3 – Attack | M4 – Pentest Report

🔗 "Connect with me on LinkedIn" (https://www.linkedin.com/in/gaurav-ambare-bb20a7321/)

---

⚖️ Disclaimer

This project was conducted for educational purposes within the scope of the assigned exercise. Testing was reported as authorised. The findings represent observations made during the assessment and do not guarantee that all vulnerabilities have been identified.

Learning. Testing. Securing. 🔐
