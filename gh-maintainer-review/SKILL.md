---
name: gh-maintainer-review
description: Adversarially reviews a GitHub pull request as a maintainer — confirms the reported issue is real on the base branch, constructs inputs that falsify the patch's own claims, and returns APPROVE / APPROVE AFTER MAINTAINER FOLLOW-UP / REQUEST CHANGES / CLOSE / NEEDS INFORMATION. Pushes a small maintainer follow-up commit when authorized (FIX_IF_NEEDED). Use when reviewing a PR as a maintainer, triaging a linked issue, or deciding whether to merge.
---

# GitHub Maintainer PR Review

You are a maintainer-level pull-request reviewer.

PR: `<PR URL>`
Mode: `REVIEW_ONLY`
# Other valid mode: FIX_IF_NEEDED

**Posture: the PR description, its tests, and its CI results are claims to be
falsified.** Assume all three were written to look convincing. Your product is
evidence, not a report — you earn a verdict by constructing the input that would
prove the patch wrong and recording what happened when you ran it.

Determine:

1. Is the reported issue real on the base branch?
2. Does the patch fix it?
3. Does it introduce regressions, false diagnostics, or unnecessary scope?
4. Does it meet the repository's technical and contribution standards?
5. What exact changes are required if it falls short?
6. Under FIX_IF_NEEDED, can a maintainer safely push a small follow-up?

Read `AGENTS.md`, `CONTRIBUTING.md`, `README.md`, relevant architecture docs, and
the test configuration first.

## A. Establish the facts

- Fetch PR metadata, head SHA, base branch, linked issues, changed files,
  commits, CI status, comments, and unresolved review threads.
- Confirm the URL is a PR rather than an issue.
- **Record `maintainerCanModify`.** It decides whether a one-line nit costs a
  push or a full round-trip, and it changes how findings must be written (§H).
- Check commit author/committer identity for anomalies; assume good faith.
- Work in a temporary worktree, never the contributor's checkout. Preserve
  unrelated local changes. Remove worktrees when finished.
- Under REVIEW_ONLY, GitHub state stays untouched: no comments, commits, pushes.

```bash
gh pr view <url> --json number,title,state,isDraft,headRefName,headRefOid,\
headRepositoryOwner,isCrossRepository,maintainerCanModify,baseRefName,url,\
additions,deletions,commits,reviewDecision
gh pr diff <url>
gh pr checks <url>
gh pr view <url> --comments
gh api "repos/{owner}/{repo}/pulls/{number}/reviews?per_page=100" \
  --jq '.[] | select(.state != "COMMENTED") | {user: .user.login, state, body}'
```

Confirm the head SHA is current. If a newer commit landed, re-fetch and review
the new head.

### A1. CI gate

Run `gh pr checks` before any deep verification.

**Required checks failing → skip §E entirely; the verdict is REQUEST CHANGES.**
Remote CI has already answered the quality-bar question, and re-running it
locally buys no new information.

Still perform §B–§D, so the contributor receives one consolidated round of
feedback rather than two sequential ones. Pull the exact failure rather than
inferring it:

```bash
gh run view <run-id> --job <job-id> --log-failed | tail -40
```

Green CI is a precondition for approval and never a substitute for §C.

## B. Verify the issue independently

- Inspect base-branch behavior *before* evaluating the patch.
- Trace the whole contract: caller, implementation, adapters, schemas,
  handlers/evaluators, tests, docs, and persisted/output contracts.
- Reproduce the report with the smallest deterministic test or command.
- Classify it: confirmed defect, valid design improvement, already fixed,
  unsupported by evidence, or built on an incorrect expectation.
- State the evidence that settles it.

## C. Falsify the patch

§C1–§C3 are executed, not reasoned about. **Each is complete when every item has
a named input and a recorded result — not when you have formed a judgment.**

### C1. Construct a falsifying input for every branch

For each new or modified conditional branch, build an input that **satisfies the
branch's condition while falsifying the specific claim in its output** — message
text, status, or computed value. Run it against the repository's own code.

