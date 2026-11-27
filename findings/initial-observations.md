# Initial SQL Injection Observations

## Target
PortSwigger Web Security Academy – SQL Injection lab.

## Endpoint
`/filter`

## HTTP Method
`GET`

## Suspected Injectable Parameter
`category`

## Normal Request
`GET /filter?category=Gifts`

## Initial Observation
The web application uses the category parameter to filter products. Selecting different categories changes the products displayed.

## Evidence
A screenshot of the normal request and response is saved in the `screenshots` folder.

## Status
The parameter has been identified as a potential injection point. Further validation is required to confirm the vulnerability.

## Baseline Response Analysis

- **HTTP Status:** 200 OK
- **Content Type:** text/html
- **Category Requested:** Gifts
- **Products Displayed:** 3
- **Lab Status:** Not solved

The server successfully processed the normal request and returned the Gifts category page. This establishes the baseline response for comparison during the security assessment.

The `category` parameter remains a suspected injection point and requires further validation.

## Evidence

- `screenshots/baseline-request.png`
- `screenshots/normal-response.png`