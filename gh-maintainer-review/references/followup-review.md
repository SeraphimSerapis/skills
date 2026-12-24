# Follow-up review

This mode verifies a frozen acceptance checklist after contributor commits. It is not a new initial review.

## Inputs

Require the previously reviewed head SHA, base SHA, and checklist. If the task omits them, retrieve the latest maintainer review once. If no stable checklist exists, stop and ask the parent to use `INITIAL_REVIEW`. If a rebase or retarget prevents reconstructing the old layer, return `NEEDS_INFORMATION` for the missing base/head evidence rather than treating ancestor churn as contributor changes.

## Procedure

1. Confirm the current base/head pair and stack dependencies. With an unchanged base and no history rewrite, inspect the diff from the previously reviewed head. Fetch the pinned SHAs first (`git fetch <base-repo-remote> <old-base> <old-head> <new-base> <new-head>`); if any is missing locally and cannot be fetched, return `NEEDS_INFORMATION`. After a rebase or retarget, compare the old and new layer ranges with `git range-diff <old-base>..<old-head> <new-base>..<new-head>` and inspect the current layer diff. Separate rewritten ancestors from actual layer changes; check conflict-resolution changes and changed dependency contracts that affect the checklist. A range-diff alone is not proof of unchanged behavior.
2. Replay every checklist item verbatim and record pass or fail by finding ID.
3. Inspect newly changed branches for regressions within their changed blast radius.
4. Run focused tests for the checklist and changed files.
5. Verify current exact-head remote CI and applicable trunk requirements. Preserved GitHub approvals do not replace this check. Do not repeat base reproduction, broad history review, full repository exploration, or open-ended falsification.
6. Run the full local quality bar only when remote CI is unavailable, the repository explicitly requires a local run for review, or the follow-up changes a cross-cutting contract not covered by CI.

## Scope rule

The checklist is frozen. Add a new blocker only when the follow-up introduced it or an executed input proves a crash, security issue, data loss, or wrong benchmark score. Record all other discoveries as non-blocking follow-up work. Never expand the checklist for style preferences, speculative inputs, or a broader redesign.

## Decision

- `APPROVE` when every frozen blocker passes, changed branches have no qualifying regression, and exact-head CI is green.
- `REQUEST_CHANGES` when a checklist item still fails or a qualifying new blocker has an executable reproduction.

Return a compact table of finding ID, expected result, observed result, and status. Draft one parent-ready response only when changes remain.