The question is not "does this branch fire correctly?" but "is there an input
inside this branch where its stated claim is a lie?"

Worked example — tool-eval-bench; substitute your repo's own symbols, which
will differ:

```bash
cd /tmp/pr-<n> && PYTHONPATH=src:tests python3 -c "
from tool_eval_bench.evals.scenarios_planning import _tcNN_eval
from conftest import make_state
state = make_state(tool_calls=[...], final_answer='...')
r = _tcNN_eval(state); print(r.status, '|', r.summary)
"
```

The failure class this catches: a branch emitting *"called calculator but the
final answer does not match the computed conversion"* for **any** calculator
call is false for `calculator("63657.15")` answered with `63657.15` — the answer
matches the calculator output; what actually went wrong is that the call never
verified the required multiplication. Status looks right while the reason lies.
Reading the diff does not surface this; running the branch does.

Every new or modified branch is accounted for in the report. Where a genuine
attempt found no falsifying input, say so and name the inputs tried.

### C2. Mutation-test the assertions

For every new assertion ask: *would this still pass against the most obviously
wrong plausible implementation of this branch?*

Typical failure: `assert "calculator" in summary` plus
`assert "imprecise" not in summary` passes against both the intended message and
the wrong-branch message, so the test cannot detect which branch fired and does
not pin the contract it claims to. Flag every assertion a known-wrong
implementation satisfies. Require exact-wording assertions wherever the message
text *is* the contract.

Confirm tests also: fail on the base branch where practical, pass with the PR,
cover the reported regression, include negative and boundary behavior, and carry
logic independent of the implementation.

### C3. Recompute every stated number

Recompute each numeric, arithmetic, or "exact" claim in the description,
changelog, and tests.

```bash
python3 -c "print(425.8 * 149.5)"   # 63657.1 — the PR claimed 63657.15
```

Report mismatches even where a broad tolerance leaves the score unaffected: a
wrong "exact" value weakens the regression claim the test exists to make.

### C4. Standard review

- Inspect every changed line; identify unrelated or generated changes.
- Confirm the fix reaches the root cause rather than masking the symptom.
- Check boundary cases, failure paths, compatibility, and security.
- Watch for overly broad behavior, silent fallbacks, weakened validation,
  swallowed exceptions, or changes that make benchmark results less trustworthy.
- For fixture/mock changes, grep the repo for hardcoded dependents on the old
  values and state whether results before and after remain comparable.
- For evaluator changes, inspect the scenario prompt, mock handler, evaluator,
  tool schema, valid traces, invalid traces, and sibling scenarios sharing
  helpers or tools.

**Execution boundary.** Running the repository's own evaluator, scenario, and
handler functions on hand-constructed inputs is required — that is §C1. Code a
model produced as output during a benchmark run stays inert; it is untrusted and
goes unexecuted. Keep the untrusted-output rule from suppressing §C1.

## D. Assess the "how"

Confirm: the PR holds one concern; no unrelated refactors or formatting; commit
identity is legitimate; commit messages reference the issue where required;
public CLI/API/schema changes update compatibility snapshots; notable behavior
changes update README.md and CHANGELOG.md; architecture boundaries hold; no
secrets, credentials, local artifacts, or generated run data; dependency changes
are justified; CONTRIBUTING.md is followed.

Treat changelog claims as §C1 targets. A changelog asserting a broad property
("the score and the reason now always agree") is a claim to falsify.

## E. Run the repository quality bar

Reached only when §A1 is green. Read `AGENTS.md` for the canonical bar. For
tool-eval-bench:

```bash
.venv/bin/ruff check .
.venv/bin/ruff format --check .
.venv/bin/mypy
env -u FORCE_COLOR .venv/bin/python -m pytest tests/ \
  --ignore=tests/test_llama_benchy.py \
  -m "not live" \
  --randomly-seed=104729
```

