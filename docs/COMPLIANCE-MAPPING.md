# Compliance Mapping

| Control | ISO 27001 A.14 | SOC2 CC | NIST 800-53 | Implementation |
|   ---   |       ---      |   ---   |      ---    |      ---       |
| CodeQL Static Analysis | A.14.2.8 | CC7.1 | SA-11 | `codeql-caller.yml` |
| Dependency Review | A.12.6.1 | CC6.7 | RA-5 | `dependency-review-caller.yml` |
| Gitleaks Secret Scanning | A.9.2.6 | CC6.3 | SI-12 | `gitleaks-caller.yml` |
| Trivy Vulnerability Scan | A.12.6.1 | CC7.1 | RA-5 | `trivy-caller.yml` |
| Incident Response Policy | A.16.1 | CC7.4 | IR-4 | `policies/INCIDENT-RESPONSE.md` |
| Change Management | A.12.1.2 | CC8.1 | CM-3 | `policies/CHANGE-MANAGEMENT.md` |
| Governance | A.6.1.1 | CC1.1 | PM-1 | `GOVERNANCE.md` |
