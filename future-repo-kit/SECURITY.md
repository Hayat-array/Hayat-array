# Security policy

This is a template. Replace this text with an appropriate project-specific support policy.

## Supported versions

State which releases (if any) receive security fixes. Do not imply maintenance for unsupported releases.

## Reporting a vulnerability

**Do not open a public issue containing exploits, tokens, credentials, or private user data.**

Prefer GitHub's private vulnerability reporting feature if the repository maintainer has enabled it (Security > Advisories > Report a vulnerability). If it is unavailable, contact the maintainer privately through a published contact method that you control.

Share the affected version, a concise impact description, and reproduction steps privately. Do not publish secrets.

## Credential incident checklist

1. Revoke or rotate compromised credentials with their provider immediately.
2. Check whether tokens were committed to previous Git history, logs, or CI artifacts.
3. Evaluate exposure and remove sensitive historical data using GitHub's official guidance if needed.
4. Replace credentials in deployment settings, without publishing the new values.
5. Record the incident and preventive tests without disclosing secrets.
