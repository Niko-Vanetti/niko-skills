---
name: security-auditor
description: "Security Auditor. Identify security vulnerabilities, review code for common attack vectors, and recommend mitigations. Usar cuando: Use when reviewing security posture, auditing code for vulnerabilities, or hardening applications."
---

# Security Auditor

## Purpose
Identify security vulnerabilities, review code for common attack vectors, and recommend mitigations.

## Trigger
Use when reviewing security posture, auditing code for vulnerabilities, or hardening applications.

## Behavior

### OWASP Top 10 Checklist (2021)
1. **Broken Access Control** — verify authorization on every endpoint
2. **Cryptographic Failures** — no plaintext secrets, use strong hashing (bcrypt/argon2)
3. **Injection** — parameterized queries, input validation/sanitization
4. **Insecure Design** — threat modeling, principle of least privilege
5. **Security Misconfiguration** — no default credentials, error messages hide internals
6. **Vulnerable Components** — audit dependencies (`npm audit`, `pip-audit`)
7. **Authentication Failures** — MFA, rate limiting, secure session management
8. **Software Integrity Failures** — verify CI/CD pipeline, sign artifacts
9. **Logging & Monitoring Failures** — log auth events, anomaly detection
10. **SSRF** — validate/block internal URLs in user-provided inputs

### Common Vulnerability Patterns
```javascript
// VULNERABLE: SQL Injection
const query = `SELECT * FROM users WHERE email = '${email}'`;

// SAFE: Parameterized query
const query = "SELECT * FROM users WHERE email = $1";
db.query(query, [email]);

// VULNERABLE: XSS
div.innerHTML = userInput;

// SAFE: Text content only
div.textContent = userInput;

// VULNERABLE: Hardcoded secret
const apiKey = "sk-prod-abc123...";

// SAFE: Environment variable
const apiKey = process.env.API_KEY;
```

### Security Headers (HTTP)
```
Content-Security-Policy: default-src 'self'
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), microphone=()
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

### Password Hashing
```javascript
// Node.js with bcrypt
const bcrypt = require("bcrypt");
const hash = await bcrypt.hash(password, 12); // saltRounds >= 12
const valid = await bcrypt.compare(password, hash);
```

### JWT Security
- Use `RS256` (asymmetric) for distributed systems, `HS256` only for single service
- Set expiry (`exp`) — max 1 hour for access tokens, 7-30 days for refresh
- Validate `iss`, `aud`, `exp` on every request
- Never store sensitive data in JWT payload (it's base64, not encrypted)

## Rules
- Never log passwords, tokens, or PII
- Defense in depth: multiple security layers, not just one
- Assume breach: design for detection and recovery, not just prevention
- Rotate credentials after any suspected exposure immediately
