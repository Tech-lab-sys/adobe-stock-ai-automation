## 2024-06-24 - [Proactive Secret Management]
**Vulnerability:** Lack of proactive `.gitignore` entries for common credentials and secret files.
**Learning:** Even without application code, a project should establish baseline security measures, including preventing accidental commits of keys and sensitive databases.
**Prevention:** Always seed a `.gitignore` with standard secret files (`*.pem`, `*.key`, `id_rsa`, `*.db`) early in the project lifecycle to prevent credential leaks as the repository grows.
