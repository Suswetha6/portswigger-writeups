# Write-up: SQL injection UNION attack, finding a column containing text 


## Lab description

![lab_description](img/lab_description.png)


## Query

The query used in the lab will look something like

```sql
SELECT * FROM someTable WHERE category = '<CATEGORY>'
```

## Steps

### Confirm injectable argument

The first steps are identical to the lab [SQL injection UNION attack, determining the number of columns returned by the query](../SQL_injection_UNION_attack,_determining_the_number_of_columns_returned_by_the_query/README.md) and are not repeated here.

As a result of these steps, I found out that the number of columns in the result is 3.

### Finding text columns

In a UNION, both queries must match the number of columns as well as the data types of each column.

The `null` fields match any data types. By successively exchanging a single null with a string, e.g. 'x', I can find out which columns contain string data.

By adding a `' UNION (SELECT null, 'x', null)--` to the query, the SQL statement looks like this and results in an 'x' added in the table.

```sql
SELECT * FROM someTable WHERE category = 'Accessories' UNION (select null, 'x', null)--'
```

![Injected content](img/Injected%20content.png)

Injecting the requested string will solve the exercise:

![success](img/success.png)

## CVSS Score

- CVSS v3.1 Score: 7.5 (High)
- Vector: CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N

## CVSS Justification
- Attack Vector: Network (Exploitable remotely through HTTP requests)
- Attack Complexity: Low (Requires only crafted UNION SELECT payloads)
- Privileges Required: None (No authentication required)
- User Interaction: None (No user action required)
- Scope: Unchanged (Impact remains within the vulnerable application)
- Confidentiality Impact: High (Allows unauthorized retrieval of database contents by identifying a text-compatible column)
- Integrity Impact: None (No data modification performed or required)
- Availability Impact: None (No service disruption observed)