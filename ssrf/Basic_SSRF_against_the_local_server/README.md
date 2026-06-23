# Lab: Basic SSRF against the local server

## Description

The application is vulnerable to **Server-Side Request Forgery (SSRF)** in the stock checking functionality. The application accepts a user-controlled URL and performs server-side requests without validating the destination.

An attacker can manipulate the URL parameter to access internal services that are not publicly accessible. In this lab, the vulnerability is exploited to access the local administrator panel and perform privileged actions.

---

## Steps to Exploit

1. Navigate to any product page.
2. Click **Check Stock** and intercept the request using Burp Suite.
3. Modify the `stockApi` parameter to request the local administrator panel:

   ```
   http://localhost/admin
   ```
4. Forward the request and identify the URL used to delete user `carlos`.
5. Modify the `stockApi` parameter to point to the delete endpoint.
6. Forward the modified request.
7. Verify that the user is deleted and the lab is solved.

---

## Proof of Concept

### Initial Payload

```text
http://localhost/admin
```

### Final Payload

```text
http://localhost/admin/delete?username=carlos
```

The server performs the request on behalf of the attacker, allowing access to internal administrative functionality.

![Delete Request](img/delete_carlos.png)

Successful exploitation deletes the target user.

![Lab Solved](img/success.png)

---

## Impact

* Unauthorized access to internal services.
* Bypass of network-based access restrictions.
* Ability to access privileged administrative functionality.
* Potential disclosure or modification of internal resources.
* Increased risk of privilege escalation and server compromise.

---

## Mitigation / Remediation

1. Validate and strictly allowlist all outbound request destinations.
2. Block requests to localhost, loopback addresses, and internal IP ranges.
3. Restrict server-side outbound network access using firewall rules.
4. Do not allow user-controlled URLs to be used directly in server-side requests.
5. Monitor and log outbound requests for suspicious activity.

---

## CVSS Score

**CVSS v3.1 Score:** **8.8 (High)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`

### CVSS Justification

**Attack Vector:** Network (Exploitable remotely through crafted requests)

**Attack Complexity:** Low (Requires only modification of the server-side request URL)

**Privileges Required:** None (No authentication required)

**User Interaction:** None (No user interaction required)

**Scope:** Unchanged (Impact remains within the vulnerable application)

**Confidentiality Impact:** High (Allows access to internal resources not intended to be exposed)

**Integrity Impact:** High (Enables unauthorized administrative actions such as deleting users)

**Availability Impact:** None (No direct service disruption observed)
