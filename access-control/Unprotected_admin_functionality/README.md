# Lab: Unprotected admin functionality

## Description

The application is vulnerable to an **Access Control Vulnerability** because the administrative interface is publicly accessible without authentication or authorization checks. Although the administrator panel is referenced in the `robots.txt` file, the application fails to restrict access to the endpoint.

An attacker can directly access the administrator panel and perform privileged administrative actions without logging in.

---

## Steps to Exploit

1. Navigate to the application's `robots.txt` file.
2. Identify the hidden administrator panel path.
3. Browse directly to the disclosed administrator endpoint.
4. Access the administrator interface without authentication.
5. Delete the user `carlos`.
6. Verify that the lab is solved.

---

## Proof of Concept

### Discovered Endpoint

```text
/administrator-panel
```

The administrator panel is exposed through the `robots.txt` file and can be accessed directly without authentication.

![Administrator Panel](img/confirmation.png)

Deleting the target user successfully completes the lab.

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
2. Do not rely on obscurity or `robots.txt` to protect sensitive resources.
3. Implement role-based access control (RBAC) for privileged functionality.
4. Deny access to unauthorized users regardless of the requested URL.
5. Regularly test access controls for direct object and endpoint exposure.

---

## CVSS Score

**CVSS v3.1 Score:** **9.1 (Critical)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L`

### CVSS Justification

**Attack Vector:** Network (Exploitable remotely through direct access to an exposed endpoint)

**Attack Complexity:** Low (Requires only knowledge of the administrator panel URL)

**Privileges Required:** None (No authentication required)

**User Interaction:** None (No user interaction required)

**Scope:** Unchanged (Impact remains within the vulnerable application)

**Confidentiality Impact:** High (Allows unauthorized access to administrative information)

**Integrity Impact:** High (Enables unauthorized administrative actions such as deleting users)

**Availability Impact:** Low (Administrative functionality may be abused to disrupt application operations)
