# Planned & Implemented Tests

The following list contains planned tests for the OpenMRS vulnerability dashboard and whether they are implemented in the system. This list may not be up to date, so please look at feature files before implementing a missing test.

## Broken Access Control

| Scenario | Implemented? |
| -------- | ------------ |
| An attacker forces browsers to target URLs not accessible to them |   |

## Security Misconfiguration

| Scenario | Implemented? |
| -------- | ------------ |
| The server does not send security headers or directives |   |

## Software Supply Chain Failures

N/A - Taken care of by dependency checking.

## Cryptographic Failures

| Scenario | Implemented? |
| -------- | ------------ |
| Key and Vector is not generated randomly |   |
| Key is guessed from random values |   |

## Injection

### Cross-Site Scripting (XSS)

| Scenario | Implemented? |
| -------- | ------------ |
| XSS injection on <scenarioString> field of edit patient page | ✔ |

### SQL Injection

| Scenario | Implemented? |
| -------- | ------------ |
| SQL injection on <personNameSQLString> field of edit patient page | ? |

## Insecure Design

N/A - Taken care of by dependency checking.

## Authentication Failures

### Authentication

| Scenario | Implemented? |
| -------- | ------------ |
| Brute force password attack with known admin username | ✔ |
| Brute force password attack via REST API with known admin username | ✔ |

### Session Management

| Scenario | Implemented? |
| -------- | ------------ |
| Cookies have Secure attribute | ✔ |
| Cookies have HTTPOnly attribute | ✔ |
| Cookies have SameSite attribute | ✔ |
| Session cookie should change when logging out | ✔ |
| Session cookie hijacked | ✔ |

## Software or Data Integrity Failures

N/A - Taken care of by dependency checking.

## Security Logging & Alerting Failures

| Scenario | Implemented? |
| -------- | ------------ |
| Sensitive information is leaked in log information |   |

## Mishandling of Exceptional Conditions

| Scenario | Implemented? |
| -------- | ------------ |
| SQL errors reveal sensitive information |   |

## Legend

| Icon | Description |
| ---- | ----------- |
| ✔ | Implemented |
| ? | In progress / In PR |
|  | Not implemented |

<!-- Formatting
## Category
| Scenario | Implemented? |
| -------- | ------------ |
|  |   |
|  | ✔ |
-->