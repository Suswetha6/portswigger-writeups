# Title: Blind OS Command Injection with Time-Based Detection

## Description

The application is vulnerable to **Blind OS Command Injection** in the feedback functionality. User-supplied input is incorporated directly into a system command without proper validation or sanitization.

Although the command output is not returned in the HTTP response, an attacker can confirm successful command execution by introducing a measurable time delay in the server's response.

---

## Steps to Exploit

1. Navigate to the **Feedback** page.
2. Fill in the feedback form and intercept the request using Burp Suite.
3. Modify the **email** parameter to include a time-delay payload.
4. Forward the modified request.
5. Observe that the server response is delayed by approximately 10 seconds.
6. Confirm that the lab is solved.

---

## Proof of Concept

### Payload

```text
test@test.com; ping -c 11 127.0.0.1 #
```

The injected command terminates the original command, executes a `ping` command to introduce a delay, and comments out the remaining command.

![Time Delay Request](img/request_delay.png)

The delayed server response confirms successful command execution despite no output being returned.

![Lab Solved](img/success.png)

---

## Impact

* Arbitrary operating system command execution.
* Blind exploitation through observable response delays.
* Potential access to sensitive server resources.
* Possibility of privilege escalation and full server compromise.
* Complete loss of confidentiality, integrity, and availability if further exploited.

---

## Mitigation / Remediation

1. Avoid invoking operating system commands with user-controlled input.
2. Use safe APIs or library functions instead of shell commands whenever possible.
3. Validate and sanitize all user input using strict allowlists.
4. Parameterize command arguments instead of concatenating user input.
5. Execute applications with the principle of least privilege.
6. Perform regular security testing to identify command injection vulnerabilities.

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

**Confidentiality Impact:** High (Can be leveraged to access sensitive server data)

**Integrity Impact:** High (Allows execution of arbitrary operating system commands)

**Availability Impact:** High (Attackers can execute commands that disrupt or disable the application or underlying system)
