# Security Policy

> [!NOTE]
> Last Updated: <!-- AUTO:last_updated -->2027-01-01<!-- /AUTO:last_updated -->

## Reporting a vulnerability

Please do not report suspected security vulnerabilities through public GitHub issues, pull requests, or public discussions.

If GitHub's private vulnerability reporting is enabled for this repository, use the **Report a vulnerability** option in the repository's **Security** tab. This provides a private channel to the maintainers.

If private vulnerability reporting is not available, contact the maintainers at **ellaisys@gmail.com** and request a private channel for sharing the report. Do not include exploit details, credentials, tokens, personal data, or other sensitive material in a public issue while arranging contact.

When reporting a vulnerability, include as much of the following as you can safely provide:

- A concise description and potential impact.
- Affected package version, commit, or branch.
- Relevant PHP and Laravel versions and deployment context.
- Steps to reproduce or a proof of concept, with secrets and personal data removed.
- Any suggested mitigation, if known.

Please act in good faith. Do not access, modify, or delete data that does not belong to you, and avoid actions that could disrupt services or expose other users.

## Scope

Reports are particularly welcome for issues that could affect the confidentiality, integrity, or availability of applications using this package, including:

- Authentication or authorization bypass.
- Privilege escalation or identity-mapping weaknesses.
- Remote code execution.
- SQL injection and other injection vulnerabilities.
- Cross-site scripting (XSS) and cross-site request forgery (CSRF).
- Token, session, credential, or secret disclosure.
- Security-relevant configuration or deployment weaknesses in the package.

Please provide enough context to distinguish a package vulnerability from an issue specific to a consuming application's configuration or custom code. We will assess reports based on their actual security impact.

## Coordinated disclosure

Allow the maintainers reasonable time to acknowledge, investigate, and address a report before making vulnerability details public. Please coordinate public disclosure with the maintainers so that users have an opportunity to apply an available fix or mitigation.

The maintainers will communicate status and, where appropriate, coordinate a fix and release. Acknowledgement, response, remediation, and release timelines depend on severity, reproducibility, and maintainer availability; no fixed response-time guarantee is made.

## Recognition

If you would like credit for a valid report, let the maintainers know. Recognition is optional and will be coordinated with the reporter. Please tell us if you prefer to remain uncredited.
