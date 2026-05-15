# API Security Testing — Screenshots Guide

This document catalogs all screenshots captured during API security testing sessions using Postman against the DummyJSON API (`https://dummyjson.com`). Each entry describes what the screenshot demonstrates and its relevance to API security.

---

## Screenshot 1 — `Screenshot_2026-05-15_082525.png`

**Topic: Postman AI Agent — Automated Request Execution**

Shows the Postman interface with the Onboarding Agent panel open on the right. The agent detected an existing "Get data" request and autonomously updated the URL from `postman-echo.com/get` to `https://dummyjson.com/users`, then sent it. The response panel shows a `200 OK` with a list of user objects.

**Security relevance:** Demonstrates how AI-assisted tools can modify and execute requests on behalf of a user. Testers should be aware that automated agents may alter request targets — a concern when operating in sensitive environments. The approval flow (`Approve` / `Reject` buttons) is a key safeguard.

---

## Screenshot 2 — `Screenshot_2026-05-15_083241.png`

**Topic: GET /users/1 — Fetching a Single User by ID**

A `GET` request to `https://dummyjson.com/users/1` returns a `200 OK` with full user details for Emily Johnson (id: 1), including name, email, phone, username, password, birth date, blood group, height, weight, and hair details.

**Security relevance:** The response exposes highly sensitive PII (Personally Identifiable Information) — including a plain-text password field. This is a critical OWASP API Security finding: **API3:2023 – Broken Object Property Level Authorization** and **excessive data exposure**. Production APIs should never return passwords or unnecessary sensitive fields.

---

## Screenshot 3 — `Screenshot_2026-05-15_083301.png`

**Topic: GET /users/2 — IDOR Testing (Incrementing ID)**

A `GET` request to `https://dummyjson.com/users/2` returns a `200 OK` with data for Michael Williams (id: 2), again including sensitive fields such as password in plain text.

**Security relevance:** Demonstrates **Insecure Direct Object Reference (IDOR)** — **OWASP API1:2023 – Broken Object Level Authorization**. Simply incrementing the user ID in the URL retrieves another user's full profile without any authorization check. An attacker can enumerate all user records this way.

---

## Screenshot 4 — `Screenshot_2026-05-15_083319.png`

**Topic: GET /users/3 — Continuing IDOR Enumeration**

A `GET` request to `https://dummyjson.com/users/3` returns data for Sophia Brown (id: 3), confirming that sequential ID enumeration works across multiple records.

**Security relevance:** Confirms the IDOR vulnerability is systematic and not limited to a single record. Combined with screenshots 2 and 3, this establishes a pattern of unrestricted user enumeration — a significant data breach risk.

---

## Screenshot 5 — `Screenshot_2026-05-15_083418.png`

**Topic: GET /auth/login — Missing Authentication Token (401 Unauthorized)**

A `GET` request to `https://dummyjson.com/auth/login` returns a `401 Unauthorized` with the message `"Access Token is required"`.

**Security relevance:** Shows that the login endpoint correctly rejects unauthenticated `GET` requests. However, using `GET` for a login endpoint is itself a security concern — credentials should never be sent via `GET` (they appear in browser history and server logs). The correct method is `POST` with a request body.

---

## Screenshot 6 — `Screenshot_2026-05-15_084353.png`

**Topic: POST /auth/login — Successful Authentication**

A `POST` request to `https://dummyjson.com/auth/login` with a JSON body containing `username: "emilys"` and `password: "emilyspass"` returns a `200 OK`. The response body contains an `accessToken` and `refreshToken` (both are JWT strings), along with user details.

**Security relevance:** Confirms that authentication works correctly with valid credentials and returns a JWT-based token pair. Tokens should be inspected for: short expiration times, proper signing algorithm (avoid `alg: none`), and sensitive data not embedded in the payload. The `refreshToken` being returned is also worth auditing for proper rotation and revocation policies.

---

## Screenshot 7 — `Screenshot_2026-05-15_084611.png`

**Topic: POST /auth/login — Invalid Credentials (400 Bad Request)**

The same `POST` request to `/auth/login` is sent with a deliberate wrong password (`"wrongpassword"`). The server responds with `400 Bad Request` and the message `{"message":"Invalid credentials"}`.

**Security relevance:** Tests the API's response to bad credentials. Key observations:
- The generic error message is good practice (no user enumeration via distinct "user not found" vs "wrong password" messages).
- **Rate limiting** should be verified here — the server should block or throttle after repeated failed attempts to prevent brute-force attacks (**OWASP API4:2023 – Unrestricted Resource Consumption**).

