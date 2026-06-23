# Title: OS Command Injection in Product Stock Checker

## Description

The application is vulnerable to **OS Command Injection** in the product stock checking functionality. User-supplied input from the `productId` and `storeId` parameters is incorporated directly into a system command without proper validation or sanitization.

By injecting shell metacharacters, an attacker can execute arbitrary operating system commands on the underlying server.

---

## Steps to Exploit

1. Navigate to any product page.
2. Click **Check Stock** for a store.
3. Intercept the request using Burp Suite.
4. Modify the `storeId` parameter to include the following payload:

   ```text
   1;whoami#
   ```
5. Forward the modified request.
6. Observe that the output of the `whoami` command is returned in the response.
7. Verify that the lab is solved.

---

## Proof of Concept

### Payload

```text
1;whoami#
```

The injected command terminates the original shell command, executes `whoami`, and comments out the remainder of the command.

![Command Injection Request](img/whoami.png)

The response contains the username of the process executing the application, confirming arbitrary command execution.

![Lab Solved](img/success.png)

---

## Impact

* Arbitrary operating system command execution.
* Unauthorized access to sensitive server information.
* Ability to read, modify, or delete files.
* Potential privilege escalation and full server compromise.
* Complete loss of confidentiality, integrity, and availability.

---

## Mitigation / Remediation

1. Avoid invoking system shell commands with user-controlled input.
2. Use safe APIs or library functions instead of shell execution where possible.
3. Validate and sanitize all user input using strict allowlists.
4. Parameterize command arguments instead of concatenating strings.
5. Run the application with the principle of least privilege.
6. Implement input validation and security testing to detect command injection vulnerabilities.

---

## CVSS Score

**CVSS v3.1 Score:** **9.8 (Critical)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`

### CVSS Justification

**Attack Vector:** Network (Exploitable remotely through crafted HTTP requests)

**Attack Complexity:** Low (Requires only injection of shell metacharacters into a request parameter)

**Privileges Required:** None (No authentication required)

**User Interaction:** None (No user interaction required)

**Scope:** Unchanged (Impact remains within the vulnerable application)

**Confidentiality Impact:** High (Allows unauthorized access to sensitive server data)

**Integrity Impact:** High (Enables arbitrary modification of files and system resources)

**Availability Impact:** High (Can disrupt application functionality or execute destructive system commands)
