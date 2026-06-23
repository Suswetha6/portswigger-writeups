# Lab: Exploiting server-side parameter pollution in a query string

## Description

The application is vulnerable to **Server-Side Parameter Pollution (SSPP)** because user-supplied query parameters are concatenated into backend requests without proper validation or sanitization.

By injecting additional parameters into the query string, an attacker can alter the parameters processed by the backend application, bypass intended logic, and perform unauthorized actions.

---

## Steps to Exploit

1. Navigate to the vulnerable functionality.
2. Intercept the request using Burp Suite.
3. Modify the vulnerable query parameter to inject additional parameters.
4. Forward the modified request.
5. Observe that the backend processes the injected parameters.
6. Use the parameter pollution technique to bypass the intended workflow.
7. Verify that the lab is solved.

---

## Proof of Concept

### Payload

```text
username=administrator%26field=password
```

*(Replace the payload with the exact one used in your lab if it differs.)*

The injected parameter is interpreted by the backend as an additional query parameter, allowing manipulation of server-side request processing.

---

## Impact

* Manipulation of backend request parameters.
* Bypass of application business logic.
* Unauthorized execution of privileged operations.
* Potential disclosure or modification of sensitive data.

---

## Mitigation / Remediation

1. Validate and sanitize all user-supplied query parameters.
2. Properly encode user input before constructing backend requests.
3. Reject duplicate or unexpected parameters.
4. Use parameterized APIs instead of string concatenation.
5. Perform server-side validation of all received parameters.

---

## CVSS Score

**CVSS v3.1 Score:** **7.5 (High)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`

### CVSS Justification

**Attack Vector:** Network (Exploitable remotely through crafted query parameters)

**Attack Complexity:** Low (Requires only manipulation of query string parameters)

**Privileges Required:** None (No authentication required)

**User Interaction:** None (No user interaction required)

**Scope:** Unchanged (Impact remains within the application)

**Confidentiality Impact:** High (Allows unauthorized access to sensitive backend functionality or data)

**Integrity Impact:** None (No direct modification of application data)

**Availability Impact:** None (No service disruption observed)
