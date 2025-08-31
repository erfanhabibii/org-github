# Security Workflows

This document explains the security-related workflows, their purpose, and how to enforce them across the organization.

## 1. CodeQL
- **Purpose**: Static analysis for C# and JavaScript/TypeScript vulnerabilities.
- **Caller**: `codeql-caller.yml`
- **Triggers**: `push`, `pull_request`, weekly schedule.
- **Output**: Code scanning alerts in the repository Security tab.
- **Fail Criteria**: New High or Critical findings.
- **Status Check Name**: `Security - CodeQL / analyze`

## 2. Dependency Review
- **Purpose**: Analyze new or updated dependencies in pull requests.
- **Caller**: `dependency-review-caller.yml`
- **Triggers**: `pull_request`
- **Output**: GitHub dependency review check + PR comment.
- **Fail Criteria**: Vulnerabilities with severity ≥ High or disallowed licenses.
- **Status Check Name**: `Security - Dependency Review / review`

## 3. Gitleaks
- **Purpose**: Detect committed secrets (API keys, tokens, passwords).
- **Caller**: `gitleaks-caller.yml`
- **Triggers**: `push`, `pull_request`
- **Output**: SARIF report + Security tab alerts.
- **Fail Criteria**: Any detected secret unless explicitly allowed.
- **Status Check Name**: `Security - Gitleaks / scan`

## 4. Trivy
- **Purpose**: Vulnerability scanning of filesystem and/or container images.
- **Caller**: `trivy-caller.yml`
- **Triggers**: `push`, `pull_request`, `workflow_dispatch`
- **Output**: SARIF report + Security tab alerts.
- **Fail Criteria**: Any Critical or High severity vulnerability unless approved exception.
- **Status Check Names**:
  - `Security - Trivy / scan-fs`
  - `Security - Trivy / scan-image` (if enabled)

## Enforcement
1) Copy the caller workflows into each repository under `.github/workflows/`.
2) In the **Organization Ruleset**, mark the status checks above as **Required**.
3) Enable **Require review from Code Owners** for branch protection.

## Integration with CODEOWNERS
- All repositories must have a `CODEOWNERS` file.
- Changes touching sensitive files (`.github/workflows/*`, `/policies/*`, `/standards/*`) require approval from `@your-org/devsecops-team`.

## Notification
- Use `notify-success.yml` / `notify-failure.yml` to send Telegram messages.
- Failures in security workflows should notify the DevSecOps team immediately.

## Notes
- All workflows use GitHub Actions runners (`ubuntu-latest`).
- Reports are uploaded as SARIF to integrate with the GitHub Security tab.
- Exceptions must be documented in [`policies/SECURITY-GATES.md`](../policies/SECURITY-GATES.md).

## Required status checks (exact names)
- `Security - CodeQL / analyze`
- `Security - Dependency Review / review`
- `Security - Gitleaks / scan`
- `Security - Trivy / scan-fs`
