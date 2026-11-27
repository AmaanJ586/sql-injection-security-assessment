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