# API Security Risk Analysis — Findings Summary

**Target:** DummyJSON REST API (`https://dummyjson.com`)  
**Framework:** OWASP API Security Top 10 (2023)  
**Report Date:** May 2026  
**Classification:** Confidential – Internship Project  

---

## Findings Overview

| ID | Title | Severity | OWASP Category | Status |
|----|-------|----------|----------------|--------|
| F-01 | Unauthenticated Access to User Data | 🔴 Critical | API1:2023 – BOLA | Open |
| F-02 | BOLA / IDOR-Style Object-Level Exposure | 🟠 High | API1:2023 – BOLA | Open |
| F-03 | Missing Brute-Force Protection on Login | 🟠 High | API4:2023 – Rate Limiting | Open |
| F-04 | Absence of API Rate Limiting | 🟠 High | API4:2023 – Rate Limiting | Open |
| F-05 | Verbose Authentication Error Messages | 🟡 Medium | API2:2023 – Broken Auth | Open |
| F-06 | Weak Input Validation Handling | 🟡 Medium | API8:2023 – Misconfiguration | Open |
| F-07 | Unsafe HTTP Method Behavior | 🟡 Medium | API8:2023 – Misconfiguration | Open |
| F-08 | Missing HTTP Security Headers | 🔵 Low | API8:2023 – Misconfiguration | Open |

**Total Findings: 8** — Critical: 1 · High: 3 · Medium: 3 · Low: 1

---

## Detailed Findings

---

### F-01 — Unauthenticated Access to User Data

| Field | Detail |
|-------|--------|
| **Severity** | 🔴 Critical |
| **OWASP** | API1:2023 – Broken Object Level Authorization |
| **CWE** | CWE-284: Improper Access Control |
| **Endpoint** | `GET /users`, `GET /users/{id}` |
| **Likelihood** | High |
| **Impact** | High |

#### Description

The `/users` and `/users/{id}` endpoints return complete user profile records — including highly sensitive PII — to any caller without requiring authentication. No API key, Bearer token, session credential, or any other form of identity verification is required. Response payloads include full names, email addresses, phone numbers, physical addresses, Social Security Numbers (SSNs), and bank card details.

#### Technical Impact

Any unauthenticated actor on the internet can issue a single `GET` request to retrieve an individual user record, or paginate through the `/users` endpoint to harvest the entire user database. Because user IDs are sequential integers, automated enumeration requires no guessing — a simple loop from ID 1 to the maximum known ID retrieves all records. The exposure includes fields of the highest sensitivity class: SSNs and full card numbers.

#### Business Impact

In a production context, this finding would constitute a **reportable data breach** under GDPR, CCPA, and PCI-DSS. Mandatory notification obligations would apply. Regulatory penalties for SSN and financial data exposure can be severe. Beyond regulatory consequence, the reputational damage from public disclosure of a full user database — including financial credentials — would be material and long-lasting.

#### Recommendation

Require a valid, scoped Bearer token for all `/users` endpoints. Enforce object-level ownership checks on the server so that authenticated users can only retrieve their own profile. Apply the principle of data minimization: list endpoints should return only non-sensitive fields (e.g., ID and display name); sensitive fields should require explicit elevated authorization and audit logging on each access.

---

### F-02 — BOLA / IDOR-Style Object-Level Exposure

| Field | Detail |
|-------|--------|
| **Severity** | 🟠 High |
| **OWASP** | API1:2023 – Broken Object Level Authorization |
| **CWE** | CWE-639: Authorization Bypass Through User-Controlled Key |
| **Endpoint** | `GET /users/{id}`, `GET /carts/{id}` |
| **Likelihood** | High |
| **Impact** | High |

#### Description

Even when a valid authentication token is presented, the API performs no check to confirm that the authenticated user is the owner of the requested resource. A user authenticated as identity A can freely retrieve records belonging to identity B by substituting a different numeric ID in the request path. This is a textbook **Broken Object Level Authorization (BOLA)** vulnerability, also known as an Insecure Direct Object Reference (IDOR).

#### Technical Impact

Any authenticated user can enumerate all other user records and their associated data (carts, order history, personal details) by iterating the `{id}` path parameter. Because IDs are sequential integers starting from 1, complete enumeration is trivially automated with a single loop. No special privilege, exploit, or knowledge of another user's identity is required — only a valid session token.

