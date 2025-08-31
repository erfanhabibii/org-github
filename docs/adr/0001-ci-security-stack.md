# ADR-0001: CI Security Stack

## Context
Use GitHub-native and OSS tools: CodeQL, Dependency Review, Gitleaks, Trivy. LTS toolchains: .NET 8, Node.js 20.

## Decision
Enforce four security workflows via reusable workflows and required checks. Centralize exceptions with expiry.

## Alternatives
Semgrep, commercial scanners (deferred).

## Consequences
Consistent posture and faster onboarding.
