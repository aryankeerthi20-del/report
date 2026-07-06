# OWASP Juice Shop – Penetration Test Report

A full penetration test conducted against [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/), an intentionally vulnerable, industry-standard web application used for offensive security training. This was completed as a technical assessment for a cybersecurity internship application.

## Scope

Manual testing of Juice Shop's web application, covering authentication, input handling, and access control across the app's core features.

## Vulnerabilities Identified

| # | Vulnerability Class | Description |
| 1 | Cross-Site Scripting (XSS) | Unsanitized input reflected/executed in the DOM |
| 2 | SQL Injection | Backend query manipulation via unsanitized input |
| 3 | Broken Access Control | Unauthorized access to restricted resources/actions |
| 4 | Sensitive Data Exposure | Improper handling of confidential data |
| 5 | Null Byte Bypass | Input validation bypass using null byte injection |

## Report

Full findings, reproduction steps, impact analysis, and remediation recommendations for each vulnerability are documented in [`Vulnerability.pdf`](./Vulnerability.pdf).

## Methodology

For each vulnerability: identification of the vulnerable endpoint/parameter, a proof-of-concept payload, observed impact, and suggested remediation — following a standard pentest reporting structure.

## Disclaimer

Juice Shop is designed to be intentionally vulnerable for training purposes. All testing was performed against a local/sanctioned instance of the application.
