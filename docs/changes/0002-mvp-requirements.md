# Change record — 0002 / MVP requirements
- Date: 2026-12-17
- Issue: #14
- Source branch: docs/14-mvp-requirements
- Base main commit: 47debff42f750e8b14737b9454e0f4693e7a9916
- Status: verified for merge

## Context and reason
Translate the ten existing MVP capabilities into testable role-owned outcomes before implementation.

## Changes
Added the acceptance baseline, linked it from the PRD and updated the changelog.

## Outcome and impact
Scope is traceable to acceptance scenarios. Detailed rules and release gates are proposed; unresolved owner decisions remain open. No code, infrastructure, billing or candidate data changed.

## Validation and evidence
Design review only; all ten IDs checked against PRD; local links checked and diff whitespace validated. Runtime tests are not applicable yet.

## Rollback and follow-up
Revert the eventual change commit on a rollback branch under the Git workflow policy. Review open owner decisions before pilot release.

Owner deferred subscription pricing and pilot metrics until MVP development is complete.
