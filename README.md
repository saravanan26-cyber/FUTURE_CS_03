# 🔐 API Security Risk Analysis Project

> **Internship Project** | Cybersecurity / API Security Domain  
> **Target API:** DummyJSON (`https://dummyjson.com`)  
> **Status:** Completed ✅

---

## 📌 Project Overview

This project performs a comprehensive **API Security Risk Analysis** on the publicly available DummyJSON REST API. The analysis covers authentication flaws, authorization weaknesses, input validation gaps, rate limiting issues, sensitive data exposure, and verbose error handling — all documented in a professional security report suitable for internship submission.

---

## 🎯 Objectives

- Identify insecure API endpoints and data exposure risks
- Analyze authentication & authorization mechanisms (tokens, keys, access control)
- Detect missing rate-limiting or input validation gaps
- Document findings in a structured, business-friendly security report
- Propose actionable remediation strategies for each finding

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| **Postman** | API endpoint testing, collection management |
| **Browser DevTools** | Network tab inspection, header analysis |
| **VS Code** | Report writing, documentation |
| **curl** | Command-line API testing |
| **DummyJSON API** | Target public demo API |

---

## 💡 Why DummyJSON?

DummyJSON (`https://dummyjson.com`) was selected because:
- ✅ Fully public — no sign-up required for most endpoints
- ✅ Realistic structure — mimics real-world e-commerce APIs
- ✅ Has authentication endpoints — JWT token testing possible
- ✅ Exposes users, products, carts, orders — rich attack surface
- ✅ Beginner-friendly but professional enough for internship work
- ✅ Intentionally limited security — ideal for finding real issues

---

## 📂 Project Structure

```
API-Security-Risk-Analysis/
│── README.md                          ← You are here
│── report/
│   └── api_security_report.md         ← Full professional security report
│── postman_collection/
│   └── dummyjson_security_tests.json  ← Importable Postman collection
│── findings/
│   ├── findings_summary.md            ← All security findings
│   └── risk_matrix.md                 ← Risk severity classification
│── docs/
│   ├── methodology.md                 ← Testing methodology
│   └── screenshots_guide.md           ← Screenshot checklist
│── screenshots/                       ← (Add your Postman/DevTools screenshots here)
```

---

## 🔍 Testing Methodology

The security assessment followed the **OWASP API Security Top 10** framework:

1. **Endpoint Enumeration** — Discover all accessible routes
2. **Authentication Testing** — JWT token analysis, brute-force resistance
3. **Authorization Testing** — BOLA/IDOR checks, privilege escalation
4. **Input Validation** — SQL injection, XSS, oversized payloads
5. **Rate Limiting Analysis** — Request flooding checks
6. **Sensitive Data Exposure** — PII in responses, no HTTPS enforcement
7. **HTTP Methods Analysis** — Unintended method acceptance
8. **Error Handling Review** — Stack traces, verbose error messages

---

## 🚨 Findings Summary

| ID | Finding | Severity |
|----|---------|----------|
| F-01 | No Rate Limiting on Login Endpoint | 🔴 HIGH |
| F-02 | JWT Token Never Expires (Permanent Token) | 🔴 HIGH |
| F-03 | BOLA — Access Other Users' Data | 🔴 HIGH |
| F-04 | Verbose Error Messages Leak Server Info | 🟡 MEDIUM |
| F-05 | Excessive Data Exposure in User Objects | 🟡 MEDIUM |
| F-06 | No Input Validation on Search Endpoint | 🟡 MEDIUM |
| F-07 | Public Access to All User Accounts | 🟡 MEDIUM |
| F-08 | HTTP Methods Not Restricted | 🟠 LOW-MEDIUM |
| F-09 | No HTTPS Enforcement / Redirect | 🟡 MEDIUM |
| F-10 | Missing Security Headers | 🟠 LOW |

---

## 🧠 Skills Gained

- API security testing techniques (manual & automated)
- OWASP API Security Top 10 understanding
- JWT token analysis and authentication testing
- BOLA/IDOR vulnerability identification
- Rate limiting and brute-force protection analysis
- Writing professional security risk reports
- Postman collection creation and management
- curl command-line API testing
- Risk classification and business impact analysis
- Remediation strategy documentation

---

## 📈 Learning Outcomes

After completing this project, I am able to:
1. Conduct structured API security assessments independently
2. Use Postman to build organized security test collections
3. Identify OWASP Top 10 API vulnerabilities in real-world APIs
4. Communicate technical risks in business-friendly language
5. Write internship-grade security documentation and reports

---

## 📋 How to Use This Repository

1. **Read the report** → `report/api_security_report.md`
2. **Import Postman collection** → `postman_collection/dummyjson_security_tests.json`
3. **Review all findings** → `findings/findings_summary.md`
4. **Follow screenshot guide** → `docs/screenshots_guide.md`
5. **Add your screenshots** → `screenshots/` folder

---

## ⚠️ Disclaimer

> This project was conducted **solely for educational purposes** as part of a cybersecurity internship program. All tests were performed against the publicly available DummyJSON demo API, which is designed for testing. No unauthorized systems were accessed. All findings are documented ethically and responsibly.

---

*Project by: [Your Name] | Internship: Cybersecurity / API Security | Date: May 2026*
