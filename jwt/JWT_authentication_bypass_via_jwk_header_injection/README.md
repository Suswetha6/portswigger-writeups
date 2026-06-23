# Lab: JWT authentication bypass via jwk header injection

## Description

The application is vulnerable to **JWT Authentication Bypass** due to improper validation of the `jwk` (JSON Web Key) header. The server trusts a public key supplied within the JWT header instead of validating the signature against a trusted key.

An attacker can generate their own RSA key pair, embed the public key in the JWT header, sign a forged token with the corresponding private key, and impersonate arbitrary users, including the administrator.

---

## Steps to Exploit

1. Log in using the provided credentials.
2. Intercept a request containing the JWT session cookie using Burp Suite.
3. Generate a new RSA key pair using the **JWT Editor** extension.
4. Embed the generated public key into the JWT using **Attack → Embed JWK**.
5. Modify the JWT payload by changing the `sub` claim to `administrator`.
6. Re-sign the token with the generated private key and replace the session cookie.
7. Access the `/admin` page and perform administrative actions to solve the lab.

---

## Proof of Concept

### Modified JWT Payload

```json id="g50m2b"
{
  "sub": "administrator"
}
```

The JWT is signed using the attacker's private key while embedding the corresponding public key in the `jwk` header, allowing the server to validate the forged token.

![Forged JWT](img/copy_jwt.png)

Using the forged JWT grants administrative access.

![Admin Panel](img/user_management.png)

Successful exploitation completes the lab.

![Lab Solved](img/success.png)

---

## Impact

* Authentication bypass through forged JWTs.
* Privilege escalation to arbitrary user accounts.
* Unauthorized access to administrator functionality.
* Ability to perform sensitive administrative operations.
* Complete compromise of application authentication.

---

## Mitigation / Remediation

1. Never trust public keys supplied in the JWT `jwk` header.
2. Validate JWT signatures only against trusted server-side key stores.
3. Reject tokens containing unexpected or untrusted header parameters.
4. Enforce strict JWT header validation and key management.
5. Rotate signing keys regularly and monitor for authentication anomalies.

---

## CVSS Score

**CVSS v3.1 Score:** **9.1 (Critical)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L`

### CVSS Justification

**Attack Vector:** Network (Exploitable remotely through crafted JWTs)

**Attack Complexity:** Low (Requires only generation of a malicious JWT with an embedded JWK)

**Privileges Required:** None (No elevated privileges are required beyond obtaining a valid JWT structure)

**User Interaction:** None (No user interaction required)

**Scope:** Unchanged (Impact remains within the vulnerable application)

**Confidentiality Impact:** High (Allows unauthorized access to privileged account information)

**Integrity Impact:** High (Enables impersonation of administrators and modification of application data)

**Availability Impact:** Low (Administrative access may be used to disrupt application functionality, though availability is not the primary impact)
