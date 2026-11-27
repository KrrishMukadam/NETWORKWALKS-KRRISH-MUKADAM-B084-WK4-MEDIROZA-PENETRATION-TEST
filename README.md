
# 🛡️ Mediroza Hospital – Penetration Testing Project

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-blue)
![Project](https://img.shields.io/badge/Project-Penetration_Testing-red)
![Internship](https://img.shields.io/badge/Internship-Networkwalks-orange)
![Week](https://img.shields.io/badge/Week-04-green)
![Platform](https://img.shields.io/badge/Platform-Kali_Linux-black)

## 👨‍💻 Project Information

| Parameter | Details |
|---|---|
| Pentester | Krrish Mukadam |
| Organization | Networkwalks |
| Batch | B084 |
| Internship | Cybersecurity Internship |
| Project | Mediroza Hospital Security Assessment |
| Week | Week 04 |
| Date | 27 November 2026 |
| Category | Web Application Security |

---

## 📌 Project Overview

This project was prepared as part of the Week 04
Cybersecurity Internship at Networkwalks.

The project focuses on assessing the security of the
Mediroza General Hospital web application, particularly
its patient portal, authentication mechanisms, report
access controls and PDF document protection.

The assessment documents potential security weaknesses,
their impact on confidentiality and recommended
remediation measures.

---

## 🎯 Project Objectives

- Understand web application penetration testing.
- Assess authentication security.
- Identify potential SQL injection vulnerabilities.
- Understand the risks of broken access control.
- Evaluate PDF password protection.
- Analyze sensitive information exposure.
- Document security findings with evidence.
- Recommend appropriate security improvements.

---

## 🛠️ Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security assessment environment |
| Nmap | Network and service assessment |
| Web Browser | Web application interface review |
| PDF Security Audit Tool | Document protection assessment |
| PDF Reader | Document verification |
| GitHub | Project documentation |

---

## 📂 Project Milestones

| Milestone | Description |
|---|---|
| M1 | Initial Access Assessment |
| M2 | Data Extraction Risk Assessment |
| M3 | Data Exposure Assessment |
| M4 | Penetration Testing Report |

---

## 🔍 Milestone 1 – Initial Access Assessment

### Application Interface Review

The hospital homepage and patient portal were reviewed
to understand the application structure and its
authentication boundary.

### Evidence 1 – Network Assessment

![Network Assessment](screenshots/01-network-assessment.png)

### Evidence 2 – Hospital Homepage

![Hospital Homepage](screenshots/02-homepage.png)

### Evidence 3 – Patient Portal

![Patient Portal](screenshots/03-patient-portal.png)

### Security Observation

A potential SQL injection and authentication bypass
weakness was reported in the login workflow.

The finding requires further validation by the
authorized system owner.

---

## 📁 Milestone 2 – Data Extraction Risk Assessment

The report interface displayed three encrypted
pathology PDF documents.

The assessment highlighted the importance of
server-side authentication and record-level
authorization when handling confidential documents.

### Evidence 4 – Reports Dashboard

![Reports Dashboard](screenshots/04-reports-dashboard.png)

### Observations

- The portal displayed three pathology reports.
- The PDF documents were password protected.
- Document access controls require further validation.
- Sensitive information must be protected against
  unauthorized access.

---

## 🔐 Milestone 3 – Data Exposure Assessment

The protection of three encrypted PDF documents
was assessed.

The documented results indicated that predictable
passwords weakened the effectiveness of document
encryption.

### Document Assessment Summary

| Document | Encryption | Audit Result |
|---|---|---|
| Report 1 | Enabled | Weak password identified |
| Report 2 | Enabled | Weak password identified |
| Report 3 | Enabled | Weak password identified |

### Evidence 5 – Report 1 Security Assessment

![Report 1](screenshots/05-report1-redacted.png)

### Evidence 6 – Report 2 Security Assessment

![Report 2](screenshots/06-report2-redacted.png)

### Evidence 7 – Report 3 Security Assessment

![Report 3](screenshots/07-report3-redacted.png)

> Only sanitized evidence should be published.
> Passwords, hashes, patient identities and medical
> information must remain confidential.

---

## 📊 Vulnerability Summary

| ID | Vulnerability | Severity |
|---|---|---|
| F-01 | Potential SQL Injection / Authentication Bypass | High |
| F-02 | Sensitive Document Exposure | High |
| F-03 | Weak PDF Password Protection | Medium |

All severity ratings are provisional.

---

## 🚨 Risk Analysis

### F-01 – Potential SQL Injection

Unsafe processing of user input may compromise
the application's authentication mechanism.

**Potential Impact:**

- Authentication bypass.
- Unauthorized application access.
- Potential database confidentiality risks.

### F-02 – Sensitive Document Exposure

Insufficient access controls may expose confidential
medical documents to unauthorized users.

**Potential Impact:**

- Patient privacy violations.
- Confidential information exposure.
- Regulatory and legal consequences.
- Reputational damage.

### F-03 – Weak PDF Password Protection

Predictable passwords reduce the effectiveness
of encrypted document protection.

**Potential Impact:**

- Unauthorized document access.
- Loss of confidentiality.
- Increased risk of sensitive information exposure.

---

## 🛡️ Recommended Remediation

### Authentication Security

- Implement parameterized SQL queries.
- Validate user input on the server side.
- Apply secure authentication mechanisms.
- Follow the principle of least privilege.

### Access Control

- Implement role-based access control.
- Verify authorization for every document request.
- Store sensitive documents outside the public web root.
- Implement secure, short-lived download links.

### Document Security

- Use strong and unique document passwords.
- Avoid predictable password patterns.
- Implement secure document access management.
- Protect confidential information using encryption.

### Monitoring and Prevention

- Maintain application security logs.
- Monitor suspicious access attempts.
- Conduct regular security assessments.
- Apply security patches and updates.
- Establish an incident response procedure.

---

## 📈 Risk Assessment Summary

| Risk Level | Number of Findings |
|---|---|
| Critical | 0 |
| High | 2 |
| Medium | 1 |
| Low | 0 |
| Total | 3 |

---

## 📄 Milestone 4 – Penetration Testing Report

The final report documents:

- Executive Summary
- Scope and Authorization
- Assessment Methodology
- Security Findings
- Screenshot Evidence
- Risk Analysis
- Recommended Remediation
- Learning Outcomes
- Conclusion

### Project Report

[View Penetration Testing Report](reports/Mediroza_Week4_Redacted.pdf)

---

## 📚 Learning Outcomes

Through this project, I developed an understanding of:

- Web application security assessment.
- SQL injection and authentication risks.
- Broken access control.
- Sensitive data exposure.
- Password security and encryption.
- Vulnerability classification.
- Risk assessment and remediation.
- Professional penetration testing documentation.
- Responsible handling of confidential evidence.

---

## 📁 Repository Structure

    Mediroza-Pentest-Project/
    |
    |-- README.md
    |
    |-- reports/
    |   |-- Mediroza_Week4_Redacted.pdf
    |
    |-- screenshots/
        |-- 01-network-assessment.png
        |-- 02-homepage.png
        |-- 03-patient-portal.png
        |-- 04-reports-dashboard.png
        |-- 05-report1-redacted.png
        |-- 06-report2-redacted.png
        |-- 07-report3-redacted.png

---

## ✅ Conclusion

The Mediroza Hospital security assessment highlighted
the importance of secure authentication, proper
authorization and strong document protection.

The reported findings demonstrate how multiple
security weaknesses may increase the risk of
confidential information exposure.

Implementing the recommended security controls
can help improve application security and protect
sensitive patient information.

---

## ⚠️ Ethical and Legal Disclaimer

This project was documented for educational purposes
as part of the Networkwalks Cybersecurity Internship.

Authorization was reported in the source documentation
but has not been independently verified.

The findings do not establish the full extent of
database access or confirm an actual data breach.

Security testing must only be conducted with explicit
permission from the system owner.

Confidential records, credentials and sensitive
technical evidence must not be published.

---

## 👨‍💻 Author

**Krrish Mukadam**

- Computer Science Student
- Cybersecurity Enthusiast
- Networkwalks Cybersecurity Intern
- Batch: B084

🔗 [LinkedIn Profile](https://www.linkedin.com/in/krrish-mukadam-473265371/)

---

## 🙏 Acknowledgement

Thanks to Networkwalks for providing cybersecurity
training and practical learning opportunities.

---

⭐ Thank you for visiting this repository!
