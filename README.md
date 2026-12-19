# Deelade

**Security-focused software engineer: detection tooling, DevSecOps CLIs and backend systems.** I build defensive security tools with public code, tests, CI and measured results. Go and Python.

## Security engineering

- **[LogHound](https://github.com/Deelade/loghound)** - Offline blue-team triage for SSH auth logs and web access logs, in Python: 11 detection rules mapped to MITRE ATT&CK (brute force T1110, spraying T1110.003, successful login after failures T1078, invalid-user enumeration T1087, SQLi and path traversal T1190, XSS T1059.007, scanner User-Agents T1595.002, sensitive-file probes T1083, directory enumeration T1595.003, exposed sensitive path T1552.001), per-IP risk ranking, defanged IOCs and text/JSON/Markdown reports. 70 tests; bundled incident: 53 events -> 12 findings (2 critical, 5 high, 5 medium), all 11 rules fired.
- **[WebSentry](https://github.com/Deelade/websentry)** - Passive HTTP security posture scanner in Python: 21 checks across transport/TLS, security headers, cookie flags and HTML mixed content, weighted A-F grading with caps for missing or untrusted HTTPS, and one concrete fix per finding. 78 tests; the demo weak site grades F (50/100) with 11 findings.
- **[PortScope](https://github.com/Deelade/portscope)** - Concurrent TCP port scanner and service fingerprinter in Go for authorized testing: worker pool, banner grabbing, HTTP/TLS/Redis probes, TLS certificate inspection (CN, expiry, version), risk notes and JSON output. 30 tests under `-race`; localhost 1-1024 scan in 19 ms across three runs.

## Skills

**Security:** MITRE ATT&CK mapping, blue-team log triage, security headers (CSP, HSTS, cookie flags), TLS inspection, authorized network scanning.  
**Languages:** Go, Python, TypeScript, JavaScript, SQL

## How I work

Every project ships with automated tests, CI, a README with a design note where relevant, measured results you can reproduce and a list of limitations.
