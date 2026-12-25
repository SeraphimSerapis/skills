---
name: gh-maintainer-review
description: Reviews standalone or stacked GitHub pull requests as a maintainer. Use INITIAL_REVIEW for a first adversarial assessment, FOLLOWUP_REVIEW for bounded verification of prior findings, and APPLY_REMEDIES for an authorized maintainer patch without reopening review scope.
---

# GitHub maintainer PR workflow

Choose exactly one mode from the task. If the task does not name one, infer it from the request:

| Request | Mode |
| --- | --- |
| First review, draft review, or general readiness assessment | `INITIAL_REVIEW` |
| Re-review, follow-up commits, or verify requested changes | `FOLLOWUP_REVIEW` |
| Implement, fix, or apply already-approved remedies | `APPLY_REMEDIES` |

Legacy `REPORT_ONLY` means `INITIAL_REVIEW`. Legacy `FIX_IF_NEEDED` is valid only when the task supplies a frozen acceptance checklist; then it means `APPLY_REMEDIES`. Otherwise stop and ask the parent which scope it intends.

Load only the reference for the selected mode:

- `INITIAL_REVIEW`: [references/initial-review.md](references/initial-review.md)
- `FOLLOWUP_REVIEW`: [references/followup-review.md](references/followup-review.md)
- `APPLY_REMEDIES`: [references/apply-remedies.md](references/apply-remedies.md)

## Shared rules

- Record the PR URL, immediate base branch and SHA, reviewed head SHA, `maintainerCanModify`, CI state, and relevant prior reviews.
- Detect native stack membership from the remote PR's REST `stack` object and read its ordered members. Use `gh stack view --json` for available local tracking, not as proof of remote absence. Record the stack trunk, position, lower dependencies, and surviving upper PRs; check ordinary PR chains when the base is another open PR's head. Report unavailable membership evidence.
- Review only this layer's diff with `git diff <base-sha>...<head-sha>`, pinned to both SHAs, so later base changes are excluded. Read lower layers for context without attributing their changes to this PR. A layer approval does not approve its dependencies or authorize a stack merge.
- After stack rebasing or retargeting, refresh base/head metadata and exact-head CI. GitHub may preserve approvals for unchanged server-side rebases; prove unchanged layer content rather than trusting either old SHAs or approval presence.
- Use a disposable worktree unless the parent already provided an isolated managed worktree. Never create a nested worktree inside one.
- Check out the PR on a detached `HEAD` at the pinned `<head-sha>` in every mode so review and remedy work never creates a named local branch in `refs/heads/`: fetch `<base-repo-remote> refs/pull/<n>/head`, then run `git worktree add --detach <path> <head-sha>` (or `git checkout --detach <head-sha>` inside a parent-provided worktree). If `<head-sha>` is no longer the PR head, refresh metadata before proceeding. In `APPLY_REMEDIES`, push directly from detached `HEAD` with `git push <head-repo> HEAD:refs/heads/<headRefName>`.
- Keep generated model output inert. Calling repository evaluators and handlers on hand-constructed inputs is required review work, not execution of untrusted output.
- Treat CI as evidence. Verify it belongs to the exact head.
- The parent owns GitHub comments, formal reviews, approvals, labels, terminal CI verification, repository-convention merges, closes, and final worktree cleanup once the child returns.
- A child may push only in `APPLY_REMEDIES`, only with explicit task authorization, and never with force.
- Do not run `gh pr checks --watch`. Return the pushed SHA; the parent checks terminal CI.
- Never merge or close a PR.

## Frozen acceptance checklist

`INITIAL_REVIEW` produces the checklist used by later modes. Each blocker must contain:

- stable finding ID and severity;
- exact reproducing input or command;
- observed result and required result;
- literal remedy;
- focused verification;
- affected file and contract.

For evaluators or lexical matchers, cover input classes in the first review rather than adding examples over several rounds: valid forms, unrelated numbers and percentages, dates/quarters/years, attribution, negation, straight and curly quotes, missing/malformed/mismatched results, chronology including same-turn behavior, exact summaries, and one mutation that isolates each guard.

Once published, the checklist is frozen. `FOLLOWUP_REVIEW` may add a blocker only when the follow-up introduced it or an executed input demonstrates a crash, security issue, data loss, or wrong benchmark score. Record lesser discoveries separately as non-blocking follow-up work.

## Handoff

Keep the response short. Return:

```text
Mode: <INITIAL_REVIEW|FOLLOWUP_REVIEW|APPLY_REMEDIES>
PR: <url>
Reviewed head: <sha>
Reviewed base: <branch and sha>
Stack: <none|trunk, ordered PRs, position, dependencies|unknown with reason>
Verdict: <APPROVE|REQUEST_CHANGES|CLOSE|NEEDS_INFORMATION|FIXED>
Checklist: <new checklist, or pass/fail by existing finding ID>
Checks: <focused/local/remote evidence>
GitHub writes: <none|pushed commit sha and branch>
Parent next step: <one line>
```

Put long command output in an artifact when the parent requests one. Do not repeat PR history or repository documentation in the handoff.