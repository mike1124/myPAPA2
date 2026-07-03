# Sentinel Journal

## 2026-06-16 - Security workflows running on wrong default branch
**Vulnerability:** CodeQL and Secret Scanning workflows were configured to run on the `master` branch, while the repository's active default branch is `main`. This left the default branch un-scanned by these tools.
**Learning:** Hardcoded legacy branch names in GitHub Actions workflows can lead to a silent loss of automated security scanning coverage when the repository default branch is updated.
**Prevention:** Use `main` as the default branch in templates, periodically audit workflow triggers, or consider using wildcards or default branch variables where supported to avoid missing automated security checks.

## 2026-06-17 - Default GITHUB_TOKEN Over-permissioning
**Vulnerability:** The `secret-scanning.yml` workflow lacked explicit `permissions` declarations, potentially exposing it to default `GITHUB_TOKEN` privileges which may be overly permissive.
**Learning:** Workflows without explicit permission bounds expose the repository to supply chain attacks if an action is compromised, as the token may have unintended access.
**Prevention:** Always declare least-privilege `permissions` (e.g., `contents: read`) explicitly at the job or workflow level in GitHub Actions.
