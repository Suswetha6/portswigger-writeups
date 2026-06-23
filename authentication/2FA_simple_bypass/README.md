# Lab: 2FA simple bypass

## Description

The application is vulnerable to a **Two-Factor Authentication (2FA) Bypass**. After a user successfully completes the username and password verification, the application creates an authenticated session before validating the second authentication factor.

An attacker with valid credentials can bypass the 2FA step by directly requesting authenticated resources, gaining unauthorized access without providing the required verification code.

---

## Steps to Exploit

1. Log in using valid credentials (e.g., `carlos`).
2. After submitting the username and password, wait until the application prompts for the 2FA verification code.
3. Do **not** enter the verification code.
4. Manually browse to the `/my-account` endpoint.
5. Observe that access is granted without completing the 2FA challenge.
6. Verify that the lab is solved.

---

## Proof of Concept

### Request

```http
GET /my-account HTTP/1.1
Host: LAB-ID.web-security-academy.net
Cookie: session=<authenticated-session>
```

The application grants access to the authenticated account without validating the second authentication factor.

![Lab Solved](img/success.png)

---

## Impact

* Bypass of the second authentication factor.
* Unauthorized access to protected user accounts.
* Increased risk of account compromise if credentials are stolen.
* Defeats the security benefits provided by multi-factor authentication.

---

## Mitigation / Remediation

1. Do not create a fully authenticated session until 2FA verification is successfully completed.
2. Restrict access to authenticated resources until the second factor is validated.
3. Associate session state with the current authentication stage.
4. Validate 2FA completion on every request to protected endpoints.
5. Perform regular security testing of authentication workflows.

---

## CVSS Score

**CVSS v3.1 Score:** **8.8 (High)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`

### CVSS Justification

**Attack Vector:** Network (Exploitable remotely through the web application)

**Attack Complexity:** Low (Requires only navigation to a protected endpoint after primary authentication)

**Privileges Required:** None (The attacker does not require any prior privileges beyond valid credentials for the targeted account)

**User Interaction:** None (No victim interaction required)

**Scope:** Unchanged (Impact remains within the vulnerable application)

**Confidentiality Impact:** High (Allows unauthorized access to protected account information)

**Integrity Impact:** High (Enables unauthorized actions as the authenticated user)

**Availability Impact:** None (No service disruption observed)