---

## Screenshot 8 — `Screenshot_2026-05-15_085036.png`

**Topic: XSS Payload in Query Parameter — GET /products/search**

A `GET` request to `https://dummyjson.com/products/search?q=<script>alert(1)</script>` attempts a **Reflected Cross-Site Scripting (XSS)** attack via the search query parameter. The server returns `200 OK` with an empty products list `{"products":[],"total":0,"skip":0,"limit":0}`.

**Security relevance:** Tests whether the API reflects unsanitized input back in the response body. In this case, the script tag is not reflected in the JSON output (the API safely returns an empty result set), suggesting the backend sanitizes or ignores the invalid search term. However, if the front-end renders the `q` parameter in the DOM, client-side XSS may still be possible.

---

## Screenshot 9 — `Screenshot_2026-05-15_085129.png`

**Topic: SQL Injection Payload in Query Parameter — GET /products/search**

A `GET` request with the payload `q=' OR 1=1 --` (a classic SQL injection probe) is sent to the products search endpoint. The server returns `200 OK` with an empty result set.

**Security relevance:** Tests for **SQL Injection (OWASP API8:2023 – Security Misconfiguration / Injection)**. The empty result rather than a database dump or error suggests the backend uses parameterized queries or an ORM that prevents SQL injection. A vulnerable API would either return all records (`OR 1=1` always evaluates to true) or expose a database error message with schema details.

---

## Screenshot 10 — `Screenshot_2026-05-15_085255.png`

**Topic: DELETE /products/1 — Unauthorized Destructive Operation**

A `DELETE` request to `https://dummyjson.com/products/1` returns `200 OK` with the full product record for "Essence Mascara Lash Princess" (id: 1). The successful response suggests the delete was accepted.

**Security relevance:** Critical finding — **OWASP API5:2023 – Broken Function Level Authorization**. A `DELETE` request on a resource succeeded without any authentication token in the request (no `Authorization` header visible). In a production system, destructive operations must require authentication and appropriate role-based authorization. Any unauthenticated user should receive a `401` or `403`, not a `200`.

---

## Screenshot 11 — `Screenshot_2026-05-15_085503.png`

**Topic: PUT /users/1 — Unauthorized Update Operation**

A `PUT` request to `https://dummyjson.com/users/1` returns `200 OK` with the full user object for Emily Johnson. This indicates the server accepted a modification request for another user's record.

**Security relevance:** Another **Broken Function Level Authorization** issue. Combined with the IDOR findings in screenshots 2–4, an attacker could not only read but also modify any user's data by iterating IDs. A properly secured API should enforce that a user can only update their own profile (unless they hold an admin role), and must validate the `Authorization` token on all write operations.

---

## Screenshot 12 — `Screenshot_2026-05-15_085945.png`

**Topic: Browser Direct Access — GET /users (No Authentication)**

The browser navigates directly to `https://dummyjson.com/users` and the API returns the full user list with pretty-print enabled. Developer Tools are open showing the raw HTML/JSON response body.

**Security relevance:** Confirms that the `/users` endpoint is fully accessible from any browser without credentials — not just from Postman. This re-emphasizes the **Broken Object Level Authorization** and **Excessive Data Exposure** issues: the endpoint returns all users including their passwords, bank card details, MAC addresses, and other sensitive fields to any anonymous caller. In production, this endpoint should require authentication and return only fields appropriate to the caller's role.

---

## Summary of Vulnerabilities Identified

| # | Vulnerability | OWASP API Category | Screenshots |
|---|---------------|--------------------|-------------|
| 1 | IDOR — User enumeration by ID | API1: Broken Object Level Authorization | 2, 3, 4, 12 |
| 2 | Excessive data exposure (passwords, PII in response) | API3: Broken Object Property Level Authorization | 2, 3, 4, 12 |
| 3 | Unauthenticated DELETE on resources | API5: Broken Function Level Authorization | 10 |
| 4 | Unauthenticated PUT on user records | API5: Broken Function Level Authorization | 11 |
| 5 | No visible rate limiting on login failures | API4: Unrestricted Resource Consumption | 7 |
| 6 | XSS probe (mitigated in API response) | API8: Injection | 8 |
| 7 | SQL Injection probe (appears mitigated) | API8: Injection | 9 |
| 8 | GET used for login endpoint | API8: Security Misconfiguration | 5 |
