# Lab: SSRF with whitelist-based input filter

## Description

The application is vulnerable to **Server-Side Request Forgery (SSRF)** despite implementing a whitelist-based URL filter. The whitelist validation can be bypassed by exploiting inconsistencies in URL parsing and double URL encoding.

An attacker can craft a specially formatted URL that appears to target a trusted domain during validation but is ultimately interpreted as a request to the internal `localhost` service, allowing access to the administrator interface.

---

## Steps to Exploit

1. Navigate to any product page.
2. Click **Check Stock** and intercept the request using Burp Suite.
3. Modify the `stockApi` parameter to bypass the whitelist using a double URL-encoded payload.
4. Forward the request to access the internal administrator panel.
5. Identify the endpoint used to delete user `carlos`.
6. Modify the `stockApi` parameter to request the delete endpoint.
7. Forward the request and verify that the lab is solved.

---

## Proof of Concept

### Whitelist Bypass Payload

```text
http://localhost%2523@stock.weliketoshop.net/admin
```

### Final Payload

```text
http://localhost%2523@stock.weliketoshop.net/admin/delete?username=carlos
```

The whitelist validates the trusted hostname, while the backend ultimately interprets the request as targeting the local server.

![Whitelist Bypass](img/ssrf_bypass.png)

Using the bypass grants access to the administrator interface and allows deletion of the target user.

![Delete User](img/delete_user.png)

Successful exploitation completes the lab.

![Lab Solved](img/success.png)

---

## Impact

* Bypass of whitelist-based SSRF protections.
* Unauthorized access to internal services.
* Access to privileged administrative functionality.
* Potential disclosure or modification of internal resources.
* Increased risk of privilege escalation and internal network compromise.

---

## Mitigation / Remediation

1. Avoid implementing custom URL parsing and validation logic.
2. Normalize and fully decode URLs before validation.
3. Use strict allowlists based on resolved IP addresses rather than hostnames.
4. Block requests to localhost, loopback addresses, and private IP ranges.
5. Restrict outbound network access using firewall rules and network segmentation.

---

## CVSS Score

**CVSS v3.1 Score:** **8.8 (High)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N`

### CVSS Justification

**Attack Vector:** Network (Exploitable remotely through crafted server-side requests)

**Attack Complexity:** Low (Requires manipulation of the URL to bypass whitelist validation)

**Privileges Required:** None (No authentication required)

**User Interaction:** None (No user interaction required)

**Scope:** Unchanged (Impact remains within the vulnerable application)

**Confidentiality Impact:** High (Allows unauthorized access to internal services)

**Integrity Impact:** High (Enables unauthorized administrative actions such as deleting users)

**Availability Impact:** None (No direct service disruption observed)
