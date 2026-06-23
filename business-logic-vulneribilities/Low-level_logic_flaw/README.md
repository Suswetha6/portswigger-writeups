# Lab: Low-level logic flaw

## Description

The application is vulnerable to a **Business Logic Vulnerability** caused by improper handling of integer arithmetic when calculating the shopping cart total. The application fails to validate numeric overflows, allowing the cart value to wrap into negative values.

An attacker can manipulate product quantities to overflow the cart total, reducing the purchase price and buying expensive items for significantly less than intended.

---

## Steps to Exploit

1. Log in using the provided credentials.
2. Add the target product to the shopping cart.
3. Intercept the **Add to Cart** request using Burp Suite.
4. Determine the maximum allowed quantity (99) using Burp Intruder.
5. Repeatedly send requests adding 99 items until the cart total overflows into a negative value.
6. Add additional products to adjust the total to a value within the available store credit.
7. Complete the purchase and verify that the lab is solved.

---

## Proof of Concept

### Vulnerable Request

```http
POST /cart HTTP/1.1

productId=1&quantity=99
```

By repeatedly submitting the request, the cart total overflows from a large positive value to a negative value due to improper integer handling.

![Negative Cart Total](img/negative_cart.png)

After adjusting the cart total with additional items, the purchase succeeds despite insufficient credit.

![Order Confirmation](img/confirmation.png)

Successful exploitation completes the lab.

![Lab Solved](img/success.png)

---

## Impact

* Manipulation of business logic to reduce purchase costs.
* Financial loss due to incorrect price calculations.
* Circumvention of intended purchasing restrictions.
* Potential abuse for fraudulent purchases and inventory loss.

---

## Mitigation / Remediation

1. Validate all arithmetic operations for integer overflow and underflow.
2. Enforce reasonable limits on product quantities and cart values.
3. Use appropriate numeric data types for monetary calculations.
4. Perform server-side validation of cart totals before checkout.
5. Implement comprehensive business logic testing for pricing and purchasing workflows.

---

## CVSS Score

**CVSS v3.1 Score:** **6.5 (Medium)**

**Vector:** `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:N`

### CVSS Justification

**Attack Vector:** Network (Exploitable remotely through the web application)

**Attack Complexity:** Low (Requires repeated manipulation of item quantities)

**Privileges Required:** Low (Requires a valid user account to place orders)

**User Interaction:** None (No additional user interaction required)

**Scope:** Unchanged (Impact remains within the vulnerable application)

**Confidentiality Impact:** None (No unauthorized disclosure of sensitive information)

**Integrity Impact:** High (Allows unauthorized manipulation of purchase prices and transaction values)

**Availability Impact:** None (No service disruption observed)
