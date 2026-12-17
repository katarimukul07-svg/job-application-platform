# Change 0001 — architecture baseline and branch governance

- Date: 2026-12-17
- Issue: #13 (FND-01); parent #1
- Source branch: feature/13-architecture-decisions
- Base main commit: 2578ad52c701d509d4f6e3b5ce84f1aa651fa2cd
- Status: design baseline verified for merge; runtime not implemented

## Context and reason
The initial planning monorepo described architecture proposals but lacked independent technical decision records, component ownership and a repeatable change trail. The owner explicitly requested that every change go through a branch, that no PR be mandatory during the design stage, and that main contain the reason, changes and outcome of each merge.

## Changes
- Document ADRs 001–008 with alternatives, rationale, risks and revisit triggers.
- Add component ownership and design walkthrough with unresolved vendor choices.
- Establish mandatory branch-first workflow, retained source branches, change record template, changelog and rollback-by-revert. Align contributor and agent instructions with that policy.
- Link documents from README and existing design/governance/roadmap documents.

## Outcome
Architecture is now a reviewable decision baseline; future tasks can validate and implement it with clear ownership and interface boundaries. All changes are documentation only. No service, paid resources, production data, runtime or PR is created. No GitHub branch protection is claimed; enforcement during this stage is procedural.

## Validation and limitations
Document consistency reviewed against the current PRD, architecture, data model, API, AI, security and operations baselines. Pre-merge validation: 39 relative links resolved against the resulting repository paths; exact 21-file change set matched the intended documents with no deletions; branch comparison showed one commit ahead and zero behind its original main base before this evidence-only update. Recheck the final branch diff and expected main base before merging. No runtime test, CI pipeline or independent reviewer is available because code has not been developed; owner may review these records and supersede a decision. Runtime and vendor choices remain open as listed in the architecture review.

## Rollback and follow-up
Identify this change by its source branch and commit message; to revert, make a new rollback branch from current main, revert the relevant commit, log the rollback reason and validate before a new merge. Preserve this history and source branch. Next: MVP requirements (#14) and dependency/runtime decisions (#18), with pre-merge automation to be refined during CI foundation.
