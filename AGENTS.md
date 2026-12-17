# Repository instructions for developers and agents

- Work against an existing GitHub issue. Create an issue-specific branch from current main; never author edits directly on main.
- Every merge must include a new change record in docs/changes/ plus an update to CHANGELOG.md. Follow [Git workflow](docs/governance/git-workflow.md) and the [change template](docs/changes/TEMPLATE.md).
- Validate branch diff, acceptance criteria and applicable tests before merge. Record actual evidence and outstanding checks. During documentation/design phase, PRs are optional. Fast-forward main only after comparing expected base and reviewed branch head; do not force push. If main diverges, stop and integrate/revalidate on the work branch.
- Retain source branches for history; revert through a new branch and change record rather than rewriting main.
- Keep public content free of personal candidate/customer data, credentials, session tokens and private pilot evidence. Use synthetic fixtures. No unauthorized external submissions.
- No paid service or production change without explicit owner approval. No claim of implementation, test passes or independent approval absent evidence.