#### Business Impact

Horizontal privilege escalation enabling unauthorized access to other users' personal and financial data. In a live system, this would permit account takeover preparation, targeted phishing using harvested personal details, unauthorized access to purchase history and financial records, and potential fraud facilitation.

#### Recommendation

Implement server-side authorization checks that compare the resource's owner ID against the authenticated caller's identity on every request. Reject requests for resources the caller does not own with `403 Forbidden` — never `404`, which would confirm the resource exists. As a defense-in-depth measure, replace sequential integer IDs with non-guessable UUIDs to reduce enumeration viability even if authorization logic fails.

---

### F-03 — Missing Brute-Force Protection on Login Endpoint

| Field | Detail |
|-------|--------|
| **Severity** | 🟠 High |
| **OWASP** | API4:2023 – Unrestricted Resource and Rate Limiting |
| **CWE** | CWE-307: Improper Restriction of Excessive Authentication Attempts |
| **Endpoint** | `POST /auth/login` |
| **Likelihood** | High |
| **Impact** | Medium |

#### Description

The `/auth/login` endpoint accepts an unlimited number of failed authentication attempts without applying any throttling, progressive delay, account lockout, or CAPTCHA challenge. Testing confirmed that 50 consecutive failed attempts with incorrect credentials produced consistent `400` responses with no change in behavior — no `429 Too Many Requests`, no increasing latency, and no lockout applied.

#### Technical Impact

The login endpoint is fully susceptible to automated credential stuffing and password spray attacks. An attacker can submit thousands of credential pairs per minute with no friction. When combined with the username enumeration facilitated by F-05 (verbose error messages), an attacker can first confirm valid usernames and then mount targeted dictionary attacks with high efficiency.

#### Business Impact

Successful credential compromise enables full account takeover. This could expose personal data, financial records, and order history belonging to the compromised user, and may provide a foothold for further lateral movement in systems where credentials are reused. The risk is amplified by the absence of rate limiting on the broader API surface (F-04).

#### Recommendation

Implement progressive rate limiting with exponential back-off on the login endpoint. After a configurable threshold of failed attempts per account (e.g., 5 within 10 minutes), enforce a time-based lockout or require step-up verification. Apply IP-level rate limiting at the API gateway to cap requests per source address per time window. Log all failed authentication attempts and alert on anomalous patterns indicative of credential stuffing.

---

### F-04 — Absence of API Rate Limiting

| Field | Detail |
|-------|--------|
| **Severity** | 🟠 High |
| **OWASP** | API4:2023 – Unrestricted Resource and Rate Limiting |
| **CWE** | CWE-770: Allocation of Resources Without Limits or Throttling |
| **Endpoint** | All endpoints |
| **Likelihood** | High |
| **Impact** | Medium |

#### Description

