# Security Checklist

> Scope: generic application security review. Tech-stack-agnostic. Aligned to OWASP Top 10 (2021). Specific framework hardening guides belong in stack-specific reference files.

Use this as a structured checklist during the Verifier's security pass, as a baseline for the Security Pentester, and as a self-check during development. The Pentester goes beyond this floor.

## A01 — Broken Access Control

- [ ] Every protected route, resource, and action enforces authorisation server-side.
- [ ] Authorisation checks use the **authenticated** identity from the session/token, not user-supplied identifiers.
- [ ] Role-based access controls deny by default. Permission elevation requires explicit grant.
- [ ] Object-level access controls prevent IDOR (Insecure Direct Object Reference) — a user cannot access another user's record by changing an ID in a URL or request body.
- [ ] Mass-assignment attacks are prevented — a user cannot elevate their own role by passing extra fields.
- [ ] Admin and privileged routes are inaccessible to non-privileged users *and* return 403/404 consistently (no information leak through error differences).

## A02 — Cryptographic Failures

- [ ] All data in transit uses TLS 1.2 or higher. TLS 1.0 and 1.1 are disabled.
- [ ] Sensitive data at rest is encrypted (database-level encryption, encrypted columns for highly sensitive fields).
- [ ] Passwords are hashed with a modern algorithm (Argon2, bcrypt, scrypt) with appropriate work factor. Never MD5, SHA1, or unsalted SHA256.
- [ ] No hardcoded secrets, keys, or credentials in source code or configuration files committed to version control.
- [ ] Secrets live in a secrets manager or environment variables provisioned at deploy time.
- [ ] Cryptographic random values use a cryptographic RNG, not `Math.random()` or equivalent.

## A03 — Injection

- [ ] All database queries use parameterised statements or an ORM that parameterises by default. No string concatenation of user input into SQL.
- [ ] No shell command execution that includes user input without explicit escaping.
- [ ] No template rendering that mixes user input with template syntax (server-side template injection).
- [ ] LDAP, XPath, NoSQL queries that touch user input use parameterised forms.
- [ ] HTTP headers constructed from user input are validated against allowlists.

## A04 — Insecure Design

- [ ] A threat model exists for the application's primary attack surfaces.
- [ ] Authentication flow handles edge cases: expired sessions, concurrent logins, forced logout, account lockout.
- [ ] Password recovery does not enumerate users ("we sent a link if the email exists" — not "no such user").
- [ ] Rate limiting exists on authentication endpoints and other abuse-prone routes.
- [ ] Business logic flaws are reviewed — can a user manipulate prices, skip workflow steps, bypass approvals, or replay actions?

## A05 — Security Misconfiguration

- [ ] Default credentials are changed on every system and service.
- [ ] Unnecessary features, endpoints, and ports are disabled.
- [ ] Error messages do not expose stack traces, internal paths, database schemas, or framework versions to users.
- [ ] Security headers are set: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`.
- [ ] CORS configuration is restrictive. `Access-Control-Allow-Origin: *` is not used on authenticated endpoints.
- [ ] Debug modes, verbose logging, and development endpoints are disabled in production.

## A06 — Vulnerable and Outdated Components

- [ ] All dependencies are pinned to specific versions (no `*` or `latest` in production manifests).
- [ ] A dependency vulnerability scanner runs in CI (e.g. `npm audit`, `pip-audit`, `safety`, `dependabot`).
- [ ] Critical and High vulnerabilities are remediated before deployment.
- [ ] Unused dependencies are removed.

## A07 — Identification and Authentication Failures

- [ ] Authentication tokens (JWTs, session cookies) are validated on every request — signature, expiry, audience, issuer.
- [ ] Session tokens are invalidated on logout and on password change.
- [ ] Brute-force protection is in place on authentication endpoints (rate limiting, lockout, CAPTCHA after N failures).
- [ ] Multi-factor authentication is supported where the spec requires it.
- [ ] OAuth/OIDC flows use the `state` parameter and validate redirect URIs strictly.
- [ ] Cookie flags are set: `Secure`, `HttpOnly`, `SameSite=Lax` or `Strict`.

## A08 — Software and Data Integrity Failures

- [ ] CI/CD pipeline configuration is secure — only authorised users can modify workflows.
- [ ] Build artefacts are verified (checksums, signed packages) before deployment.
- [ ] Auto-update mechanisms (if any) verify cryptographic signatures.
- [ ] Deserialisation of untrusted data is avoided or strictly validated.

## A09 — Security Logging and Monitoring Failures

- [ ] Authentication failures are logged with enough context to investigate.
- [ ] Access denials, privilege escalations, and security-relevant configuration changes are logged.
- [ ] Logs do **not** include passwords, tokens, full credit card numbers, or other secrets.
- [ ] Logs do not include excessive PII without justification.
- [ ] Log storage is tamper-resistant (append-only, separate access controls).

## A10 — Server-Side Request Forgery (SSRF)

- [ ] Any feature that fetches a URL based on user input validates and restricts the target.
- [ ] Internal IP ranges (`127.0.0.0/8`, `169.254.0.0/16`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, IPv6 equivalents) are blocked from being fetched.
- [ ] Cloud metadata endpoints (`169.254.169.254`) are not reachable from the application.

## Additional checks beyond OWASP Top 10

- [ ] **File uploads:** content type validated, file extension validated, file size limited, uploaded files served from a non-executable path.
- [ ] **CSRF protection:** state-changing requests require CSRF tokens or `SameSite` cookie attributes.
- [ ] **Reflected and stored XSS:** all user-controlled content rendered into HTML is escaped at output. CSP is configured to prevent inline script execution where not required.
- [ ] **Email and notification flooding:** rate limiting prevents the application from being weaponised to send unsolicited emails or notifications.
- [ ] **Webhook validation:** incoming webhooks verify a signature shared with the sender.

## References

- OWASP Top 10 (2021): https://owasp.org/Top10/
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- CWE Top 25: https://cwe.mitre.org/top25/
- Mozilla Web Security Guidelines: https://infosec.mozilla.org/guidelines/web_security
