# Planned & Implemented Tests

The following list contains planned tests for the OpenMRS vulnerability dashboard and whether they are implemented in the system. This list may not be up to date, so please look at feature files before implementing a missing test.

OWASP Top 10
1. [Broken Access Control](#broken-access-control)
2. [Security Misconfiguration](#security-misconfiguration)
3. [Software Supply Chain Failures](#software-supply-chain-failures)
4. [Cryptographic Failures](#cryptographic-failures)
5. [Injection](#injection)
6. [Insecure Design](#insecure-iesign)
7. [Authentication Failures](#authentication-failures)
8. [Software or Data Integrity Failures](#software-or-data-integrity-failures)
9. [Security Logging & Alerting Failures](#security-logging--alerting-failures)
10. [Mishandling of Exceptional Conditions](#mishandling-of-exceptional-conditions)

Others
* [Memory Management Failures](#memory-management-failures)

## Broken Access Control

| Scenario | Implemented? |
| -------- | ------------ |
| Users cannot edit the admin account password | ✔ |

## Security Misconfiguration

| Scenario | Implemented? |
| -------- | ------------ |
| Security header x-content-type-options is set to nosniff on login page | ✔ |
| Security header attribute <attribute> should not be used for default-src directive on login page | ✔ |
| Security header directive <directive> should be set to 'none' or 'self' on login page | ✔ |
| Security header directive <directive> should not be set to * or http: on login page | ✔ |

## Software Supply Chain Failures

| Dependency Vulnerability Report | https://openmrs.github.io/openmrs-contrib-dependency-vulnerability-dashboard/ |
| ------------------------------- | ----------------------------------------------------------------------------- |

## Cryptographic Failures

| Scenario | Implemented? |
| -------- | ------------ |
| Key is not the default value | ✔ |
| Vector is not the default value | ✔ |
| Key & Vector are not guessed from random values to decrypt data |   |

## Injection

### Cross-Site Scripting (XSS)

| Scenario | Implemented? |
| -------- | ------------ |
| XSS injection on <scenarioString> field of edit patient page | ✔ |

### SQL Injection

| Scenario | Implemented? |
| -------- | ------------ |
| SQL injection on <personNameSQLString> field of edit patient page | ✔ |

## Insecure Design

| Scenario | Implemented? |
| -------- | ------------ |
| Appointments should be blocked after reaching max load | ✔ |

## Authentication Failures

### Authentication

| Scenario | Implemented? |
| -------- | ------------ |
| Brute force password attack with known admin username | ✔ |
| Brute force password attack via REST API with known admin username | ✔ |
| Brute force attack on login page causes lockout | ✔ |
| Brute force attack on REST API causes lockout | ✔ |
| Lockout on login page is not accessible at 4 minutes and 50 seconds | ✔ |
| Lockout on login page is accessible after 5 minutes | ✔ |
| Lockout on REST API is not accessible at 4 minutes and 50 seconds | ✔ |
| Lockout on REST API is accessible after 5 minutes | ✔ |

### Session Management

| Scenario | Implemented? |
| -------- | ------------ |
| Cookies have Secure attribute | ✔ |
| Cookies have HTTPOnly attribute | ✔ |
| Cookies have SameSite attribute | ✔ |
| Session cookie should change when logging out | ✔ |
| Session cookie hijacked | ✔ |
| Session cookie can be used by a valid user | PR |

## Software or Data Integrity Failures

| Scenario | Implemented? |
| -------- | ------------ |
| Replace session cookies with another's session | PR |

## Security Logging & Alerting Failures

| Scenario | Implemented? |
| -------- | ------------ |
| Server logs should show failed login attempts | ✔ |
| Server logs should not show failed login attempts with correct credentials | ✔ |

## Mishandling of Exceptional Conditions

| Scenario | Implemented? |
| -------- | ------------ |
| Web server version name and number should not be shown on 404 page | ✔ |

## Memory Management Failures

| Scenario | Implemented? |
| -------- | ------------ |
| Integer Overflow Of Quantity On Billing Page | ✔ |

## Legend

| Icon | Description |
| ---- | ----------- |
| ✔ | Implemented |
| PR | In PR |
|  | Not implemented |

<!-- Formatting
## Category
| Scenario | Implemented? |
| -------- | ------------ |
|  |   |
|  | ✔ |
-->