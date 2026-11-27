# SQL Injection Assessment – Initial Observations and Findings

## 1. Target

**Platform:** PortSwigger Web Security Academy

**Lab:** SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

**Lab URL:** https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data

## 2. Scope and Objective

The objective of this assessment was to identify and validate a SQL injection vulnerability in the product category filtering functionality.

The assessment was conducted in an authorized PortSwigger Web Security Academy training environment.

## 3. Tools Used

- Burp Suite Community Edition
- Burp Suite Proxy
- Burp Suite Repeater
- Web Browser
- Git and GitHub

## 4. Initial Observations

### Target Endpoint

`/filter`

### HTTP Method

`GET`

### Suspected Injectable Parameter

`category`

### Normal Request

`GET /filter?category=Gifts`

### Initial Observation

The web application uses the category parameter to filter products.

Selecting different categories changes the products displayed on the webpage.

The category parameter was therefore selected as a potential SQL injection point for further assessment.

## 5. Baseline Response Analysis

The normal request was examined using Burp Suite.

**HTTP Status:** 200 OK

**Content Type:** text/html

**Category Requested:** Gifts

**Products Displayed:** 3

**Initial Lab Status:** Not solved

The server successfully processed the normal request and returned the Gifts category page.

This established the baseline response for comparison during the security assessment.

## 6. Testing Environment and Observations

Burp Suite was configured to inspect HTTP requests sent by the browser.

The normal category request was identified in Proxy HTTP History and transferred to Repeater for further examination.

The application returned an HTTP 200 response when the normal request was submitted.

An HTTP 200 response alone does not confirm a SQL injection vulnerability. Further validation was required.

## 7. Confirmed SQL Injection Vulnerability

**Vulnerability:** SQL Injection

**Endpoint:** `/filter`

**HTTP Method:** GET

**Vulnerable Parameter:** `category`

**Lab:** SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

### Vulnerability Description

The application contains a SQL injection vulnerability in its product category filtering functionality.

Improper handling of user-supplied input allows the SQL query's filtering logic to be altered.

This can allow the intended product filtering restrictions to be bypassed.

### Validation Result

The vulnerability was successfully demonstrated in the authorized PortSwigger Web Security Academy lab.

The lab displayed the confirmation message:

**Congratulations, you solved the lab!**

This confirms successful completion of the SQL injection exercise.

## 8. Security Impact

SQL injection vulnerabilities can have serious security consequences.

Potential impacts include:

- **Unauthorized data access:** An attacker may access information that should not be available.
- **Filtering bypass:** An attacker may bypass application filtering conditions.
- **Sensitive information exposure:** Database information could potentially be exposed.
- **Data integrity risks:** Depending on database permissions and query structure, unauthorized database modifications may be possible.

The actual impact depends on the application's database permissions, query structure, and security controls.

## 9. Evidence

The following screenshots were captured during the assessment:

| Screenshot | Description |
|---|---|
| `lab-description.png` | PortSwigger lab description |
| `baseline-page.png` | Normal product category webpage |
| `baseline-request.png` | Normal HTTP request in Burp Suite |
| `normal-response.png` | Normal HTTP response |
| `repeater-request.png` | Request examined in Burp Repeater |
| `sql-injection-evidence.png` | SQL injection testing evidence |
| `lab-solved.png` | Successful lab completion confirmation |

All screenshots are stored in the repository's `screenshots` directory.

## 10. Final Assessment Status

**Status:** Confirmed

**Result:** Successfully demonstrated SQL injection in the authorized PortSwigger training environment.

The assessment identified the `category` parameter as the vulnerable input and successfully completed the lab exercise.

## 11. Conclusion

This assessment demonstrated how improper handling of user input can create SQL injection vulnerabilities.

It also showed the importance of inspecting HTTP requests and responses when assessing web application security.

Developers should use parameterized SQL queries and appropriate input handling to prevent SQL injection vulnerabilities.