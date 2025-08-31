# Developer Onboarding Guide

## New Repository
1. Copy caller workflows from `samples/callers/` into `.github/workflows/` of the new repo.
2. Add `CODEOWNERS` and enable “Require review from Code Owners”.
3. Confirm org Ruleset requires security checks from `docs/SECURITY-WORKFLOWS.md`.
4. Configure secrets if needed (e.g., Telegram).

## Submitting a Pull Request(PR)
- Use the "Pull Request" template
- Title must follow Conventional Commits
- All security checks must be green

## Security
- Report issues via SECURITY.md
- Follow Incident Response & Vulnerability Management policies
