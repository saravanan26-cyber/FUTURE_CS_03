# API Security Testing Methodology

**Project:** DummyJSON API Security Assessment  
**Document Type:** Testing Methodology  
**Framework:** OWASP API Security Top 10 (2023)  
**Assessment Type:** Black-Box / Grey-Box Manual Security Testing  
**Testing Period:** May 2026  
**Version:** 1.0  
**Classification:** Confidential – Internship Project  

---

## Table of Contents

1. [Overview](#1-overview)
2. [Guiding Frameworks and Standards](#2-guiding-frameworks-and-standards)
3. [Assessment Approach](#3-assessment-approach)
4. [Tools and Environment](#4-tools-and-environment)
5. [Testing Phases](#5-testing-phases)
6. [OWASP API Top 10 Test Coverage](#6-owasp-api-top-10-test-coverage)
7. [Severity Rating System](#7-severity-rating-system)
8. [Data Handling and Ethics](#8-data-handling-and-ethics)
9. [Limitations and Constraints](#9-limitations-and-constraints)
10. [References](#10-references)

---

## 1. Overview

This document describes the security testing methodology applied during the API security assessment of the **DummyJSON REST API** (`https://dummyjson.com`). It explains the frameworks referenced, the testing approach selected, the tools deployed, the sequence of test phases executed, and the criteria used to score and classify findings.

The methodology was designed to be systematic, reproducible, and directly traceable to recognised industry standards. Every test performed maps to at least one category in the **OWASP API Security Top 10 (2023)**, ensuring comprehensive coverage of the most impactful API vulnerability classes known to the security community.

### Purpose of This Document

This methodology document serves three purposes:

- **Transparency** — it makes the testing approach auditable and reproducible by any reviewer.
- **Traceability** — it links each phase and test case to a specific OWASP category and finding.
- **Educational record** — it demonstrates structured security thinking as part of an internship deliverable.

---

## 2. Guiding Frameworks and Standards

The assessment was conducted in accordance with the following recognised security frameworks and guidance documents:

### 2.1 OWASP API Security Top 10 (2023)

The primary framework for this assessment. The OWASP API Security Top 10 defines the ten most critical API security risks based on data from the security community. Each risk category informed a dedicated test phase, and all findings map to one or more of these categories.

| ID | Category |
|----|----------|
| API1:2023 | Broken Object Level Authorization (BOLA) |
| API2:2023 | Broken Authentication |
| API3:2023 | Broken Object Property Level Authorization |
| API4:2023 | Unrestricted Resource Consumption / Rate Limiting |
| API5:2023 | Broken Function Level Authorization |
| API6:2023 | Unrestricted Access to Sensitive Business Flows |
| API7:2023 | Server-Side Request Forgery (SSRF) |
| API8:2023 | Security Misconfiguration |
| API9:2023 | Improper Inventory Management |
| API10:2023 | Unsafe Consumption of APIs |

### 2.2 OWASP Testing Guide (OTG) v4.2

Provided specific, technique-level guidance for individual test cases including authentication testing, session management analysis, input validation fuzzing, and HTTP method enumeration.

### 2.3 NIST SP 800-115 — Technical Guide to Information Security Testing

Used to define the structured testing lifecycle: planning, discovery, attack simulation, and reporting. Informed the sequencing of test phases and the documentation standards applied to each finding.

### 2.4 OWASP Risk Rating Methodology

Applied to score each finding on **Likelihood** and **Impact** axes, producing the composite severity rating reported in each finding entry. Ensures risk scores are consistent, defensible, and comparable across findings.

### 2.5 Common Weakness Enumeration (CWE)

Each finding is tagged with the most applicable CWE identifier to provide a standardised technical classification that integrates with industry vulnerability databases and tooling.

---

## 3. Assessment Approach

### 3.1 Testing Modes

This assessment used two complementary testing modes across different phases:

**Black-Box Testing**
Testing performed without any prior knowledge of the system's internals, authenticated credentials, or source code. Simulates an external, unauthenticated attacker. Used in the Reconnaissance, Unauthenticated Baseline, and Header Analysis phases.

**Grey-Box Testing**
Testing performed with a valid set of user credentials obtained through the API's standard authentication flow. Simulates an authenticated but low-privilege user attempting to exceed their authorisation. Used in the BOLA/IDOR, Brute-Force, and Input Validation phases.

### 3.2 Testing Philosophy

The assessment followed three core principles:

**Principle 1 — Test the weakest assumption first.** Begin with no credentials and establish precisely what an anonymous actor can access before escalating to authenticated testing. This prevents authenticated testing from masking unauthenticated exposure.

**Principle 2 — Chain findings logically.** Individual vulnerabilities may appear low-severity in isolation but become high-severity when chained. For example, verbose error messages (F-05) directly amplify the impact of missing brute-force protection (F-03). The methodology explicitly considers inter-finding dependencies.

**Principle 3 — Document evidence before analysis.** Raw responses, status codes, and header outputs are captured and preserved before any analysis or scoring is performed. This ensures findings rest on objective evidence rather than assumption.

### 3.3 Scope Boundaries

| In Scope | Out of Scope |
|----------|-------------|
| REST API endpoints under `https://dummyjson.com` | Underlying server infrastructure and hosting |
| Authentication and token handling | DNS, CDN, and network-layer configuration |
| Authorization and access control logic | Third-party dependencies and libraries |
| Input validation and error responses | Client-side web application code |
| HTTP method behaviour and CORS | DDoS or destructive load testing |
| Response headers and security posture | Social engineering or phishing simulation |

---

## 4. Tools and Environment

### 4.1 Testing Tools

| Tool | Category | How It Was Used |
|------|----------|----------------|
| **Postman** | API Client | Crafting and sending structured HTTP requests; managing authentication tokens; organising test cases into collections; inspecting response bodies and headers |
| **Browser DevTools** | Inspection | Capturing live network traffic; inspecting request/response headers in browser context; analysing CORS behaviour; examining cookies and storage |
| **curl** | CLI Client | Scripted and automated testing; header manipulation; sending non-standard HTTP methods; rapid repetition for brute-force and rate-limit simulation |
| **Manual Analysis** | Technique | Logic flaw identification; IDOR enumeration by ID manipulation; response comparison for error message differentiation; JWT structure inspection |

### 4.2 Testing Environment

| Parameter | Value |
|-----------|-------|
| Operating System | Linux / macOS |
| Network | Standard internet connection (no proxy interception) |
| Target Base URL | `https://dummyjson.com` |
| Transport Security | HTTPS (TLS enforced by target) |
| API Format | RESTful JSON |
| Authentication Mechanism | JWT Bearer Token via `POST /auth/login` |

### 4.3 Credentials Used

A single standard user account was used for all authenticated grey-box testing phases. Credentials were obtained via the DummyJSON public documentation and used solely for authorisation testing — no attempt was made to escalate to administrative or privileged roles.

---

## 5. Testing Phases

The assessment was executed in five sequential phases. Each phase builds on the results of the prior phase, ensuring that later tests are informed by earlier discoveries.

```
┌─────────────────────────────────────────────────────┐
│  Phase 1: Reconnaissance & Discovery                │
│  Objective: Map the API surface                     │
└───────────────────────┬─────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────┐
│  Phase 2: Authentication & Authorization Testing    │
│  Objective: Test access control at all levels       │
└───────────────────────┬─────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────┐
│  Phase 3: Input Validation & Injection Testing      │
│  Objective: Probe input handling and error logic    │
└───────────────────────┬─────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────┐
│  Phase 4: Transport & Configuration Review          │
│  Objective: Evaluate HTTP security posture          │
└───────────────────────┬─────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────┐
│  Phase 5: Documentation & Risk Scoring              │
│  Objective: Classify, score, and report findings    │
└─────────────────────────────────────────────────────┘
```

---

### Phase 1 — Reconnaissance and Discovery

**Objective:** Build a complete map of the API's endpoints, supported methods, data structures, and authentication requirements before any active testing begins.

**OWASP Relevance:** API9:2023 (Improper Inventory Management) — discovery establishes whether endpoints are properly catalogued and access-controlled.

#### Test Steps

**Step 1.1 — Endpoint Enumeration**

Reviewed the publicly available DummyJSON documentation to catalogue all resource endpoints, their supported HTTP methods, required parameters, and documented response structures.

```bash
# Probe root for resource index
curl -s https://dummyjson.com/ | jq .
```

**Step 1.2 — Response Structure Analysis**

Sent baseline requests to each endpoint to observe response schemas, field names, and data types returned. This established the full data surface exposed by each endpoint.

```bash
# Sample user resource response structure
curl -s https://dummyjson.com/users/1 | jq 'keys'

# Sample product resource
curl -s https://dummyjson.com/products/1 | jq 'keys'
```

**Step 1.3 — Endpoint Inventory**

Compiled the following endpoint inventory from reconnaissance:

| Resource | Endpoint Pattern | Methods Observed |
|----------|-----------------|-----------------|
| Authentication | `/auth/login` | POST |
| Users | `/users` | GET |
| User by ID | `/users/{id}` | GET |
| Products | `/products` | GET |
| Product by ID | `/products/{id}` | GET |
| Carts | `/carts/{id}` | GET |
| Posts | `/posts` | GET |

**Outputs:** Complete endpoint inventory; baseline response schemas for all resources; identification of fields containing PII or sensitive data.

---

### Phase 2 — Authentication and Authorization Testing

**Objective:** Determine whether the API correctly enforces authentication requirements and whether authorization controls prevent users from accessing resources they do not own.

**OWASP Relevance:** API1:2023 (BOLA), API2:2023 (Broken Authentication), API4:2023 (Rate Limiting), API6:2023 (Sensitive Business Flows).

#### Test Steps

**Step 2.1 — Unauthenticated Baseline**

Sent requests to all endpoints without any Authorization header to establish exactly which resources are accessible anonymously.

```bash
# Test unauthenticated access to user list
curl -s https://dummyjson.com/users | jq '.users | length'

# Test unauthenticated access to specific user
curl -s https://dummyjson.com/users/1 | jq '{id, email, ssn, bank}'
```

*Expected outcome (secure):* 401 Unauthorized  
*Observed outcome:* 200 OK with full user records including SSN and bank details → **Finding F-01**

**Step 2.2 — Authentication Flow Analysis**

Obtained a valid JWT by authenticating through the standard login flow. Decoded and inspected the token structure, algorithm, claims, and expiry.

```bash
# Obtain JWT
TOKEN=$(curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"emilys","password":"emilyspass"}' | jq -r '.accessToken')

# Decode JWT payload (base64)
echo $TOKEN | cut -d'.' -f2 | base64 -d 2>/dev/null | jq .
```

Inspected: algorithm (`alg`), expiry (`exp`), claims included in payload, and whether PII was embedded in the token body.

**Step 2.3 — Object Level Authorization (BOLA/IDOR)**

While authenticated as User 1, systematically requested resources belonging to other users by manipulating the `{id}` path parameter. Tested both single lookups and sequential enumeration.

```bash
# Attempt to access User 2's data while authenticated as User 1
curl -s https://dummyjson.com/users/2 \
  -H "Authorization: Bearer $TOKEN" | jq '{id, firstName, email}'

# Sequential enumeration across user IDs
for i in $(seq 1 10); do
  echo "--- User $i ---"
  curl -s https://dummyjson.com/users/$i \
    -H "Authorization: Bearer $TOKEN" | jq '{id, firstName, email}'
done

# Cross-user cart access
curl -s https://dummyjson.com/carts/2 \
  -H "Authorization: Bearer $TOKEN"
```

*Expected outcome (secure):* 403 Forbidden for resources not owned by the authenticated user  
*Observed outcome:* 200 OK for all user IDs → **Finding F-02**

**Step 2.4 — Brute-Force Resistance Testing**

Submitted large volumes of failed login requests in rapid succession to determine whether any throttling, lockout, or challenge mechanism was triggered.

```bash
# 50 sequential failed attempts — observe for 429, delays, or lockout
for i in $(seq 1 50); do
  RESPONSE=$(curl -s -o /dev/null -w "%{http_code}" \
    -X POST https://dummyjson.com/auth/login \
    -H "Content-Type: application/json" \
    -d "{\"username\":\"emilys\",\"password\":\"wrongpass$i\"}")
  echo "Attempt $i: HTTP $RESPONSE"
  sleep 0.1
done

# 20 concurrent requests — observe for rate limit signals
for i in $(seq 1 20); do
  curl -s -X POST https://dummyjson.com/auth/login \
    -H "Content-Type: application/json" \
    -d '{"username":"emilys","password":"badpassword"}' &
done
wait
```

*Expected outcome (secure):* 429 Too Many Requests after threshold; increasing delay or lockout  
*Observed outcome:* Consistent 400 responses with no throttling at any volume → **Finding F-03**

**Step 2.5 — Global Rate Limit Testing**

Tested whether any API endpoint enforced rate limits on high-volume anonymous or authenticated request traffic.

```bash
# 100 concurrent requests to a data endpoint
for i in $(seq 1 100); do
  curl -s -o /dev/null -w "%{http_code} " \
    https://dummyjson.com/products &
done
wait

# Check response headers for rate-limit indicators
curl -s -I https://dummyjson.com/products | grep -i "ratelimit\|x-rate\|retry"
```

*Expected outcome (secure):* Rate limit headers present; 429 responses after threshold  
*Observed outcome:* All 100 requests returned 200; no rate limit headers present → **Finding F-04**

---

### Phase 3 — Input Validation and Error Message Testing

**Objective:** Determine whether the API validates input correctly and whether error responses expose information useful to an attacker.

**OWASP Relevance:** API2:2023 (Broken Authentication), API3:2023 (Object Property Authorization), API8:2023 (Misconfiguration), API10:2023 (Unsafe Consumption).

#### Test Steps

**Step 3.1 — Username Enumeration via Error Messages**

Compared server responses for login attempts using a non-existent username versus a valid username with an incorrect password. Differences in response body or status code indicate an enumeration oracle.

```bash
# Attempt 1: Non-existent username
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"__nonexistent_user_xyz__","password":"anypassword"}'

# Attempt 2: Valid username, wrong password
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"emilys","password":"wrongpassword"}'
```

*Expected outcome (secure):* Identical response body and status code for both scenarios  
*Observed outcome:* Distinct messages returned (`"User not found"` vs `"Invalid credentials"`) → **Finding F-05**

**Step 3.2 — Injection Payload Testing**

Submitted payloads containing SQL injection syntax, special characters, and script fragments to observe whether the server sanitises inputs or processes them unsafely.

```bash
# SQL injection-style payload in username
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "'\'' OR 1=1--", "password": "test"}'

# NoSQL injection attempt
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": {"$gt": ""}, "password": {"$gt": ""}}'

# Script injection in username field
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "<script>alert(1)</script>", "password": "test"}'
```

**Step 3.3 — Boundary and Type Validation Testing**

Submitted inputs with incorrect data types, missing required fields, and extreme values to observe validation behaviour.

```bash
# Oversized string input (10,000 characters)
LONG=$(python3 -c "print('A' * 10000)")
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"username\": \"$LONG\", \"password\": \"test\"}"

# Wrong data type (integer where string expected)
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": 99999, "password": true}'

# Missing required field
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username": "emilys"}'

# Empty body
curl -s -X POST https://dummyjson.com/auth/login \
  -H "Content-Type: application/json" \
  -d '{}'
```

*Expected outcome (secure):* 400 Bad Request with generic validation error for all malformed inputs  
*Observed outcome:* Inputs processed without explicit validation rejection; inconsistent error responses → **Finding F-06**

---

### Phase 4 — Transport Security and Configuration Review

**Objective:** Assess the API's HTTP-level security posture including method restrictions, CORS policy, and security response headers.

**OWASP Relevance:** API8:2023 (Security Misconfiguration).

#### Test Steps

**Step 4.1 — HTTP Method Enumeration**

Tested each endpoint with a range of HTTP methods — both standard and non-standard — to determine which are accepted and whether dangerous methods are enabled.

```bash
# Enumerate allowed methods via OPTIONS
curl -s -X OPTIONS https://dummyjson.com/users -v 2>&1 \
  | grep -iE "allow:|access-control-allow-methods"

# Test TRACE method (Cross-Site Tracing risk)
curl -s -X TRACE https://dummyjson.com/users -v

# Test arbitrary non-standard method
curl -s -X FOOBAR https://dummyjson.com/users -v

# Verify DELETE on read-only resource
curl -s -X DELETE https://dummyjson.com/users/1 -v
```

**Step 4.2 — CORS Policy Analysis**

Examined the `Access-Control-Allow-Origin` and related CORS headers to determine whether cross-origin access is appropriately restricted.

```bash
# Simulate cross-origin request from arbitrary domain
curl -s -X OPTIONS https://dummyjson.com/users \
  -H "Origin: https://evil-attacker.com" \
  -H "Access-Control-Request-Method: GET" -v 2>&1 \
  | grep -i "access-control"
```

*Expected outcome (secure):* CORS restricted to specific trusted origins  
*Observed outcome:* `Access-Control-Allow-Origin: *` wildcard returned → **Finding F-07**

**Step 4.3 — Security Header Inspection**

Captured full response headers from multiple endpoints and systematically compared against the list of recommended security headers.

```bash
# Full header inspection
curl -s -I https://dummyjson.com/users

# Check for specific security headers
curl -s -I https://dummyjson.com/users | grep -iE \
  "strict-transport-security|content-security-policy|\
x-content-type-options|x-frame-options|\
referrer-policy|permissions-policy|server"

# Verify HTTPS enforcement / HSTS
curl -s -I http://dummyjson.com/users 2>&1 | grep -i "location\|strict"
```

Evaluated headers against the following checklist:

| Header | Expected Value |
|--------|---------------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains; preload` |
| `Content-Security-Policy` | `default-src 'none'` (or appropriate policy) |
| `X-Content-Type-Options` | `nosniff` |
| `X-Frame-Options` | `DENY` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | Feature restrictions defined |
| `Server` | Absent or redacted |

*Observed outcome:* All six security headers absent; `Server` header present and disclosing technology stack → **Finding F-08**

---

### Phase 5 — Documentation and Risk Scoring

**Objective:** Consolidate all observations into structured findings, apply consistent severity ratings, and produce deliverable reports.

#### Step 5.1 — Finding Classification

Each observation was evaluated against the following criteria to determine whether it qualifies as a reportable finding:

- Is the behaviour a deviation from security best practice or an applicable standard?
- Is it reproducible with consistent results?
- Does it have a plausible technical or business impact?
- Can it be attributed to a specific OWASP API Top 10 category and CWE?

#### Step 5.2 — Severity Scoring

Each finding was scored using the OWASP Risk Rating Methodology across two dimensions:

**Likelihood Factors**
- Ease of discovery (is the vulnerability obvious or requires effort to find?)
- Ease of exploitation (does exploitation require special tools or skills?)
- Awareness (is this vulnerability class widely known?)
- Intrusion detection (is exploitation likely to be detected?)

**Impact Factors**
- Confidentiality impact (what data could be exposed?)
- Integrity impact (could data be modified or corrupted?)
- Availability impact (could service be disrupted?)
- Financial and reputational consequences

The composite score determines the severity tier as defined in Section 7.

#### Step 5.3 — Evidence Preservation

For each finding, the following evidence was captured before documentation:

- Raw HTTP request (method, URL, headers, body)
- Raw HTTP response (status code, headers, body)
- Reproduction steps verified at least twice
- Any automated test output (loop results, concurrent request summaries)

#### Step 5.4 — Report Production

Findings were documented in three deliverables:

| Deliverable | Purpose |
|-------------|---------|
| `api_security_report.md` | Full assessment report with all findings, methodology, and recommendations |
| `findings_summary.md` | Condensed per-finding reference with impacts and recommendations |
| `methodology.md` | This document — standalone methodology reference |

---

## 6. OWASP API Top 10 Test Coverage

The table below maps each OWASP API Security Top 10 category to the test steps performed and findings identified.

| OWASP ID | Category | Test Steps Performed | Findings |
|----------|----------|---------------------|----------|
| **API1:2023** | Broken Object Level Authorization | 2.1 (Unauthenticated baseline), 2.3 (BOLA/IDOR enumeration) | F-01, F-02 |
| **API2:2023** | Broken Authentication | 2.2 (Auth flow), 2.4 (Brute-force), 3.1 (Error messages) | F-03, F-05 |
| **API3:2023** | Broken Object Property Level Authorization | 3.2 (Injection), 3.3 (Type validation) | F-06 |
| **API4:2023** | Unrestricted Resource Consumption | 2.4 (Brute-force), 2.5 (Rate limits) | F-03, F-04 |
| **API5:2023** | Broken Function Level Authorization | 4.1 (Method testing) | No finding |
| **API6:2023** | Unrestricted Access to Sensitive Flows | 2.4 (Login flood), 2.5 (Scraping) | F-03, F-04 |
| **API7:2023** | Server-Side Request Forgery | Not in scope for this assessment | Not tested |
| **API8:2023** | Security Misconfiguration | 4.1 (Methods), 4.2 (CORS), 4.3 (Headers) | F-07, F-08 |
| **API9:2023** | Improper Inventory Management | 1.1–1.3 (Reconnaissance) | No finding |
| **API10:2023** | Unsafe Consumption of APIs | 3.2–3.3 (Input validation) | F-06 |

---

## 7. Severity Rating System

All findings are rated using a two-axis model combining **Likelihood** of exploitation and **Impact** of successful exploitation, following the OWASP Risk Rating Methodology.

### Severity Tiers

| Severity | Score | Colour | Criteria |
|----------|-------|--------|----------|
| **Critical** | 9.0 – 10.0 | 🔴 | Trivially exploitable; severe, potentially irreversible impact on data, system integrity, or regulatory standing |
| **High** | 7.0 – 8.9 | 🟠 | Readily exploitable with common tools; significant impact on confidentiality, integrity, or availability |
| **Medium** | 4.0 – 6.9 | 🟡 | Exploitable under certain conditions or with moderate attacker skill; meaningful but bounded impact |
| **Low** | 1.0 – 3.9 | 🔵 | Limited exploitability or impact; primarily a defense-in-depth or compliance concern |

### Likelihood Scoring Criteria

| Factor | Low (1–3) | Medium (4–6) | High (7–9) |
|--------|-----------|-------------|------------|
| Discovery effort | Requires active research | Moderately obvious | Immediately obvious |
| Exploitation complexity | Requires custom tooling | Standard tools sufficient | No tools needed |
| Authentication required | Authenticated, high-privilege | Authenticated, low-privilege | Unauthenticated |
| Detection likelihood | Easily detected | May be detected | Unlikely to be detected |

### Impact Scoring Criteria

| Factor | Low (1–3) | Medium (4–6) | High (7–9) |
|--------|-----------|-------------|------------|
| Data exposure | Non-sensitive metadata | Internal data | PII, financial, regulated data |
| Scope of exposure | Single record | Multiple records | All records / full database |
| Regulatory consequence | None | Potential investigation | Mandatory notification |
| Operational impact | None | Service degradation | Service unavailability |

---

## 8. Data Handling and Ethics

### 8.1 Ethical Scope

All testing was conducted exclusively against the **DummyJSON** public demo API, which is specifically designed and published for developer testing purposes. No credentials, data, or techniques were used against any production system or system not intended for public testing.

### 8.2 No Destructive Testing

No destructive test cases were executed. Specifically excluded were: sustained denial-of-service load generation, data modification attempts on persistent records, credential cracking against live hash stores, and any test designed to cause system unavailability.

### 8.3 Data Minimisation

All PII observed during testing (names, email addresses, SSNs, bank details from DummyJSON's synthetic dataset) was used solely as evidence of vulnerability and was not retained, shared, or processed beyond the scope of this assessment report.

### 8.4 Responsible Disclosure

As DummyJSON is a public demo API maintained for educational use, formal vulnerability disclosure was not applicable. In a real production assessment, all findings would be communicated to the API owner through agreed responsible disclosure channels prior to publication.

---

## 9. Limitations and Constraints

| Limitation | Impact on Assessment |
|-----------|---------------------|
| **Demo API design** | DummyJSON may expose data intentionally for testing purposes; some behaviours may not reflect genuine security failures in the target's production intent |
| **No source code access** | Input validation and backend logic could only be inferred from responses; server-side controls invisible to black-box testing may exist |
| **No SSRF testing** | API7:2023 (Server-Side Request Forgery) was not in scope due to the absence of endpoints accepting server-side URL parameters |
| **No authenticated privilege escalation** | Testing was conducted with standard user credentials only; admin-level endpoints and function-level authorization were not fully evaluated |
| **No automated scanner** | DAST tooling (e.g., OWASP ZAP, Burp Suite) was not used; coverage is limited to manually crafted test cases |
| **Single test environment** | Testing was performed from a single IP address and network; behaviour may differ from other origins or under different traffic conditions |

---

## 10. References

| Reference | URL |
|-----------|-----|
| OWASP API Security Top 10 (2023) | https://owasp.org/API-Security/ |
| OWASP Testing Guide v4.2 | https://owasp.org/www-project-web-security-testing-guide/ |
| NIST SP 800-115 | https://csrc.nist.gov/publications/detail/sp/800-115/final |
| OWASP Risk Rating Methodology | https://owasp.org/www-community/OWASP_Risk_Rating_Methodology |
| CWE/SANS Top 25 | https://cwe.mitre.org/top25/ |
| Mozilla HTTP Security Headers | https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers |
| JWT Best Practices (RFC 8725) | https://datatracker.ietf.org/doc/html/rfc8725 |
| OWASP Cheat Sheet — REST Security | https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html |
| DummyJSON API Documentation | https://dummyjson.com/docs |

---

*This methodology document is a companion to the API Security Assessment Report and Findings Summary produced as part of the same internship project. All testing described herein was conducted in a controlled educational environment against a publicly available demo API.*

**Document Version:** 1.0 · **Date:** May 2026 · **Classification:** Confidential – Internship Project
