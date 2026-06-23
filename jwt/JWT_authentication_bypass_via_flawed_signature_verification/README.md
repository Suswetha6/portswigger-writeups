# Lab: JWT authentication bypass via flawed signature verification

## Description

The application is vulnerable to **JWT Authentication Bypass** because it improperly trusts the `alg` (algorithm) value specified in the JWT header. By accepting the `none` algorithm, the server skips signature verification and treats unsigned tokens as valid.

An attacker can modify the JWT payload to impersonate any user, including the administrator, without possessing the server's signing key.

---

## Steps to Exploit

1. Log in using the provided credentials.
2. Intercept a request containing the JWT session cookie using Burp Suite.
3. Decode the JWT and change the `alg` header value from `RS256` to `none`.
4. Modify the payload by changing the `sub` (or username) claim to `administrator`.
5. Remove the JWT signature.
6. Replace the session cookie with the modified token.
7. Access the `/admin` page and perform administrative actions to solve the lab.

---

## Proof of Concept

### Modified JWT Header

```json
{
  "alg": "none",
  "typ": "JWT"
}
```

### Modified JWT Payload

```json
{
  "sub": "administrator"
}
```

The server accepts the unsigned JWT because it trusts the `none` algorithm and skips signature verification.

![Modified JWT](img/modify_cookie.png)

Using the forged token grants administrator access.

![Admin Panel](img/user_management.png)

Successful exploitation completes the lab.

![Lab Solved](img/success.png)

---

## Impact

* Authentication bypass using unsigned JWTs.
* Privilege escalation to administrator accounts.
* Unauthorized access to protected resources.
* Ability to perform privileged administrative actions.
* Complete compromise of the application's authentication mechanism.

---

## Mitigation / Remediation

1. Never allow the `none` algorithm for authentication tokens.
2. Ignore the `alg` value supplied by clients and enforce the expected signing algorithm server-side.
3. Always verify JWT signatures before trusting token contents.
4. Use well-maintained JWT libraries with secure default configurations.
5. Regularly review and test JWT validation logic for common implementation flaws.

---

## CVSS Score

**CVSS v3.1 Score:** **9.1 (Critical)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:L`

### CVSS Justification

**Attack Vector:** Network (Exploitable remotely through crafted JWTs)

**Attack Complexity:** Low (Requires only modification of the JWT header and payload)

**Privileges Required:** None (No elevated privileges are required beyond obtaining a JWT structure)

**User Interaction:** None (No user interaction required)

**Scope:** Unchanged (Impact remains within the vulnerable application)

**Confidentiality Impact:** High (Allows unauthorized access to privileged account information)

**Integrity Impact:** High (Enables impersonation of administrators and unauthorized administrative actions)

**Availability Impact:** Low (Administrative access may be used to disrupt application functionality, although availability is not the primary impact)
