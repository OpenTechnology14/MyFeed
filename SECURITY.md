# Security Policy

## Reporting a Vulnerability

Please report security vulnerabilities through **GitHub's private vulnerability reporting**
feature rather than a public issue:

1. Go to the [Security tab](../../security) of this repository.
2. Click **"Report a vulnerability"**.
3. Fill in as much detail as you can: affected version/commit, reproduction steps, and impact.

This creates a private advisory visible only to maintainers, so the report and any discussion
stay confidential until a fix is ready. Please do not open a public issue for a security
concern.

## Scope

MyFeed is a local, single-user application. The most relevant categories of concern are:

- Anything that could expose a user's stored credentials (connection secrets, AI provider keys)
  — these are encrypted at rest (AES-256-GCM) in `server/store.ts`.
- Anything that could bypass the loopback-only API binding (`127.0.0.1:3188`) or the Host/Origin
  checks that guard it.
- Supply-chain issues in dependencies (also reportable via Dependabot alerts on this repo).

There is no hosted/multi-user deployment of MyFeed today — see the Boundaries section of
`CLAUDE.md` for what a hosted edition would additionally require before it could be exposed to
the public internet.

## Response

We aim to acknowledge reports within a reasonable timeframe and will keep the reporter updated
as a fix is developed. Coordinated disclosure is appreciated.


## Automated dependency updates

Verified 2026-12-02: Dependabot alerts and security update PRs are enabled in this repository (`enabled: true`, `paused: false` from GitHub's automated-security-fixes API). Scheduled version updates are configured on the default branch in [`.github/dependabot.yml`](.github/dependabot.yml). Re-check repository settings/API for current security-update status; YAML alone does not enable security alerts.

Dependabot checks npm, github-actions each Monday at 09:00 America/New_York. Version PRs are capped at five per ecosystem; minor/patch updates are grouped and major updates remain separate.

Dependency PRs are not configured to auto-merge. Apply the repository's normal validation before merging an upgrade. Inspect Dependabot update-job logs for resolver, manifest, registry or unsupported-update failures; configured coverage does not prove every job succeeds or every advisory has a fix. Security PR creation depends on an applicable fix being available.

To pause scheduled version PRs, revert or adjust the config; security updates are controlled independently in GitHub repository settings. Enabling this automation does not close existing security findings or prove deployed artifacts are patched.

Setup evidence: [merged PR #3](https://github.com/OpenTechnology14/MyFeed/pull/3).