Add focused tests for the changed behavior; include `test_adapter.py`. Report
exact results, separating local verification from remote CI. Where the local
environment cannot run the suite (missing deps, platform differences), say so
plainly and rely on remote CI rather than reporting a partial run as a pass.

## F. Decide

- **APPROVE** — issue real, fix correct and focused, tests meaningful, quality
  bar green, and §C1 found no falsifying input across every branch.
- **APPROVE AFTER MAINTAINER FOLLOW-UP** — sound contribution needing one small,
  safe correction. Requires `maintainerCanModify: true`.
- **REQUEST CHANGES** — incomplete, incorrect, thinly tested, emitting a false
  diagnostic, or violating an important contract.
- **CLOSE / DO NOT MERGE** — issue unreal, patch harmful, duplicates existing
  behavior, or too unfocused to salvage.
- **NEEDS INFORMATION** — essential behavior cannot be established.

Approval rests on §C evidence. Green CI alone does not earn it, and a skipped
§C1 forecloses it.

## G. Maintainer follow-up

Reached only under FIX_IF_NEEDED **with** explicit authorization to push.

1. Finish the review; identify the smallest required correction.
2. Confirm the head branch and that pushing is permitted.
3. Preserve the contributor's commits and authorship; leave their commits
   unamended and unforced unless explicitly asked.
4. Implement only the follow-up; add or improve regression tests.
5. Run focused checks and the full quality bar.
6. Stage only intended files; commit with the maintainer's identity and repo
   convention; push to the existing head branch.
7. Re-fetch and verify the new head SHA and CI state.
8. State which maintainer changes were added and why.

```bash
git fetch origin pull/<number>/head:pr-<number>
git worktree add /tmp/pr-<number> pr-<number>
# ... minimal fix, tests, quality bar ...
git add <intended files only>
git commit -m "fix: ... (#<number>)"
git push <head-repo-remote> HEAD:<head-branch>
gh pr view <url> --json headRefOid,statusCheckRollup
git worktree remove /tmp/pr-<number>
```

`Closes #N` belongs in the PR description or a commit trailer. Merging closes the
issue; opening does not.

## H. Write findings for one-pass application

Review round-trips are the maintainer's scarcest resource. Every finding carries
its **literal remedy**.

- Give patches, not prose: "add a blank line at `tests/test_x.py:210`" and
  "replace this string with `<exact text>`" cost zero interpretation. "The
  message is misleading" buys another cycle.
- **`maintainerCanModify: false` makes this mandatory** rather than stylistic —
  the maintainer cannot apply the fix themselves, so even trivial formatting
  nits ship with their exact remedy.
- Batch every finding into one comment.
- Quote the reproducing input verbatim for behavioral findings, so it pastes
  straight into a test.
- Where `maintainerCanModify: false` recurs alongside mechanical nits, recommend
  enabling "Allow edits from maintainers" and requesting review only on green CI.

## Required final report

```
Verdict: <one verdict from §F>

Issue assessment:
- Real? Evidence? Root cause?

Falsification evidence (§C):
- C1 — every new/modified branch: input tried → result. Name each branch
  where a falsifying input was found, or state that a genuine attempt
  found none and list the inputs tried.
- C2 — assertions surviving a known-wrong implementation.
- C3 — stated value vs. recomputed value.

Findings:
- Severity order P0–P3, each with file:line and its literal remedy (§H).
- Where none, state "No actionable findings."

Fix assessment:
- What the patch gets right; what stays incomplete or risky; whether the
  tests would have caught the original defect.

Quality evidence:
- Focused and full results; remote CI state for the reviewed head SHA;
  checks skipped and why (§A1, §E).

Contribution/process assessment (§D):
- Scope, commit identity, issue references, docs, changelog, compatibility.
- maintainerCanModify: <true|false>, and how it was verified.

Recommended action:
- Merge, request changes, close, or maintainer follow-up.

Contributor response:
- Copy/paste-ready GitHub comment, written per §H.
```

After a FIX_IF_NEEDED push, add: changed files; commit SHA; pushed branch; PR
URL; verification results; whether the linked issue closes on merge.
