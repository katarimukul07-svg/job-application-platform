# Branch, merge and change management policy

Status: owner-directed policy, effective 2026-12-17. Applies to humans and AI agents.

## Required workflow

1. Select an existing issue or create one; record the intended scope and acceptance criteria.
2. Fetch current main. Create an issue-specific branch from the verified main commit (e.g. feature/13-architecture-decisions, fix/NN-short-name, docs/NN-short-name).
3. Make all modifications and commits on that branch. Never use a file-create/update API or commit directly against main. Do not reuse an unrelated branch.
4. Before merging, add a change record under docs/changes/ and update CHANGELOG.md on the same branch. The record includes issue, branch, base commit, context and reason, what changed, impact/outcome, validation evidence, limitations, rollback instructions and any pending decisions. Use the template. Do not record credentials, real candidates or confidential information.
5. Review branch diff against its base; verify scope, links, acceptance criteria, and applicable tests. Documentation changes require a design/content review; executable work requires relevant automated tests and CI checks when available. Report unrun checks honestly.
6. During the design/planning period, a PR is optional, not required. The repository owner or explicitly authorized implementer may fast-forward main to the tested feature branch after verifying main is still its expected base. Verify a branch commit and change record exist and main is an ancestor. If main changed, integrate the latest main into the work branch and revalidate before merging; never force-push main.
7. Verify the exact resulting main commit and change document. Update the issue with evidence and status. Keep the source branch; never delete it automatically. Record milestone tags later when useful.

## Rollback

Keep immutable commit history; preserve work branches. To undo a defective change, open a rollback issue, create a rollback/NN-description branch from current main, revert the identified commit(s), run validations and add a new change record explaining why. Merge the rollback branch through the same policy. Never reset or rewrite shared main history. Database or external side effects require their own explicit recovery plan; Git revert alone is not a data rollback.

## Enforcement status

This is a mandatory project workflow, not a claim of server-enforced branch protection. A no-PR direct fast-forward merge requires main write permission, so GitHub cannot distinguish a permitted merge update from every unauthorized direct write solely through this documented convention. Implement a pre-merge branch/diff/change-record check as part of CI work; revisit server-side rules and mandatory PRs before production code deployment or team expansion. Do not change repository permissions, billable services or branch protection without owner approval. Any exception needs explicit owner authorization and a change record.
