# Apply remedies

This mode implements an approved frozen checklist. It does not perform review discovery.

## Preconditions

Require:

- exact PR URL and expected head SHA;
- `maintainerCanModify: true`;
- explicit permission to push;
- frozen finding IDs with literal remedies and verification.

Stop if the head changed, permission is absent, or a product decision is unresolved.

## Procedure

1. Check out the exact contributor head on a detached HEAD in the provided isolated worktree.
2. Reproduce each listed failure only as needed to establish a red focused check.
3. Apply the smallest root-cause fix using existing code and dependencies.
4. Add or strengthen only the checklist's regression tests.
5. Run focused checks, then the repository's canonical quality bar exactly once before commit.
6. Inspect the diff and stage only intended files.
7. Commit with repository conventions and preserve contributor authorship. Never amend or force-push.
8. Recheck the remote head immediately before pushing, then push from detached HEAD to the existing contributor branch (`git push <head-repo> HEAD:refs/heads/<headRefName>`).
9. Return the new SHA. The parent verifies CI and handles approval, comments, merge, and cleanup.

## Scope control

Do not reproduce the base issue again when the checklist already records it. Do not inspect unrelated PR history, search for new edge cases, rewrite the contributor's patch, update unrelated documentation, or wait on CI. If implementation reveals a qualifying crash, security issue, data-loss risk, or wrong benchmark score inside the changed branch, stop with the concrete input and ask the parent whether to expand scope.

## Completion

Return `FIXED` only when every checklist item has a passing focused check, the canonical quality bar passes, the commit is pushed without force, and the PR head resolves to the new SHA.