# Project working agreements

## Pull request handling

- Apply the portfolio Pull Request Handling Standard (private Google Drive Projects > Project Index). Perform standards/correctness and spec/intent reviews; see Agent skills for preferred methods and fallbacks. Applies to all authors and bots. Classify actual risk, review the complete diff and relevant contracts, and remediate findings. Passing CI alone is not sufficient.
- For major dependencies, auth/security, runtime, infrastructure or other high-risk changes, verify upstream breaking changes, advisories, actual engine/peer/runtime compatibility, dependency graph and lifecycle/package changes, and targeted integration/regression evidence. Critical or irreversible changes require specific approval and recovery plan. Do not merge unresolved material findings or missing material verification.
- For authorized merges, recheck exact head/base, current CI and reviews/mergeability; use a head-SHA guard. Verify applicable deployment and smoke evidence; distinguish merged, deployed and accepted. Report risk, decision, findings, verification and outstanding actions. Follow repo-specific release/roadmap rules and never expose private links or evidence in public commits.

## Release automation

- Never manually change existing package or lockfile version fields in feature PRs. Use Conventional Commit/PR titles and unique, append-only `release-notes/<issue-or-feature>.json` files for approved user-facing summaries. See [release-notes/README.md](release-notes/README.md).
- Production release tags and GitHub Releases are authoritative; existing package versions are only local/initial baselines. Every successful production deployment receives a distinct semantic version (patch for maintenance, minor for features, major only for approved breaking changes or v1 readiness). The serialized deployment calculates and stamps the version and full SHA; publish only after verifying production. Never commit generated release metadata or move a release tag.

## Agent skills

Use centrally installed Matt Pocock skills when available and permitted. Otherwise, perform the equivalent workflow under the applicable portfolio standard.

- Issue tracking and decomposition: use `to-tickets` when available. Otherwise, create independently verifiable GitHub issues with acceptance criteria. See `docs/agents/issue-tracker.md`.
- Triage: see `docs/agents/triage-labels.md`.
- Domain modeling: see `docs/agents/domain.md`.
- PR review and descriptions: use `code-review` and `pr` when available; otherwise follow the Pull Request Handling Standard and repository PR template.

Respect user-only invocation restrictions. Preserve all approval, security, testing and release gates.