No rate limiting controls are applied to any tested API endpoint. Response headers contain no `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, or `Retry-After` fields. One hundred concurrent requests issued in rapid succession to `/products` all completed with HTTP `200` and consistent response times — no throttling or rejection was observed.

#### Technical Impact

The complete absence of rate limiting leaves the API exposed to denial-of-service attacks, large-scale automated data scraping, and resource exhaustion. A single attacker or bot can send thousands of requests per second with no technical barrier, enabling full database harvesting, infrastructure overload, or abuse of computationally expensive endpoints.

#### Business Impact

Uncontrolled API consumption can degrade or deny service for legitimate users. Automated scraping enables competitors or malicious actors to harvest the full dataset. Infrastructure and egress costs may spike unpredictably from abusive traffic. For regulated data, unrestricted bulk access to personal records increases the scope and severity of any access control failures.

#### Recommendation

Implement rate limiting at the API gateway or reverse proxy layer (e.g., AWS API Gateway, Kong, Nginx). Define tiered limits appropriate to each endpoint category — stricter limits on authentication and write operations, more permissive limits for public read endpoints. Return `429 Too Many Requests` with a `Retry-After` header when limits are exceeded. Consider client identification via API keys to enable per-client quota enforcement.

---

### F-05 — Verbose Authentication Error Messages

| Field | Detail |
|-------|--------|
| **Severity** | 🟡 Medium |
| **OWASP** | API2:2023 – Broken Authentication |
| **CWE** | CWE-204: Observable Response Discrepancy |
| **Endpoint** | `POST /auth/login` |
| **Likelihood** | Medium |
| **Impact** | Medium |

#### Description

The `/auth/login` endpoint returns distinct, differentiable error messages based on the failure mode, allowing an attacker to determine whether a submitted username exists in the system. A request with a non-existent username returns `"User not found"`, while a request with a valid username and incorrect password returns `"Invalid credentials"`. This behavioral difference makes the endpoint an effective **username enumeration oracle**.

#### Technical Impact

An attacker can systematically confirm which usernames are registered by observing which error message is returned. This reduces the credential attack space from unbounded to only verified registered accounts, materially increasing the efficiency of subsequent brute-force or credential stuffing attacks — particularly given the absence of brute-force protection (F-03).

#### Business Impact

Username enumeration enables targeted phishing campaigns constructed with confirmed account identities. It also facilitates credential stuffing using breached password lists targeted specifically at confirmed registered users, increasing the probability of successful account compromise.

#### Recommendation

Return a single, generic error message for all failed authentication attempts regardless of the failure reason. The recommended response body is `{"message": "Invalid username or password"}`. This eliminates the behavioral distinction between unknown usernames and incorrect passwords, preventing enumeration without degrading the user experience meaningfully.

---

### F-06 — Weak Input Validation Handling

| Field | Detail |
|-------|--------|
| **Severity** | 🟡 Medium |
| **OWASP** | API8:2023 – Security Misconfiguration / API10:2023 – Unsafe Consumption |
| **CWE** | CWE-20: Improper Input Validation |
| **Endpoint** | `POST /auth/login`, `POST /products/add` |
| **Likelihood** | Medium |
| **Impact** | Medium |

#### Description

Multiple endpoints accept and process malformed, oversized, or unexpected input without returning appropriate validation rejections. Testing confirmed that payloads containing SQL injection syntax, strings exceeding reasonable length limits, incorrect data types, and missing required fields were accepted and processed — in several cases silently coerced — rather than rejected with informative validation errors.

#### Technical Impact

The absence of strict server-side input validation represents a systemic defense-in-depth failure. If the backend query layer is ever refactored, or if similar validation-absent patterns exist elsewhere in the application, the lack of input boundaries materially increases susceptibility to injection attacks, buffer-adjacent processing errors, and business logic abuse. Silent type coercion also creates unpredictable application behavior that may be exploitable.

#### Business Impact

Insufficient input validation, if present in production systems, expands the effective attack surface for injection attacks and logic bypass techniques. Accepting unbounded input without size constraints can contribute to resource exhaustion. Inconsistent validation behavior complicates auditability and increases the difficulty of identifying anomalous requests in logs.

#### Recommendation

Implement strict, schema-driven server-side input validation for all endpoints: enforce expected data types per field, apply maximum length constraints appropriate to the field's domain, whitelist acceptable character sets for string inputs, and reject payloads with missing required fields with a clear `400 Bad Request` response. Never rely on client-side validation as a security control. Validation logic should be centralized (e.g., via a shared middleware layer) to prevent inconsistency across endpoints.

---

### F-07 — Unsafe HTTP Method Behavior

| Field | Detail |
|-------|--------|
| **Severity** | 🟡 Medium |
| **OWASP** | API8:2023 – Security Misconfiguration |
| **CWE** | CWE-16: Configuration |
| **Endpoint** | All endpoints |
| **Likelihood** | Medium |
| **Impact** | Low |

#### Description

The API responds to non-standard HTTP methods including `OPTIONS` and `TRACE` without restriction. The `OPTIONS` method discloses all supported HTTP methods per endpoint via `Access-Control-Allow-Methods` response headers, providing reconnaissance value to attackers. Additionally, the `Access-Control-Allow-Origin` header is set to the wildcard `*` across all endpoints, enabling cross-origin requests from any domain — including potentially malicious ones.

#### Technical Impact

Method disclosure via `OPTIONS` provides an attacker with a precise map of the API's capabilities, reducing the effort required to identify write or delete operations. Wildcard CORS combined with authenticated endpoints can enable browser-based cross-origin attacks where a malicious page silently issues credentialed API requests on behalf of a visiting authenticated user. `TRACE` method support, if active, can assist Cross-Site Tracing (XST) attacks in legacy browser environments.

#### Business Impact

Permissive CORS configuration increases the exploitability of other vulnerabilities via browser-based attack vectors. A malicious site visited by an authenticated user could silently exfiltrate data or perform state-changing actions via cross-origin API requests. This risk is amplified when combined with access control weaknesses such as F-01 and F-02.

#### Recommendation

Disable the `TRACE` method at the web server level. Restrict the `Access-Control-Allow-Origin` header to an explicit allowlist of trusted origins rather than the wildcard `*`. For endpoints that require authentication, set `Access-Control-Allow-Credentials: true` only in conjunction with specific origin allowlisting — never with wildcard origins. Implement an HTTP method allowlist per endpoint and return `405 Method Not Allowed` for any method not explicitly permitted.

---

### F-08 — Missing HTTP Security Headers

| Field | Detail |
|-------|--------|
| **Severity** | 🔵 Low |
| **OWASP** | API8:2023 – Security Misconfiguration |
| **CWE** | CWE-16: Configuration |
| **Endpoint** | All endpoints |
| **Likelihood** | Low |
| **Impact** | Low |

#### Description

API responses are missing several standard HTTP security headers that provide defense-in-depth protection against common browser-level attack vectors. The `Server` response header is present and discloses backend technology information, providing reconnaissance value. None of the following headers were observed in any tested response: `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, or `Permissions-Policy`.

