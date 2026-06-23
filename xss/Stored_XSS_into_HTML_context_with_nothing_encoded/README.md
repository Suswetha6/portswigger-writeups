# Title: Stored Cross-Site Scripting (XSS) in Blog Comment Field

## Description

The application is vulnerable to **Stored Cross-Site Scripting (Stored XSS)** in the blog comment functionality. User-supplied input submitted through the **Comment** field is stored and rendered in the HTML response without proper output encoding or sanitization.

An attacker can inject arbitrary JavaScript into a comment, which is executed whenever another user views the affected page.

---

## Steps to Exploit

1. Navigate to any blog post.
2. Submit a new comment.
3. Intercept the request using Burp Suite (optional).
4. Enter the following payload in the **Comment** field:

   ```html
   <script>alert(1)</script>
   ```
5. Submit the comment.
6. Refresh the page or revisit the blog post.
7. Observe that the JavaScript executes, confirming the Stored XSS vulnerability.

---

## Proof of Concept

### Payload

```html
<script>alert(1)</script>
```

The payload is stored by the application and rendered directly into the page without encoding.

![XSS Payload](img/alert.png)

When the page is loaded, the injected JavaScript executes in the victim's browser.

![Alert Box](img/alert_box.png)

Successful execution completes the lab.

![Lab Solved](img/success.png)

---

## Impact

* Execution of arbitrary JavaScript in users' browsers.
* Theft of session cookies and authentication tokens.
* Account takeover through session hijacking.
* Modification of page content or phishing attacks.
* Execution of actions on behalf of authenticated users.

---

## Mitigation / Remediation

1. Encode all user-supplied data before rendering it in HTML.
2. Validate and sanitize user input on the server side.
3. Implement a strict Content Security Policy (CSP).
4. Use secure templating frameworks with automatic output encoding.
5. Validate input on both the client and server sides.

---

## CVSS Score

**CVSS v3.1 Score:** **6.1 (Medium)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:L/I:L/A:N`

### CVSS Justification

**Attack Vector:** Network (Exploitable remotely through a crafted blog comment)

**Attack Complexity:** Low (Requires only submission of a malicious script)

**Privileges Required:** None (No authentication required)

**User Interaction:** Required (A victim must view the malicious comment)

**Scope:** Changed (The injected script executes in the victim's browser)

**Confidentiality Impact:** Low (Can access data available within the victim's session)

**Integrity Impact:** Low (Can manipulate page content or perform actions on behalf of the victim)

**Availability Impact:** None (No service disruption observed)
