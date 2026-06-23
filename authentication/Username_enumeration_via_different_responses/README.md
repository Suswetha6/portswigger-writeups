# Lab: Username enumeration via different responses

## Description

The application is vulnerable to **Username Enumeration** during authentication. The login functionality returns different error messages depending on whether the supplied username exists, allowing an attacker to distinguish valid usernames from invalid ones.

Once a valid username is identified, an attacker can perform a targeted password brute-force attack to gain unauthorized access.

---

## Steps to Exploit

1. Navigate to the login page.
2. Intercept a login request using Burp Suite.
3. Send the request to **Burp Intruder**.
4. Enumerate usernames using the provided username wordlist and identify responses that differ from **"Invalid username"**.
5. Use the discovered username and perform a password brute-force attack with the provided password wordlist.
6. Identify the valid password from the successful login response.
7. Log in with the discovered credentials and verify that the lab is solved.

---

## Proof of Concept

### Username Enumeration

A valid username returns a different response from an invalid username.

**Invalid Username Response:**

```text id="klrw2u"
Invalid username
```

**Valid Username Response:**

```text id="qzptnd"
Incorrect password
```

### Password Brute Force

After discovering the valid username, use Burp Intruder with the password wordlist until a successful login response is returned.

![Password Found](img/password_found.png)

Successful authentication completes the lab.

![Lab Solved](img/success.png)

---

## Impact

* Disclosure of valid usernames.
* Enables targeted password brute-force attacks.
* Increases the likelihood of unauthorized account access.
* Weakens the overall authentication mechanism.

---

## Mitigation / Remediation

1. Return generic error messages for all authentication failures.
2. Implement account lockout or rate limiting after repeated failed login attempts.
3. Use CAPTCHA or similar protections against automated attacks.
4. Monitor and alert on suspicious authentication activity.
5. Enforce strong password policies and multi-factor authentication (MFA).

---

## CVSS Score

**CVSS v3.1 Score:** **5.3 (Medium)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N`

### CVSS Justification

**Attack Vector:** Network (Exploitable remotely through the login interface)

**Attack Complexity:** Low (Requires only automated login attempts)

**Privileges Required:** None (No authentication required)

**User Interaction:** None (No user action required)

**Scope:** Unchanged (Impact remains within the authentication system)

**Confidentiality Impact:** Low (Allows disclosure of valid usernames)

**Integrity Impact:** None (No direct modification of data)

**Availability Impact:** None (No service disruption observed)
