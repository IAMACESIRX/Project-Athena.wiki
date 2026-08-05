# Repository Governance

This page records GitHub-facing governance and points back to canonical repository rules. It is not a replacement for branch protection, CI, security settings, or policy files.

## Canonical Governance Files

- Repository baseline: https://github.com/IAMACESIRX/Project-Athena/blob/main/docs/REPOSITORY_BASELINE_2026-08-05.md
- Pull request template: https://github.com/IAMACESIRX/Project-Athena/blob/main/.github/pull_request_template.md
- Repository integrity workflow: https://github.com/IAMACESIRX/Project-Athena/blob/main/.github/workflows/repository-integrity.yml
- Dependabot config: https://github.com/IAMACESIRX/Project-Athena/blob/main/.github/dependabot.yml
- Git layer protocol: https://github.com/IAMACESIRX/Project-Athena/blob/main/operating-model/git-layer-protocol.md
- Security and permissions: https://github.com/IAMACESIRX/Project-Athena/blob/main/operating-model/security-and-permissions.md
- Cloud publication policy: https://github.com/IAMACESIRX/Project-Athena/blob/main/governance/cloud-publication-policy.md

## GitHub Surfaces

- Actions: https://github.com/IAMACESIRX/Project-Athena/actions
- Branches: https://github.com/IAMACESIRX/Project-Athena/branches
- Pull requests: https://github.com/IAMACESIRX/Project-Athena/pulls
- Security and quality: https://github.com/IAMACESIRX/Project-Athena/security
- Dependency graph: https://github.com/IAMACESIRX/Project-Athena/network/dependencies
- Settings: https://github.com/IAMACESIRX/Project-Athena/settings

## Main Branch Rules

Operational expectation for `main`:

- changes should go through pull requests,
- integrity checks should pass before merge,
- branches should be up to date before merge,
- review conversations should be resolved,
- force pushes and branch deletion should remain blocked.

Verify the live branch protection screen before relying on this page for enforcement details.

## Security Posture

Operational expectation:

- keep dependency graph and Dependabot alerts enabled,
- keep Dependabot security updates enabled,
- keep secret protection and push protection enabled,
- keep default Actions workflow permissions read-only unless a specific workflow needs more,
- keep public-safe boundaries around imported chat, local runtime state, credentials, and private account data.

## Reconciliation PR

Current local-addition reconciliation was handled as a separate draft pull request rather than directly replacing `main`:

- PR #12: https://github.com/IAMACESIRX/Project-Athena/pull/12

Treat large reconciliation PRs as review surfaces until explicitly merged.
