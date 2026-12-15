<div align="center">

# Kevin Sahala

**Security Engineer · Jakarta, Indonesia**

[![Website](https://img.shields.io/badge/Website-0xksadev.github.io-0f766e?style=flat-square&logo=googlechrome&logoColor=white)](https://0xksadev.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-kevinsahala-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kevinsahala/)
[![GitHub](https://img.shields.io/badge/GitHub-0xksadev-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/0xksadev)

</div>

---

## About

I'm a Security Engineer working at the intersection of **application security** and **engineering**. I build practical, documented security tooling — scope-aware enumeration, SAST with SARIF output for CI, web misconfiguration scanners with local labs — and secure-by-design backends with threat models, review playbooks and proof-of-concept checks.

My working principle: **if it can't be reproduced locally with a test or PoC, it isn't done.**

## Featured projects

| Repository | What it is | Highlights |
| --- | --- | --- |
| **[enumkit](https://github.com/0xksadev/enumkit)** | Scope-aware enumeration toolkit (Python, stdlib only) | Subdomains, TCP connect scan, HTTP fingerprint + header audit, content discovery · deny-by-default scope allowlist · 32 tests · [PoC](https://github.com/0xksadev/enumkit/blob/main/docs/POC.md) |
| **[sast-lens](https://github.com/0xksadev/sast-lens)** | Multi-language SAST scanner with SARIF output (Python, stdlib only) | 26 rules (Python AST + JS/TS/Go/PHP + secrets), CWE/OWASP mapping, baselines, inline ignores, secret redaction · 35 tests · [Rule catalog](https://github.com/0xksadev/sast-lens/blob/main/docs/RULES.md) |
| **[websec-scanner](https://github.com/0xksadev/websec-scanner)** | Web misconfiguration scanner + vulnerable lab + HTML report (Python) | Weighted header grading, cookie flags, CORS, TRACE, exposed paths, TLS posture, reflected XSS probe · 25 tests · [Checks & PoCs](https://github.com/0xksadev/websec-scanner/blob/main/docs/CHECKS.md) |
| **[go-secure-api](https://github.com/0xksadev/go-secure-api)** | Security-focused Go backend reference with full review package | Argon2id, HS256 JWT, rotating refresh tokens + reuse detection, IDOR-safe ownership, RBAC, strict JSON decoding, rate limits · 49-check [PoC](https://github.com/0xksadev/go-secure-api/blob/main/docs/POC.md) · [Architecture](https://github.com/0xksadev/go-secure-api/blob/main/docs/ARCHITECTURE.md) · [Security review playbook](https://github.com/0xksadev/go-secure-api/blob/main/docs/SECURITY_REVIEW.md) |

Every project ships with a runnable local lab or fixtures, offline tests, CI templates and documentation that includes reproducible proof of concepts.

## Security focus

`Application Security` · `Offensive Tooling` · `Recon & Enumeration` · `SAST` · `Web Security Assessment` · `Threat Modeling (STRIDE)` · `OWASP Top 10 / API Top 10` · `Secure Code Review` · `Secure Go Backends` · `Security Automation`

## How I work

1. **Model first** — define assets, actors, trust boundaries and threats before writing code.
2. **Deny by default** — scope allowlists, explicit DTOs, strict parsing, least privilege, no wildcard CORS.
3. **Test the negative path** — IDOR, JWT tampering/`alg=none`, mass assignment, refresh reuse, brute-force limits, oversized bodies.
4. **Automate the review** — SAST with SARIF, static analysis, dependency scanning, race tests and scripted PoCs in CI.
5. **Document the evidence** — architecture diagrams, threat models, review checklists, findings with remediation and sample reports.

## Responsible use

The vulnerable targets in my repositories are intentionally insecure lab applications bound to `127.0.0.1`. Scanner and enumeration commands require an explicit scope allowlist — use them only on systems you own or are authorized to test.

## Connect

- **Website:** [0xksadev.github.io](https://0xksadev.github.io/)
- **LinkedIn:** [linkedin.com/in/kevinsahala](https://www.linkedin.com/in/kevinsahala/)
- **GitHub:** [github.com/0xksadev](https://github.com/0xksadev)
