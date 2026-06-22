## 2024-06-21 - Initial Scan
**Vulnerability:** Empty repository with no security policy.
**Learning:** Repositories without a codebase still need a security policy (`SECURITY.md`) to establish a vulnerability reporting process for when code is added.
**Prevention:** Always initialize repositories with a `SECURITY.md` file.
## 2024-06-22 - Missing Secret Scanning CI
**Vulnerability:** A repository with automated workflows integrating Midjourney and n8n API keys, but without secret scanning in its CI/CD.
**Learning:** Repositories dealing with integrations and API keys need automated CI secret scanning to prevent hardcoded secrets from entering main branches.
**Prevention:** Add a `gitleaks` GitHub action to automatically scan for leaked secrets.
