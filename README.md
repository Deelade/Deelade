# Deelade

**Security-focused software engineer: detection tooling, DevSecOps CLIs and backend systems.** I build defensive security tools with public code, tests, CI and measured results, plus the backend systems underneath them. Go and Python.

## Security engineering

- **[LeakGuard](https://github.com/Deelade/leakguard)** - Secret scanner CLI in Go for source trees and git history: 11 detectors (AWS, GitHub, Slack, Stripe, Google, private keys, JWTs, generic high-entropy), Shannon entropy gates, fingerprinted baselines that survive moves, redacted evidence, text/JSON/SARIF 2.1.0 output and a GitHub Action. 44 test functions under `-race`; 22.2 MB/s on a 10 MB corpus; 0 findings on its own repository.
- **[SkillGuard](https://github.com/Deelade/skillguard)** - Self-hosted registry, verifier, trust scanner and sandboxed runner for AI agent skills, in Go: Ed25519 manifest signing, tamper detection, prompt-injection and hidden-Unicode scanning, per-project policy gates, Linux namespace sandbox with seccomp and an allowlist network broker, append-only audit log and an embedded dashboard. 155 tests; CI passes.
- **[LogHound](https://github.com/Deelade/loghound)** - Offline blue-team triage for SSH auth logs and web access logs, in Python: 11 detection rules mapped to MITRE ATT&CK (brute force T1110, spraying T1110.003, successful login after failures T1078, invalid-user enumeration T1087, SQLi and path traversal T1190, XSS T1059.007, scanner User-Agents T1595.002, sensitive-file probes T1083, directory enumeration T1595.003, exposed sensitive path T1552.001), per-IP risk ranking, defanged IOCs and text/JSON/Markdown reports. 70 tests; bundled incident: 53 events -> 12 findings (2 critical, 5 high, 5 medium), all 11 rules fired.
- **[WebSentry](https://github.com/Deelade/websentry)** - Passive HTTP security posture scanner in Python: 21 checks across transport/TLS, security headers, cookie flags and HTML mixed content, weighted A-F grading with caps for missing or untrusted HTTPS, and one concrete fix per finding. 78 tests; the demo weak site grades F (50/100) with 11 findings.
- **[PortScope](https://github.com/Deelade/portscope)** - Concurrent TCP port scanner and service fingerprinter in Go for authorized testing: worker pool, banner grabbing, HTTP/TLS/Redis probes, TLS certificate inspection (CN, expiry, version), risk notes and JSON output. 30 tests under `-race`; localhost 1-1024 scan in 19 ms across three runs.
- **[PolicyGuard](https://github.com/Deelade/policyguard)** - Static risk analyzer for AWS-style IAM policy JSON in Python: 8 rules for wildcard admin, service wildcards, privilege escalation actions, sensitive data reads, destructive actions, wildcard principals and negated allows, with text, JSON and SARIF 2.1.0 output and severity thresholds. 185 tests; the four example policies produce 12 findings (1 critical, 10 high, 1 medium).
- **[ChainLog](https://github.com/Deelade/chainlog)** - Tamper-evident audit log in Go: SHA-256 hash-chained JSONL records, Ed25519-signed checkpoints and a verify command that detects edits, deletions, reordering and truncation. 73 tests under `-race`.

## Selected engineering projects

- **[RaftKV](https://github.com/Deelade/raftkv)** - Raft-replicated key-value store in Go: leader election, log replication, snapshots, linearizable reads and a three-node HTTP API. 29 race-tested functions; 1,055.5 PUT/s at 16 workers; 419 ms leader failover.
- **[Shortlink API](https://github.com/Deelade/shortlink-api)** - FastAPI + PostgreSQL URL shortener with Argon2id passwords, hashed bearer tokens, rate limits, security headers and migrations. 41 tests; 292.3 redirect req/s at 40 concurrent users with 0 failures across 3,300 requests.
- **[PocketKV](https://github.com/Deelade/pocketkv)** - Redis-style RESP server in Go: 64 shards, TTL, AOF with fsync policies, CRC32 snapshots and SCAN. 41 tests under `-race`; 936,506 pipelined GET/s.

## Skills

**Security:** secret scanning with regex + Shannon entropy, SARIF 2.1.0, Ed25519 manifest signing and verification, prompt-injection and Unicode threat scanning, Linux namespaces + seccomp sandboxing, MITRE ATT&CK mapping, blue-team log triage, security headers (CSP, HSTS, cookie flags), TLS inspection, authorized network scanning, IAM policy analysis, tamper-evident audit logs.  
**Languages:** Go, Python, TypeScript, JavaScript, SQL  
**Systems and backend:** Raft, RESP2, REST APIs, FastAPI, PostgreSQL, SQLite, Redis, Docker, GitHub Actions

## How I work

Every project ships with automated tests, CI, a README with measured results you can reproduce and a list of limitations.
