# SQL Injection Security Assessment Report

## 1. Project Overview

**Project:** SQL Injection Security Assessment

**Target:** PortSwigger Web Security Academy

**Lab:** SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

**Assessment Tool:** Burp Suite Community Edition

**Assessment Status:** Successfully Completed

## 2. Objective

The objective was to identify and demonstrate a SQL injection vulnerability in a web application's product category filtering functionality.

The assessment focused on examining HTTP requests, identifying a potentially vulnerable parameter, and validating the vulnerability in an authorized training environment.

## 3. Scope

The assessment was limited to the designated PortSwigger Web Security Academy SQL injection lab.

The application endpoint examined was:

`/filter`

The suspected vulnerable parameter was:

`category`

## 4. Tools and Technologies

- Burp Suite Community Edition
- Burp Proxy
- Burp Repeater
- Web Browser
- Git
- GitHub

## 5. Assessment Methodology

The following activities were performed:

1. Opened the PortSwigger SQL injection lab.
2. Configured Burp Suite to inspect browser traffic.
3. Examined normal product category requests.
4. Identified the `category` parameter as a potential injection point.
5. Used Burp Repeater to examine HTTP requests and responses.
6. Completed the authorized SQL injection lab.
7. Captured screenshots as assessment evidence.

## 6. Identified Vulnerability

**Vulnerability:** SQL Injection

**Affected Endpoint:** `/filter`

**Affected Parameter:** `category`

**Description:**

The application contains a SQL injection vulnerability in its product category filtering functionality.

Improper handling of user input allows the intended SQL query filtering logic to be altered.

The vulnerability was successfully demonstrated in the PortSwigger training environment.

## 7. Security Impact

SQL injection may allow attackers to:

- Bypass application filtering conditions.
- Access information that should remain hidden.
- Expose sensitive database information.
- Potentially modify database records, depending on database permissions.

This demonstrates the importance of secure database query handling.

## 8. Recommendations

The following security measures are recommended:

1. Use parameterized queries and prepared statements.
2. Validate and restrict user input.
3. Never concatenate untrusted input directly into SQL queries.
4. Apply the principle of least privilege to database accounts.
5. Avoid exposing detailed database errors to users.
6. Perform regular security testing.
7. Keep application frameworks and database software updated.

## 9. Evidence

Screenshots are available in the repository's `screenshots` folder.

Evidence includes:

- PortSwigger lab description.
- Normal product category webpage.
- Baseline HTTP request.
- Normal HTTP response.
- Burp Repeater request.
- SQL injection testing evidence.
- Successful lab completion confirmation.

## 10. Project Deliverables

The repository contains:

- `README.md` – Project overview and instructions.
- `findings/initial-observations.md` – Assessment observations and confirmed vulnerability.
- `findings/secure-coding-checklist.md` – SQL injection prevention checklist.
- `screenshots/` – Assessment evidence.
- `final_report.md` – Final security assessment report.

## 11. Conclusion

The SQL injection lab was successfully completed in the authorized PortSwigger Web Security Academy environment.

The assessment demonstrated how improper handling of user input can compromise database query filtering.

Using parameterized queries, validating input, and applying appropriate database permissions can significantly reduce SQL injection risks.

This project provided practical experience with HTTP request inspection, Burp Suite, vulnerability validation, security documentation, and GitHub version control.