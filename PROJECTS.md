# Argus project catalogue

A complete map of common security-defense domains and how Argus organizes them.
Each row is its own project directory / git repo.

## Implemented

| Project | Domain | Defends against | Reference impl |
|---|---|---|---|
| `captcha` | Human verification | Automated/bot form submission, credential stuffing UIs | Node core + 9 backend verifiers; web/android/ios SDKs |

## Core application defenses

| Project | Domain | Defends against |
|---|---|---|
| `waf` | Web Application Firewall | SQLi/XSS/RCE/path-traversal/LFI request payloads; OWASP Top 10 patterns |
| `input-validation` | Input validation / sanitization | Injection (XSS, SQLi, NoSQL, command, template injection); schema abuse |
| `csrf` | CSRF protection | Cross-site request forgery (signed double-submit, synchronizer tokens) |
| `security-headers` | HTTP security headers | XSS via CSP, clickjacking (frame-ancestors), MIME sniffing, downgrade (HSTS), Spectre (COOP/COEP) |

## Traffic & availability

| Project | Domain | Defends against |
|---|---|---|
| `rate-limit` | Rate limiting / throttling | Brute force, API abuse, scraping, flood (token bucket / sliding window / leaky bucket) |
| `bot-detection` | Bot/behavior analysis | Automated clients, headless browsers, fraud rings (fingerprint + behavioral risk scoring) |
| `ddos` | DoS/DDoS mitigation | SYN flood, slowloris, HTTP request floods, cache-busting, amplification |

## Identity & access

| Project | Domain | Defends against |
|---|---|---|
| `auth` | Authentication & sessions | Credential theft (Argon2 hashing), session fixation/hijack, weak MFA (TOTP), token forgery |

## Supply chain & operations

| Project | Domain | Defends against |
|---|---|---|
| `secrets-scan` | Secret leak detection | Committed API keys/tokens/passwords in repos, logs, CI artifacts |
| `dependency-scan` | Software composition analysis | Vulnerable/outdated dependencies, known-CVE packages |
| `audit-log` | Tamper-evident audit logging | Log tampering / repudiation (hash-chained append-only records) |

## Extending the catalogue

Common additional domains you can add as future projects:

- `tls/` — certificate lifecycle, OCSP stapling, secure-cipher policy
- `email-security/` — SPF/DKIM/DMARC validation
- `file-upload/` — malware scan, magic-byte validation, polyglot defense
- `ssrf/` — server-side request forgery allow-lists / DNS rebinding defense
- `pii/` — data classification, field-level encryption, redaction
- `key-management/` — envelope encryption, KMS integration, rotation (captcha already ships a rotation model)
- `threat-intel/` — IP/ASN reputation feeds shared across the family
- `honeypot/` — decoy endpoints + attacker fingerprinting

Each new project follows [CONTRIBUTING.md](CONTRIBUTING.md#adding-a-new-defense-category).
