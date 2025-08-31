# Organization `.github` (Enterprise DevSecOps)

Centralized reusable GitHub Actions workflows, policies, and documentation for the organization.

## Contents
- **Reusable workflows**: `.github/workflows/reusable-*.yml`
- **Docs**: `docs/*`
- **Policies**: `policies/*`
- **Standards**: `standards/*`
- **Samples (callers)**: `samples/callers/*`
- **Governance & Onboarding**: `GOVERNANCE.md`, `ONBOARDING.md`
- **Security & Support**: `SECURITY.md`, `SUPPORT.md`
- **Ruleset (IaC)**: `infra/ruleset.json`

## Quick Start (for a new repo)
1. Copy caller workflows from `samples/callers/` into `.github/workflows/` of your repo.
2. Ensure org Ruleset requires the status checks listed in `docs/SECURITY-WORKFLOWS.md`.
3. Add `CODEOWNERS` to the repo and enable “Require review from Code Owners”.
4. (Optional) Configure Telegram secrets and call the notification reusable.
