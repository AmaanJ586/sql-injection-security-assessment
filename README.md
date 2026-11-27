# SQL Injection Security Assessment

## 1. Project Overview

This project documents a SQL Injection vulnerability assessment performed on an intentionally vulnerable PortSwigger Web Security Academy application.

The assessment focuses on the product category filter and demonstrates how unsafe handling of user input can affect database queries.

## 2. Objectives

- Identify a potentially injectable parameter.
- Test the SQL Injection vulnerability.
- Observe the application's response.
- Capture screenshots as evidence.
- Explain the security impact.
- Document recommendations for preventing SQL Injection.

## 3. Scope

**Target:** PortSwigger Web Security Academy

**Lab:** SQL Injection vulnerability in WHERE clause allowing retrieval of hidden data.

**Endpoint:** `/filter`

**HTTP Method:** GET

**Tested Parameter:** `category`

Testing was limited to the authorized training environment.

## 4. Tools Used

- PortSwigger Web Security Academy
- Burp Suite Community Edition
- Google Chrome
- Git and GitHub

## 5. Testing Procedure

1. Opened the assigned PortSwigger SQL Injection lab.
2. Observed normal product category filtering.
3. Used Burp Suite to inspect HTTP requests.
4. Identified the `category` parameter as a potential injection point.
5. Tested the parameter and observed the application's response.
6. Captured screenshots of the testing process and successful lab completion.

## 6. Findings

**Vulnerability:** SQL Injection

**Affected Endpoint:** `/filter`

**Affected Parameter:** `category`

**HTTP Method:** GET

The application uses the category parameter when filtering products. Improper handling of user input can allow SQL injection, potentially changing the intended database query.

The lab was successfully solved, demonstrating that the vulnerability could expose products that were otherwise hidden.

## 7. Security Impact

An attacker could potentially manipulate database queries to access information that should not be publicly available.

Depending on the application's database permissions and configuration, SQL Injection may expose sensitive records, bypass restrictions, or compromise data integrity.

## 8. Recommendations

- Use parameterized queries and prepared statements.
- Never concatenate untrusted input directly into SQL queries.
- Validate user input on the server side.
- Apply least-privilege permissions to database accounts.
- Avoid exposing detailed database errors to users.
- Perform regular security testing.

## 9. Evidence

Screenshots are stored in the `screenshots/` directory.

They include:

- Initial lab page
- Lab description
- Normal application response
- Burp Repeater request
- SQL Injection testing evidence
- Successful lab completion

## 10. Project Structure

- `findings/` – Testing observations and vulnerability findings.
- `screenshots/` – Evidence captured during testing.
- `findings/final-report.md` – Final security assessment report.
- `README.md` – Project overview, testing steps, findings, and recommendations.

## 11. Disclaimer

This assessment was performed only against the intentionally vulnerable PortSwigger Web Security Academy training environment for educational purposes.