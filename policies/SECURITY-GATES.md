# Security Gates

Baseline pass/fail policy for PRs and main builds.

## Gates
- CodeQL: Fail on new High/Critical
- Dependency Review: Fail on High/Critical or disallowed license
- Gitleaks: Fail on any secret
- Trivy: Fail on any High/Critical (fs/image)

## Exceptions
- Must include: reason, scope, CVE(s), mitigation, expiry, owner
- Track in `policies/EXCEPTIONS-LOG.md`
- Expired exceptions auto-revert to Fail

## SLAs
- Critical: 24h
- High: 3 days
- Medium: 14 days
- Low: 30 days

## Required status checks (names)
- Security - CodeQL / analyze
- Security - Dependency Review / review
- Security - Gitleaks / scan
- Security - Trivy / scan-fs
