# 🔍 Vulnerability Assessment: Manual vs. Automated Analysis
### **A Comparative Study using OWASP Juice Shop**

This repository contains the full research and experimental results for the project **"Vulnerability Assessment: A comparative analysis of manual penetration testing versus automated scanning using OWASP ZAP"**. The study demonstrates the critical necessity of manual analysis in identifying complex logic flaws that automated tools often overlook.

---

## 🎯 Research Objectives
* To compare the effectiveness of **Manual Penetration Testing** versus **Automated Scanning** in identifying web vulnerabilities.
* To evaluate the performance of **Burp Suite** (Manual) and **OWASP ZAP** (Automated).
* To identify specific vulnerabilities, such as business logic flaws, that automated tools frequently fail to detect.

## 🛠️ Methodology & Tools
* **Target Application:** [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) (Local Docker Environment).
* **Automated Scanner:** OWASP ZAP (Active Scan).
* **Manual Testing:** Burp Suite Community Edition (Interception, Repeater).
* **Testing Type:** Black-box Testing.

---

## 📊 Experimental Results Summary

### **1. Automated Scanning (OWASP ZAP)**
* **Total Duration:** 2 minutes 52 seconds (210 requests).
* **Detection Breadth:** Identified 22 alerts, primarily surface-level issues.
* **Highest Severity:** **Medium** (Security Misconfigurations, Vulnerable JS Libraries).
* **Limitation:** Failed to identify deep Business Logic Flaws or critical exploits within Broken Access Control.

### **2. Manual Penetration Testing (Burp Suite)**
* **Total Duration:** ~10 minutes for two critical test cases.
* **Highest Severity:** **Critical**.
* **Key Findings:**
    * **A01: Broken Access Control (IDOR):** Successfully bypassed authorization to access other users' baskets via API manipulation.
    * **A05: Injection (SQLi):** Successfully bypassed login logic and gained full administrative access using a manual SQL payload (`' or 1=1 --`).

---

## 📈 Comparative Matrix

| Metric | Automated (OWASP ZAP) | Manual (Burp Suite) |
| :--- | :--- | :--- |
| **Total Duration** | 2 minutes 52 seconds | ~10 minutes (Total for 2 cases) |
| **Effort Required** | Low | High (Human Intelligence) |
| **Depth of Findings** | Low (Generic) | High (Logic/Deep Exploit) |
| **Highest Severity** | Medium | **Critical** |

---

## 💡 Technical Recommendation: The Hybrid Approach
The study concludes that a **Hybrid Security Testing Strategy** is the only way to achieve maximum security assurance. 
* **Automated Scanning:** Recommended for rapid identification of common vulnerabilities and integration into CI/CD pipelines.
* **Manual Testing:** Essential for final audit phases, specifically for critical modules like authentication and authorization.

---

## 👨‍💻 Author
**Sattaya Mingsanthia**
* Software Engineering (International Program), CAMT, Chiang Mai University

---
*Note: This research was conducted as part of the Network Security course, 2nd Semester / Academic Year 2025.*
