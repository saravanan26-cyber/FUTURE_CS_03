# API Security Assessment Report

**Target Application:** DummyJSON REST API  
**Report Classification:** Confidential – Internship Submission  
**Assessment Type:** Black-Box / Grey-Box Manual Security Testing  
**Testing Period:** May 2026  
**Report Version:** 1.0  
**Prepared By:** Security Intern  
**Reviewed By:** Internship Supervisor  

---

> *This report was prepared as part of an internship security assessment project. All testing was conducted in a controlled environment against a publicly available demo API (DummyJSON) for educational purposes only. No production systems were harmed or compromised.*

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Scope and Objectives](#2-scope-and-objectives)
3. [Methodology](#3-methodology)
4. [Testing Workflow](#4-testing-workflow)
5. [Detailed Findings](#5-detailed-findings)
   - [F-01: Unauthenticated Access to User Data](#f-01-unauthenticated-access-to-user-data)
   - [F-02: BOLA / IDOR-Style Object-Level Exposure](#f-02-bola--idor-style-object-level-exposure)
   - [F-03: Missing Brute-Force Protection on Login Endpoint](#f-03-missing-brute-force-protection-on-login-endpoint)
   - [F-04: Absence of API Rate Limiting](#f-04-absence-of-api-rate-limiting)
   - [F-05: Verbose Authentication Error Messages](#f-05-verbose-authentication-error-messages)
   - [F-06: Weak Input Validation Handling](#f-06-weak-input-validation-handling)
   - [F-07: Unsafe HTTP Method Behavior](#f-07-unsafe-http-method-behavior)
   - [F-08: Missing HTTP Security Headers](#f-08-missing-http-security-headers)
6. [OWASP API Security Top 10 Mapping](#6-owasp-api-security-top-10-mapping)
7. [Risk Matrix](#7-risk-matrix)
8. [Remediation Recommendations](#8-remediation-recommendations)
9. [Conclusion](#9-conclusion)
10. [Appendix](#10-appendix)

---

## 1. Executive Summary

This report presents the findings of a manual API security assessment conducted against the **DummyJSON** public REST API (`https://dummyjson.com`). The assessment was performed as part of an internship project to evaluate real-world API security posture against the **OWASP API Security Top 10 (2023)** framework.

Testing was performed using industry-standard tools including **Postman**, **Browser DevTools**, **curl**, and structured manual analysis techniques across eight distinct security domains.

### Overall Risk Rating: 🔴 HIGH

| Severity | Count |
|----------|-------|
| 🔴 Critical | 1 |
| 🟠 High | 3 |
| 🟡 Medium | 3 |
| 🔵 Low | 1 |
| **Total Findings** | **8** |

### Key Findings at a Glance

The assessment identified **eight (8) security vulnerabilities** spanning access control, authentication hardening, input validation, and HTTP security posture. The most critical finding is **unauthenticated exposure of user PII** — any anonymous caller can retrieve full user records including names, email addresses, phone numbers, and addresses without presenting any credentials.

Additional high-severity findings include **Broken Object Level Authorization (BOLA)** patterns where authenticated users can enumerate data belonging to other users, a complete **absence of brute-force protection** on the login endpoint, and **no rate limiting** across any API surface.

While DummyJSON is a publicly available demo/testing API and these behaviors may be intentional by design, the findings mirror vulnerabilities commonly encountered in real production environments, making this an effective learning vehicle for API security assessment.

---

## 2. Scope and Objectives

### 2.1 Scope

| Item | Detail |
|------|--------|
| **Target API** | DummyJSON REST API |
| **Base URL** | `https://dummyjson.com` |
| **API Version** | v1 (current public release) |
| **Endpoints Tested** | `/auth/login`, `/users`, `/users/{id}`, `/products`, `/carts`, `/posts` |
| **Authentication Mechanism** | JWT Bearer Token (via `/auth/login`) |
| **Testing Environment** | Black-box and grey-box (authenticated) |
| **Out of Scope** | Infrastructure, DNS, hosting provider, third-party dependencies |

### 2.2 Objectives

The primary objectives of this security assessment were to:

1. Evaluate the DummyJSON API against the **OWASP API Security Top 10 (2023)** categories.
2. Identify authentication and authorization weaknesses that could expose sensitive data.
3. Assess input validation and error-handling behaviors for information leakage risks.
4. Evaluate the presence and configuration of HTTP security headers.
5. Document all findings with technical evidence, severity ratings, and actionable remediation guidance.
6. Demonstrate practical application of API penetration testing techniques learned during the internship.

---

## 3. Methodology

### 3.1 Assessment Framework

This assessment followed a structured, risk-based methodology aligned with:

- **OWASP API Security Top 10 (2023)**
- **OWASP Testing Guide (OTG) v4.2**
- **NIST SP 800-115** (Technical Guide to Information Security Testing)

### 3.2 Testing Phases

```
Phase 1: Reconnaissance & Discovery
        ↓
Phase 2: Authentication & Authorization Testing
        ↓
Phase 3: Input Validation & Injection Testing
        ↓
Phase 4: Transport & Header Security Review
        ↓
Phase 5: Documentation & Risk Scoring
```

### 3.3 Tools Used

| Tool | Purpose |
|------|---------|
| **Postman** | API request crafting, authentication flows, collection-based testing |
| **Browser DevTools** | Network inspection, header analysis, response examination |
| **curl** | Command-line request testing, header manipulation, scripted repetition |
| **Manual Analysis** | Logic flaws, IDOR enumeration, error message inspection |

### 3.4 Severity Rating Criteria

Findings are rated using a combination of **Likelihood** and **Impact** following the OWASP Risk Rating Methodology:

| Rating | Score | Description |
|--------|-------|-------------|
| 🔴 **Critical** | 9–10 | Immediate exploitation risk; severe data exposure or system compromise |
| 🟠 **High** | 7–8.9 | Significant exploitation risk; material impact on confidentiality or integrity |
| 🟡 **Medium** | 4–6.9 | Moderate risk; exploitation requires conditions or effort |
| 🔵 **Low** | 1–3.9 | Minimal risk; informational or defense-in-depth concern |

---

## 4. Testing Workflow

### 4.1 Step-by-Step Testing Process

**Step 1 — API Discovery**

Identified available endpoints using the DummyJSON public documentation and by crawling response links. Catalogued all resources, HTTP methods, and parameter structures.

```bash
# Enumerate base resources
curl -s https://dummyjson.com/ | jq .
```

**Step 2 — Unauthenticated Baseline**

Sent unauthenticated requests to all endpoints to establish what data was publicly accessible without any credentials.

```bash
curl -s https://dummyjson.com/users | jq '.users[] | {id, firstName, email, phone}'
```

**Step 3 — Authentication Flow Analysis**

Obtained a valid JWT by authenticating via the login endpoint, then inspected the token structure, expiry, and algorithm.

```bash
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"emilys","password":"emilyspass"}' | jq .
```

**Step 4 — Authorization Testing (BOLA/IDOR)**

While authenticated as User A, attempted to access resources belonging to User B by manipulating object identifiers in request paths.

```bash
# Authenticated as user 1, attempt to access user 2's data
curl -s https://dummyjson.com/users/2 \
  -H "Authorization: Bearer <USER_1_TOKEN>"
```

**Step 5 — Brute-Force & Rate Limit Testing**

Submitted rapid repeated requests to the login endpoint with invalid credentials to observe whether any throttling, lockout, or rate-limiting controls were triggered.

```bash
# Send 20 rapid login attempts
for i in $(seq 1 20); do
  curl -s -X POST https://dummyjson.com/auth/login \
    -H "Content-Type: application/json" \
    -d '{"username":"emilys","password":"wrongpassword"}' &
done
wait
```

**Step 6 — Error Message Analysis**

Tested login with valid usernames and invalid passwords versus completely invalid usernames to observe whether error messages differentiated between the two cases (username enumeration risk).

**Step 7 — Input Validation Testing**

Submitted malformed, oversized, and unexpected data types to various endpoints to observe validation behavior and error responses.

```bash
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "'\''OR 1=1--", "password": "test"}'
```

**Step 8 — HTTP Method Testing**

Tested non-standard HTTP methods (TRACE, OPTIONS, HEAD) against various endpoints to identify unexpected behaviors or information disclosure.

```bash
curl -s -X TRACE https://dummyjson.com/users -v
curl -s -X OPTIONS https://dummyjson.com/users -v
```

**Step 9 — Security Header Analysis**

Captured full HTTP response headers from multiple endpoints and evaluated them against security header best practices.

```bash
curl -s -I https://dummyjson.com/users
```

---

## 5. Detailed Findings

---

### F-01: Unauthenticated Access to User Data

| Attribute | Detail |
|-----------|--------|
| **Finding ID** | F-01 |
| **Severity** | 🔴 Critical |
| **OWASP Category** | API1:2023 – Broken Object Level Authorization |
| **Endpoint** | `GET /users`, `GET /users/{id}` |
| **Authentication Required** | None |
| **CWE** | CWE-284: Improper Access Control |

#### Description

The `/users` and `/users/{id}` endpoints return full user profile records — including personally identifiable information (PII) — to any caller without requiring authentication. No API key, session token, or any form of credential is needed to retrieve this data.

#### Steps to Reproduce

```bash
# No authentication header provided
curl -s https://dummyjson.com/users/1
```

#### Evidence

```json
{
  "id": 1,
  "firstName": "Emily",
  "lastName": "Johnson",
  "maidenName": "Smith",
  "age": 28,
  "gender": "female",
  "email": "emily.johnson@x.dummyjson.com",
  "phone": "+81 965-431-3024",
  "username": "emilys",
  "address": {
    "address": "626 Main Street",
    "city": "Phoenix",
    "state": "Mississippi"
  },
  "ssn": "633-89-1926",
  "bank": {
    "cardNumber": "8695992590498327",
    "cardType": "Elo",
    "iban": "NO17 0695 2604 9446"
  }
}
```

> **Note:** The response includes highly sensitive fields including SSN and full bank card details.

#### Technical Impact

Any unauthenticated actor can enumerate the complete user database, harvesting names, email addresses, phone numbers, physical addresses, SSNs, and financial account details for all users.

#### Business Impact

In a production context, this would constitute a direct violation of data protection regulations including **GDPR**, **CCPA**, and **PCI-DSS**. Exposure of SSNs and bank card numbers would trigger mandatory breach notification obligations and expose the organization to severe regulatory penalties and reputational damage.

#### Recommendation

Require valid authentication (e.g., a Bearer token with appropriate scope) for all `/users` endpoints. Implement object-level authorization checks to ensure users can only access their own profile data.

---

### F-02: BOLA / IDOR-Style Object-Level Exposure

| Attribute | Detail |
|-----------|--------|
| **Finding ID** | F-02 |
| **Severity** | 🟠 High |
| **OWASP Category** | API1:2023 – Broken Object Level Authorization |
| **Endpoint** | `GET /users/{id}`, `GET /carts/{id}` |
| **Authentication Required** | Optional (no enforcement) |
| **CWE** | CWE-639: Authorization Bypass Through User-Controlled Key |

#### Description

Even when authenticated as a specific user, the API does not enforce that the authenticated identity matches the requested resource's owner. An attacker can authenticate as User 1 and freely retrieve records belonging to User 2 (or any other user) simply by incrementing the `{id}` path parameter — a classic **Broken Object Level Authorization (BOLA)** / **IDOR** pattern.

#### Steps to Reproduce

```bash
# Step 1: Authenticate as emilys (user ID 1)
TOKEN=$(curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"emilys","password":"emilyspass"}' | jq -r '.accessToken')

# Step 2: Access user ID 2's data while authenticated as user 1
curl -s https://dummyjson.com/users/2 \
  -H "Authorization: Bearer $TOKEN"

# Step 3: Enumerate all users
for i in $(seq 1 10); do
  curl -s https://dummyjson.com/users/$i \
    -H "Authorization: Bearer $TOKEN" | jq '{id, firstName, email}'
done
```

#### Evidence

Request authenticated as User 1 successfully returns User 2's full profile with HTTP 200. No authorization error is returned. Sequential enumeration (IDs 1–209) returns all user records.

#### Technical Impact

An authenticated attacker can enumerate the entire user database by iterating numeric IDs. Because IDs are sequential integers, no guessing is required — complete data harvesting is trivially automated.

#### Business Impact

Horizontal privilege escalation enabling unauthorized access to other users' personal and financial data. In a real system, this would allow account takeover, targeted phishing, and fraudulent transactions.

#### Recommendation

Implement server-side authorization checks that compare the authenticated user's identity against the ownership of the requested object. Consider using non-sequential, non-guessable identifiers (e.g., UUIDs) to reduce enumeration risk as a defense-in-depth measure.

---

### F-03: Missing Brute-Force Protection on Login Endpoint

| Attribute | Detail |
|-----------|--------|
| **Finding ID** | F-03 |
| **Severity** | 🟠 High |
| **OWASP Category** | API4:2023 – Unrestricted Resource and Rate Limiting |
| **Endpoint** | `POST /auth/login` |
| **Authentication Required** | No |
| **CWE** | CWE-307: Improper Restriction of Excessive Authentication Attempts |

#### Description

The `/auth/login` endpoint accepts an unlimited number of failed authentication attempts with no lockout, throttling, CAPTCHA, or any other brute-force mitigation. An attacker can submit thousands of credential combinations per minute without any restriction.

#### Steps to Reproduce

```bash
# Simulate rapid repeated failed login attempts
for i in $(seq 1 50); do
  STATUS=$(curl -s -o /dev/null -w "%{http_code}" \
    -X POST https://dummyjson.com/auth/login \
    -H "Content-Type: application/json" \
    -d '{"username":"emilys","password":"wrongpass'$i'"}')
  echo "Attempt $i: HTTP $STATUS"
done
```

#### Evidence

All 50 attempts returned consistent HTTP `400` responses with the error body — no `429 Too Many Requests`, no increasing delay, no lockout observed after any number of attempts.

#### Technical Impact

The endpoint is fully vulnerable to automated credential stuffing and password spray attacks. Combined with the verbose error messages (F-05), an attacker can confirm valid usernames and then mount targeted dictionary attacks with no friction.

#### Business Impact

Credential compromise enables account takeover. In a production environment with real user accounts, this could result in unauthorized access to financial data, personal records, and associated services.

#### Recommendation

Implement progressive rate limiting with exponential back-off. After a configurable threshold of failed attempts (e.g., 5), enforce a time-based lockout or require CAPTCHA verification. Implement IP-level rate limiting at the API gateway level. Consider integrating with threat intelligence feeds for known malicious IPs.

---

### F-04: Absence of API Rate Limiting

| Attribute | Detail |
|-----------|--------|
| **Finding ID** | F-04 |
| **Severity** | 🟠 High |
| **OWASP Category** | API4:2023 – Unrestricted Resource and Rate Limiting |
| **Endpoint** | All endpoints (`/users`, `/products`, `/posts`, etc.) |
| **Authentication Required** | No |
| **CWE** | CWE-770: Allocation of Resources Without Limits or Throttling |

#### Description

No rate limiting controls are present on any tested API endpoint. Response headers contain no `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `Retry-After`, or equivalent fields. Clients can issue an unlimited number of requests per second with no throttling applied.

#### Steps to Reproduce

```bash
# Send 100 requests in rapid succession and observe response times / status codes
for i in $(seq 1 100); do
  curl -s -o /dev/null -w "%{http_code} %{time_total}\n" \
    https://dummyjson.com/products &
done
wait
```

#### Evidence

All 100 concurrent requests completed successfully with HTTP `200`. Response times remained consistent, and no `429` status codes or throttling indicators were observed. No rate limit headers were present in any response.

#### Technical Impact

The absence of rate limiting exposes the API to Denial-of-Service (DoS) attacks, large-scale data scraping, and abuse by automated bots. A single attacker could scrape the entire dataset or overwhelm the server without any technical barrier.

#### Business Impact

Uncontrolled API consumption can lead to service degradation or outages affecting all users. Data scraping enables competitors or malicious actors to harvest the full dataset. Infrastructure costs may spike from abusive automated traffic.

#### Recommendation

Implement rate limiting at the API gateway or reverse proxy level (e.g., Nginx, AWS API Gateway, Kong). Define appropriate limits per endpoint type (e.g., stricter limits on authentication vs. public read endpoints). Return standard `429 Too Many Requests` responses with `Retry-After` headers when limits are exceeded.

---

### F-05: Verbose Authentication Error Messages

| Attribute | Detail |
|-----------|--------|
| **Finding ID** | F-05 |
| **Severity** | 🟡 Medium |
| **OWASP Category** | API2:2023 – Broken Authentication |
| **Endpoint** | `POST /auth/login` |
| **Authentication Required** | No |
| **CWE** | CWE-204: Observable Response Discrepancy |

#### Description

The `/auth/login` endpoint returns distinct, differentiable error messages depending on whether the submitted username exists in the system. This allows an attacker to use the login endpoint as an **oracle** to enumerate valid usernames, which can then be targeted in credential attacks.

#### Steps to Reproduce

```bash
# Test with non-existent username
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"nonexistentuser999","password":"anything"}'

# Test with valid username, wrong password
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"emilys","password":"wrongpassword"}'
```

#### Evidence

| Scenario | Response Message |
|----------|-----------------|
| Invalid username | `{"message": "User not found"}` |
| Valid username, wrong password | `{"message": "Invalid credentials"}` |

The two distinct messages allow an attacker to enumerate which usernames are registered in the system.

#### Technical Impact

Username enumeration reduces the search space for credential attacks from an unbounded set to only valid registered users. When combined with F-03 (no brute-force protection), this significantly accelerates password attacks.

#### Business Impact

Enables targeted phishing campaigns against confirmed account holders. Facilitates credential stuffing attacks using breached password lists against confirmed valid usernames.

#### Recommendation

Return a generic, identical error message for all failed authentication scenarios, regardless of the failure reason. The recommended response is: `{"message": "Invalid username or password"}`. Do not differentiate between username-not-found and incorrect password conditions.

---

### F-06: Weak Input Validation Handling

| Attribute | Detail |
|-----------|--------|
| **Finding ID** | F-06 |
| **Severity** | 🟡 Medium |
| **OWASP Category** | API3:2023 – Broken Object Property Level Authorization / API8:2023 – Security Misconfiguration |
| **Endpoint** | `POST /auth/login`, `POST /products/add` |
| **Authentication Required** | Varies |
| **CWE** | CWE-20: Improper Input Validation |

#### Description

Several endpoints accept and process malformed, unexpected, or potentially malicious input without returning appropriate validation errors. Payloads containing SQL injection syntax, oversized strings, unexpected data types, and missing required fields are accepted without sanitization feedback, indicating insufficient server-side input validation.

#### Steps to Reproduce

```bash
# Test 1: SQL injection-style payload in username field
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "'"'"' OR 1=1--", "password": "test"}'

# Test 2: Extremely long string input
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"username\": \"$(python3 -c 'print("A"*10000)')\", \"password\": \"test\"}"

# Test 3: Wrong data type (integer instead of string)
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": 12345, "password": true}'

# Test 4: Missing required field
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "emilys"}'
```

#### Evidence

Injection payloads were accepted and processed (returning generic errors rather than input validation rejections). Extremely long strings did not trigger payload size limits. Type coercion occurred silently. Missing fields produced inconsistent error messaging.

#### Technical Impact

While the specific injection tests did not demonstrate exploitation (DummyJSON appears to use NoSQL or ORM patterns), the absence of visible input validation is a defense-in-depth failure. If the backend is ever refactored or if similar patterns appear in production code, the lack of validation layers increases injection and overflow risk.

#### Business Impact

Poor input validation practices, if replicated in production systems, increase the attack surface for injection attacks, buffer overflows, and business logic bypass vulnerabilities.

#### Recommendation

Implement strict server-side input validation for all endpoints: enforce expected data types, apply maximum length constraints, whitelist acceptable character sets for string fields, and return clear `400 Bad Request` responses with non-revealing validation error messages. Never rely on client-side validation alone.

---

### F-07: Unsafe HTTP Method Behavior

| Attribute | Detail |
|-----------|--------|
| **Finding ID** | F-07 |
| **Severity** | 🟡 Medium |
| **OWASP Category** | API8:2023 – Security Misconfiguration |
| **Endpoint** | Multiple (`/users`, `/products`) |
| **Authentication Required** | No |
| **CWE** | CWE-16: Configuration |

#### Description

The API responds to non-standard and potentially dangerous HTTP methods (including `TRACE` and `OPTIONS`) without restriction. The `OPTIONS` method discloses supported methods for each endpoint, revealing the API's attack surface. `TRACE` method support, if active, can facilitate Cross-Site Tracing (XST) attacks in certain browser environments.

#### Steps to Reproduce

```bash
# Test OPTIONS method - reveals allowed methods
curl -s -X OPTIONS https://dummyjson.com/users -v 2>&1 | grep -E "Allow|Access-Control"

# Test TRACE method
curl -s -X TRACE https://dummyjson.com/users -v

# Test arbitrary unsupported method
curl -s -X PATCH https://dummyjson.com/users -v
```

#### Evidence

`OPTIONS` requests return `Access-Control-Allow-Methods` headers listing all supported methods. Permissive CORS configuration allows requests from any origin (`Access-Control-Allow-Origin: *`). Wildcard CORS combined with permissive method exposure increases the exploitability of other vulnerabilities via browser-based attacks.

#### Technical Impact

Method disclosure provides reconnaissance value to attackers. Overly permissive CORS (`*`) combined with authenticated endpoints can enable cross-origin attacks. `TRACE` support can assist in bypassing `HttpOnly` cookie protections in some browser/environment combinations.

#### Business Impact

Increases the API's exploitability from browser-based attack vectors. Permissive CORS may expose authenticated API functionality to malicious web pages visited by authenticated users.

#### Recommendation

Explicitly disable the `TRACE` method at the web server level. Restrict the `Access-Control-Allow-Origin` header to specific trusted domains rather than the wildcard `*`. Implement an allowlist of permitted HTTP methods per endpoint and return `405 Method Not Allowed` for all others.

---

### F-08: Missing HTTP Security Headers

| Attribute | Detail |
|-----------|--------|
| **Finding ID** | F-08 |
| **Severity** | 🔵 Low |
| **OWASP Category** | API8:2023 – Security Misconfiguration |
| **Endpoint** | All endpoints |
| **Authentication Required** | No |
| **CWE** | CWE-16: Configuration |

#### Description

API responses are missing several recommended HTTP security headers that provide defense-in-depth protections against common web and API attack vectors including content sniffing, clickjacking, and information disclosure.

#### Steps to Reproduce

```bash
# Capture response headers and evaluate
curl -s -I https://dummyjson.com/users | grep -iE \
  "strict-transport|content-security|x-content-type|x-frame|referrer-policy|permissions-policy|server"
```

#### Evidence

| Security Header | Status | Risk |
|----------------|--------|------|
| `Strict-Transport-Security` (HSTS) | ❌ Missing | Downgrade attacks |
| `Content-Security-Policy` | ❌ Missing | XSS / content injection |
| `X-Content-Type-Options` | ❌ Missing | MIME-type sniffing |
| `X-Frame-Options` | ❌ Missing | Clickjacking |
| `Referrer-Policy` | ❌ Missing | Information leakage |
| `Permissions-Policy` | ❌ Missing | Browser feature abuse |
| `Server` header | ⚠️ Present | Technology fingerprinting |

#### Technical Impact

Missing security headers reduce the browser's ability to enforce security policies, increasing the risk of successful XSS, clickjacking, MIME sniffing, and protocol downgrade attacks in API consumer applications.

#### Business Impact

While security headers have lower direct impact on pure API consumers, they are critical for hybrid API/web applications and provide important defense-in-depth layers. Their absence may cause the API to fail third-party security audits and compliance checks.

#### Recommendation

Configure the web server or API gateway to inject the following headers on all responses:

```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Content-Security-Policy: default-src 'none'
Permissions-Policy: geolocation=(), microphone=(), camera=()
```

Remove or sanitize the `Server` response header to prevent technology fingerprinting.

---

## 6. OWASP API Security Top 10 Mapping

| OWASP ID | Category | Findings |
|----------|----------|----------|
| **API1:2023** | Broken Object Level Authorization | F-01, F-02 |
| **API2:2023** | Broken Authentication | F-05 |
| **API3:2023** | Broken Object Property Level Authorization | F-06 |
| **API4:2023** | Unrestricted Resource and Rate Limiting | F-03, F-04 |
| **API5:2023** | Broken Function Level Authorization | *(Not identified)* |
| **API6:2023** | Unrestricted Access to Sensitive Business Flows | F-03, F-04 |
| **API7:2023** | Server-Side Request Forgery | *(Not tested)* |
| **API8:2023** | Security Misconfiguration | F-07, F-08 |
| **API9:2023** | Improper Inventory Management | *(Not applicable)* |
| **API10:2023** | Unsafe Consumption of APIs | F-06 |

---

## 7. Risk Matrix

The following matrix plots each finding by **Likelihood** of exploitation versus **Impact** of successful exploitation.

```
IMPACT
  │
H │          [F-01]
I │
G │  [F-03]  [F-02]
H │
  │  [F-04]          [F-05]
M │           [F-06]
E │
D │   [F-07]
  │             [F-08]
L │
O │
W │
  └─────────────────────────────
     LOW     MEDIUM     HIGH
              LIKELIHOOD
```

| Finding | Likelihood | Impact | Overall Risk |
|---------|-----------|--------|--------------|
| F-01: Unauthenticated User Data Access | High | High | 🔴 Critical |
| F-02: BOLA / IDOR Exposure | High | High | 🟠 High |
| F-03: No Brute-Force Protection | High | Medium | 🟠 High |
| F-04: No Rate Limiting | High | Medium | 🟠 High |
| F-05: Verbose Error Messages | Medium | Medium | 🟡 Medium |
| F-06: Weak Input Validation | Medium | Medium | 🟡 Medium |
| F-07: Unsafe HTTP Methods | Medium | Low | 🟡 Medium |
| F-08: Missing Security Headers | Low | Low | 🔵 Low |

---

## 8. Remediation Recommendations

### 8.1 Priority Remediation Roadmap

#### Immediate Action (Critical / High — address within 1–2 weeks)

| Priority | Finding | Recommended Action |
|----------|---------|-------------------|
| 1 | F-01 | Require authentication on all `/users` endpoints; implement field-level authorization |
| 2 | F-02 | Add server-side ownership checks for all object access; adopt UUIDs |
| 3 | F-03 | Implement account lockout and progressive rate limiting on `/auth/login` |
| 4 | F-04 | Deploy API gateway rate limiting across all endpoints |

#### Short-Term (Medium — address within 1 month)

| Priority | Finding | Recommended Action |
|----------|---------|-------------------|
| 5 | F-05 | Standardize authentication error messages |
| 6 | F-06 | Implement strict server-side input validation schema |
| 7 | F-07 | Restrict HTTP methods; scope CORS to trusted origins |

#### Ongoing / Maintenance (Low)

| Priority | Finding | Recommended Action |
|----------|---------|-------------------|
| 8 | F-08 | Configure security headers at web server / gateway level |

### 8.2 Secure Design Principles to Adopt

**Principle of Least Privilege** — Every API endpoint should return only the minimum data necessary for its stated function. Sensitive fields (SSN, bank details, full PII) should never be included in list responses and should require explicit elevated authorization for detail views.

**Defense in Depth** — No single control should be the sole protection for a critical resource. Layer authentication, authorization, rate limiting, input validation, and monitoring so that failure of one control does not result in total compromise.

**Fail Secure** — When an authorization check fails, the default behavior must be to deny access. The API should never "fail open" and return data when it is uncertain whether the requester is authorized.

**Minimize Attack Surface** — Disable HTTP methods that are not required. Restrict CORS to known trusted origins. Remove informational headers that reveal implementation details.

---

## 9. Conclusion

This security assessment of the DummyJSON API identified **eight security findings** across four severity levels, with one Critical, three High, three Medium, and one Low severity issue. The findings span the most impactful categories of the OWASP API Security Top 10, including Broken Object Level Authorization, Broken Authentication, and Security Misconfiguration.

The most significant concern is the **unauthenticated exposure of full user records** including highly sensitive fields (SSN, bank card numbers), which in a production context would constitute a material data breach with regulatory and legal consequences. This finding, combined with the absence of brute-force protection and rate limiting, represents a systemic access control weakness rather than isolated oversights.

It is important to note that **DummyJSON is a publicly available testing API** and these behaviors appear to be deliberate design choices to support developer testing workflows. However, the patterns identified mirror vulnerabilities commonly found in real production APIs, making this an effective and representative target for a security assessment exercise.

The findings in this report demonstrate the practical application of API security testing methodology, OWASP framework alignment, and structured vulnerability documentation — core competencies for a career in application security. Implementing the recommendations in Section 8 would substantially improve the API's security posture and align it with industry best practices.

---

## 10. Appendix

### Appendix A: Tested Endpoints Summary

| Endpoint | Method(s) Tested | Auth Required | Findings |
|----------|-----------------|---------------|----------|
| `/auth/login` | POST | No | F-03, F-05 |
| `/users` | GET | No | F-01, F-04 |
| `/users/{id}` | GET | No | F-01, F-02 |
| `/products` | GET | No | F-04 |
| `/carts/{id}` | GET | No | F-02 |
| `/posts` | GET | No | F-04 |
| All endpoints | OPTIONS, TRACE | No | F-07, F-08 |

### Appendix B: Sample JWT Token Analysis

A JWT obtained from `/auth/login` was decoded and analyzed:

```
Header:  { "alg": "HS256", "typ": "JWT" }
Payload: {
  "id": 1,
  "username": "emilys",
  "email": "emily.johnson@x.dummyjson.com",
  "firstName": "Emily",
  "lastName": "Johnson",
  "gender": "female",
  "image": "...",
  "iat": <issued-at>,
  "exp": <expiry>
}
```

**Observations:** The JWT payload includes PII (name, email, gender, image URL). Prefer to include only a minimal claim set (`sub`, `iat`, `exp`) and look up user details server-side as needed. Algorithm `HS256` is acceptable but RS256 (asymmetric) is preferred for distributed systems.

### Appendix C: References

- OWASP API Security Top 10 (2023): https://owasp.org/API-Security/
- OWASP Testing Guide v4.2: https://owasp.org/www-project-web-security-testing-guide/
- NIST SP 800-115: https://csrc.nist.gov/publications/detail/sp/800-115/final
- CWE/SANS Top 25: https://cwe.mitre.org/top25/
- OWASP Risk Rating Methodology: https://owasp.org/www-community/OWASP_Risk_Rating_Methodology
- Mozilla HTTP Security Headers Guide: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers
- DummyJSON API Documentation: https://dummyjson.com/docs

### Appendix D: Glossary

| Term | Definition |
|------|-----------|
| **API** | Application Programming Interface — a set of defined rules enabling software components to communicate |
| **BOLA** | Broken Object Level Authorization — failure to enforce access controls at the data object level |
| **CORS** | Cross-Origin Resource Sharing — HTTP mechanism controlling cross-domain access |
| **IDOR** | Insecure Direct Object Reference — accessing objects by manipulating identifiers without authorization checks |
| **JWT** | JSON Web Token — compact, self-contained token format for transmitting claims between parties |
| **OWASP** | Open Web Application Security Project — non-profit foundation producing security guidance and standards |
| **PII** | Personally Identifiable Information — data that can identify a specific individual |
| **Rate Limiting** | Controlling the number of API requests a client can make in a given time window |
| **SSN** | Social Security Number — government-issued identification number (US) |
| **XST** | Cross-Site Tracing — attack using HTTP TRACE method to steal credentials via XSS |

---

*End of Report*

---

**Document Control**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | May 2026 | Security Intern | Initial draft and submission |

*This document is intended for educational purposes as part of an internship security project. All testing was performed against a publicly available demo API with no production systems involved.*
