# Security Policy

## Security Model

This repository is a written portfolio project. It has no application, no
server, no dependencies, and it collects no data. The scenarios are simulated
for learning and do not describe real organizations.

## Scope

Reports are welcome for:

- **Exposed sensitive data**: credentials, tokens, or personal information
  that should not be public
- **Harmful links**: a link that is broken in a dangerous way, such as one that
  has been hijacked or now leads to malicious content

The following are **not** in scope:

- Vulnerabilities, addresses, or indicators that are part of the simulated
  scenarios
- GitHub infrastructure

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Report vulnerabilities privately using GitHub's built-in security advisory
feature:

1. Go to the **Security** tab of this repository
2. Click **"Report a vulnerability"**
3. Describe the issue, where it is, and its potential impact

I'll respond as soon as possible and work with you on a fix before any public
disclosure.

## Secrets

No passwords, API keys, tokens, or credentials may be committed to this
repository. GitHub secret scanning and push protection are enabled. If a secret
is ever committed, it must be rotated immediately, not just deleted.
