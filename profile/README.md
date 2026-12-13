# Argus-Lib

Open, self-hostable security-defense projects. Each defense category is its own
repository; within each, every language is an isolated directory sharing one
`spec/` with conformance vectors.

**Principle:** *security by design, not by obscurity* — open source, safety from
keys, cryptography and server-side enforcement.

## Projects

| Repository | Protects against |
|---|---|
| [captcha](https://github.com/Argus-Lib/captcha) | Bots / automated form & credential abuse (PoW · slider · image · behavioral) |
| [rate-limit](https://github.com/Argus-Lib/rate-limit) | Brute force, API abuse, scraping (token bucket / sliding window / fixed) |
| [waf](https://github.com/Argus-Lib/waf) | SQLi / XSS / traversal / RCE / SSRF request payloads (anomaly scoring) |
| [bot-detection](https://github.com/Argus-Lib/bot-detection) | Automation via device fingerprint + behavioral risk scoring |
| [csrf](https://github.com/Argus-Lib/csrf) | Cross-site request forgery (signed double-submit + synchronizer) |
| [security-headers](https://github.com/Argus-Lib/security-headers) | XSS/clickjacking/downgrade/XS-Leaks (CSP · HSTS · COOP/COEP · permissions-policy) |
| [audit-log](https://github.com/Argus-Lib/audit-log) | Log tampering / repudiation (hash-chained append-only) |
| [secrets-scan](https://github.com/Argus-Lib/secrets-scan) | Leaked secrets in repos/logs/CI (entropy + vendor patterns) |
| [store](https://github.com/Argus-Lib/store) | Shared pluggable persistence (memory / Redis / custom) |

Languages per project: **Node · Python · Go · Rust · PHP · Ruby · C++** verified
against shared vectors; **Java · Zig** skeletons. Each repo runs
`make conformance`.

## License

Apache-2.0 across the organization.
