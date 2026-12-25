# Security Policy

## Scope

This repository is public. Treat everything committed here—including commit history, issues, pull requests, examples, and test fixtures—as publicly accessible.

## Reporting a vulnerability

Please do not publish exploitable vulnerability details in a public issue. Use GitHub's private vulnerability reporting feature for this repository if it is enabled. If it is unavailable, contact the repository owner through a private channel listed on their GitHub profile and include:

- A concise description of the affected component.
- The impact and conditions required to reproduce it.
- A minimal reproduction or proof of concept that does not expose real user data.
- Any suggested mitigation.

Do not include real credentials, personal information, or production data in a report.

## Mandatory safeguards

- Never commit API keys, access tokens, passwords, private keys, certificates, or populated environment files.
- Use placeholders in examples and keep actual secrets in an approved secret manager.
- Do not upload investor, customer, user, or private portfolio data.
- Apply least privilege to services and agents.
- Validate and constrain external inputs.
- Avoid logging secrets or sensitive payloads.
- Treat model output and externally supplied content as untrusted input.
- Require explicit authorization and independent risk controls before any future action-taking or trading integration.

If a secret is accidentally committed, revoke or rotate it immediately. Removing it from the latest commit is not sufficient because repository history may retain it.
