🔐 Penetration Testing & Vulnerability Assessment

<p align="center">
  <strong>Week 04 | Cybersecurity & Ethical Hacking Training</strong><br>
  <strong>NetworkWalks | Batch B084</strong>
</p><p align="center">
  <img src="https://img.shields.io/badge/Domain-Cybersecurity-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Focus-Penetration%20Testing-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/Platform-Kali%20Linux-black?style=for-the-badge">
</p>📌 Project Overview

This repository documents my Week 04 hands-on project in Penetration Testing and Vulnerability Assessment, completed as part of my ongoing Cybersecurity and Ethical Hacking training with NetworkWalks.

The project involved assessing the security of the Mediroza General Hospital lab environment to identify potential vulnerabilities, investigate application security weaknesses, examine exposed directories, and analyse database exposure.

The assessment provided practical experience in understanding how security misconfigurations and application vulnerabilities can affect the confidentiality and integrity of sensitive information.

🎯 Objectives

- Perform domain reconnaissance and information gathering.
- Identify open ports and running network services.
- Examine web application authentication mechanisms.
- Identify SQL injection vulnerabilities in the authorised lab environment.
- Investigate exposed directories and database backups.
- Perform PDF password auditing.
- Evaluate security risks and document findings.
- Recommend appropriate security improvements.

🛠️ Tools & Technologies

Tool| Application
Kali Linux| Security testing environment
WHOIS| Domain information gathering
WhatWeb| Website technology identification
Nslookup| DNS lookup
cURL| HTTP header analysis
Wafw00f| WAF detection
DNSRecon| DNS enumeration
Nmap| Network and port scanning
Zenmap| Graphical network scanning
John the Ripper| Password auditing
PDF Hash Extractor| PDF hash extraction

🔍 Methodology & Activities

1. Reconnaissance & Footprinting

- Performed WHOIS lookups.
- Identified website technologies using WhatWeb.
- Conducted DNS enumeration.
- Analysed HTTP response headers using cURL.
- Investigated potential WAF protection.

2. Network Scanning & Discovery

- Resolved the target IP address.
- Performed network scanning using Nmap/Zenmap.
- Identified open ports and running services.
- Examined potential entry points for further assessment.

3. Web Application Security Assessment

- Examined the Patient Portal.
- Identified an SQL injection weakness during the authorised lab exercise.
- Investigated potential exposure of laboratory reports.

4. Password Security & Auditing

- Extracted hashes from encrypted PDF documents.
- Explored password auditing techniques.
- Used John the Ripper and password wordlists in the lab exercise.

5. Database Exposure Analysis

- Examined the website's "robots.txt" file.
- Investigated the exposed "/old/" directory.
- Identified an accessible SQL database backup.
- Examined employee and shareholder database information.

6. Risk Assessment & Reporting

- Documented identified security weaknesses.
- Evaluated potential impact and likelihood.
- Prepared security recommendations.
- Compiled the final penetration testing report.

⚠️ Key Findings

#| Identified Vulnerability| Likelihood| Impact
1| Patient Portal SQL Injection| High| Critical
2| Insufficient Authentication Controls| High| Critical
3| Exposed Directory Information| High| Medium
4| Public Directory Listing| High| High
5| Exposed Database Backup| High| High
6| Potential Staff Account Information Exposure| Medium| High

Risk ratings are based on the assessment documented in the project report.

🛡️ Security Recommendations

1. Implement parameterised SQL queries to prevent SQL injection.
2. Apply proper server-side input validation.
3. Strengthen authentication and access controls.
4. Disable public directory browsing.
5. Remove database backups from publicly accessible directories.
6. Store sensitive backups outside the public web root.
7. Monitor server logs for suspicious access.
8. Implement appropriate encryption and access restrictions for confidential information.

---


## 📸 Project Evidence & Screenshots

The following screenshots document the practical activities performed during the assessment.

### 1. Patient Portal – Laboratory Reports

![Patient Laboratory Reports](./Screenshots/patient1.png)

### 2. Patient Report – Evidence 01

![Patient Report 1](./Screenshots/patient2.png)

### 3. Patient Report – Evidence 02

![Patient Report 2](./Screenshots/patient3.png)

### 4. Exposed Directory Listing

![Directory Listing](./Screenshots/pdf_files.png)

### 5. Shareholder Database Analysis

![Shareholder Database](./Screenshots/shareholders.png)

### 6. SQL Database Backup Analysis

![SQL Database](./Screenshots/sql_db.png)

### 7. Employee Database Analysis

![Employee Database](./Screenshots/staff.png)


---

📄 Final Project Report

The complete penetration testing report includes:

- Project introduction and scope
- Tools and methodologies
- Activities performed across the assessment milestones
- Risk analysis
- Security recommendations
- Evidence collected
📥 [View Complete Penetration Testing Report (PDF)](./Penetration_Testing_Report.pdf)

📚 Key Learning Outcomes

Through this hands-on assessment, I gained practical exposure to:

- Network reconnaissance and DNS enumeration.
- Network scanning and service discovery.
- Web application security testing.
- SQL injection and authentication weaknesses.
- Password hash extraction and auditing.
- Database exposure investigation.
- Vulnerability assessment and risk analysis.
- Professional penetration testing documentation.

🙏 Acknowledgement

Special thanks to NetworkWalks and Waqas Karim (CCIE) for providing the learning environment, practical exposure, and valuable guidance throughout this cybersecurity training.

👨‍💻 Author

Gaurav Ambare

- Program: Cybersecurity Training – NetworkWalks
- Batch: B084-Networkwalks
- Project: Week 04 – Penetration Testing
- Modules: M1 – Initial Access | M2 – Data Extraction | M3 – Attack | M4 – Pentest Report

🔗 LinkedIn: "Connect with me" (https://www.linkedin.com/in/gaurav-ambare-bb20a7321/)

---

⚖️ Disclaimer

This project was conducted for educational purposes within the scope of the assigned exercise. Testing was reported as authorised. The findings represent observations made during the assessment and are not a guarantee that all vulnerabilities have been identified.

Learn • Analyse • Assess • Secure 🔐