| Header | Status | Risk Mitigated |
|--------|--------|----------------|
| `Strict-Transport-Security` | ❌ Missing | TLS downgrade attacks |
| `Content-Security-Policy` | ❌ Missing | XSS, content injection |
| `X-Content-Type-Options` | ❌ Missing | MIME-type sniffing |
| `X-Frame-Options` | ❌ Missing | Clickjacking |
| `Referrer-Policy` | ❌ Missing | Referrer information leakage |
| `Permissions-Policy` | ❌ Missing | Unauthorized browser feature use |
| `Server` | ⚠️ Exposed | Technology fingerprinting |

#### Technical Impact

Missing security headers reduce the browser's ability to enforce security policies for clients consuming the API from web contexts. Their absence increases the residual risk from XSS, clickjacking, and protocol downgrade vulnerabilities in API consumer applications. Disclosure of the `Server` header provides attackers with technology stack information useful for targeting known CVEs.

#### Business Impact

Absent security headers may cause the API to fail third-party security audits, compliance assessments (PCI-DSS, SOC 2), and automated vulnerability scanning. While the direct exploitability of missing headers is lower than access control failures, their absence signals a lack of security hygiene that may affect client trust and enterprise procurement evaluations.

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

Remove or replace the `Server` response header with a generic value (e.g., `Server: API`) to prevent technology fingerprinting. Security header configuration should be enforced at the infrastructure layer to ensure consistent application across all endpoints.

---

## Remediation Priority Summary

| Priority | Finding ID | Title | Severity | Target Timeframe |
|----------|-----------|-------|----------|-----------------|
| 1 | F-01 | Unauthenticated Access to User Data | 🔴 Critical | Immediate (≤ 1 week) |
| 2 | F-02 | BOLA / IDOR Object-Level Exposure | 🟠 High | Immediate (≤ 2 weeks) |
| 3 | F-03 | Missing Brute-Force Protection | 🟠 High | Immediate (≤ 2 weeks) |
| 4 | F-04 | Absence of API Rate Limiting | 🟠 High | Immediate (≤ 2 weeks) |
| 5 | F-05 | Verbose Authentication Errors | 🟡 Medium | Short-term (≤ 1 month) |
| 6 | F-06 | Weak Input Validation | 🟡 Medium | Short-term (≤ 1 month) |
| 7 | F-07 | Unsafe HTTP Method Behavior | 🟡 Medium | Short-term (≤ 1 month) |
| 8 | F-08 | Missing Security Headers | 🔵 Low | Ongoing / Maintenance |

---

*Findings Summary v1.0 — May 2026 · API Security Risk Analysis Project*  
*All testing conducted against DummyJSON public demo API for educational purposes only.*
