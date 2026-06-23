# Lab: Unprotected admin functionality with unpredictable URL

## Description

The application is vulnerable to an **Access Control Vulnerability** because the administrator interface is accessible without authentication or authorization. Although the administrator URL is not easily guessable, it is exposed within the application's client-side code, allowing an attacker to discover and directly access it.

An attacker can access the hidden administrator panel and perform privileged actions without requiring administrative privileges.

---

## Steps to Exploit

1. Browse the application and inspect the page source or client-side JavaScript.
2. Identify the hidden administrator panel URL.
3. Navigate directly to the disclosed administrator endpoint.
4. Access the administrator interface without authentication.
5. Delete the user `carlos`.
6. Verify that the lab is solved.

---

## Proof of Concept

### Discovered Endpoint

```text
/admin-<hidden-path>
```

The administrator endpoint is disclosed within the application's client-side code and can be accessed directly without authorization.

![Hidden Admin Link](img/top_links.png)

Accessing the endpoint allows administrative actions.

![Lab Solved](img/success.png)

---

## Impact

* Unauthorized access to administrative functionality.
* Privilege escalation without authentication.
* Ability to perform sensitive administrative actions.
* Complete compromise of application access controls.

---

## Mitigation / Remediation

1. Enforce authentication and authorization on all administrative endpoints.
2. Do not expose sensitive URLs in client-side code.
3. Implement role-based access control (RBAC) for privileged functionality.
4. Validate user permissions on every request to protected resources.
5. Perform regular access control testing to identify exposed administrative interfaces.

---

## CVSS Score

**CVSS v3.1 Score:** **9.1 (Critical)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L`

### CVSS Justification

**Attack Vector:** Network (Exploitable remotely through direct access to the exposed administrator endpoint)

**Attack Complexity:** Low (Requires only discovery of the disclosed URL)

**Privileges Required:** None (No authentication required)

**User Interaction:** None (No user interaction required)

**Scope:** Unchanged (Impact remains within the vulnerable application)

**Confidentiality Impact:** High (Allows unauthorized access to administrative information)

**Integrity Impact:** High (Enables unauthorized administrative actions such as deleting users)

**Availability Impact:** Low (Administrative functionality may be abused to disrupt application operations)
