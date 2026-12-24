# Initial review

Use this mode once per pull request or after a material redesign invalidates the previous checklist.

## Establish facts

1. Fetch PR metadata, current head, base, commits, changed files, linked issues, comments, reviews, unresolved threads, `maintainerCanModify`, and checks.
2. Confirm the target is a pull request and the pinned base/head pair remains stable. Report concurrent stack updates before issuing a verdict.
3. Read repository instructions, contribution guidance, test configuration, and the complete changed contract.
4. If required CI fails, inspect the exact failure. Continue source and scope review, but skip a redundant full local quality run and return `REQUEST_CHANGES`.

## Confirm the issue

Reproduce the report at the pinned immediate base SHA with the smallest deterministic input. Trace callers, implementation, adapters, schemas, evaluators, tests, and persisted or rendered output affected by the change. Classify the report as a confirmed defect, valid improvement, already fixed, unsupported, or based on an incorrect expectation.

## Falsify the patch

For every new or changed branch:

1. Construct an input satisfying the condition while making its output claim false.
2. Execute it against repository code and record the result.
3. Mutation-test each new assertion against an obviously wrong implementation.
4. Recompute numeric and exact claims.
5. Check boundaries, failure paths, result association, chronology, false diagnostics, compatibility, and security.

For benchmark evaluators, complete the input-class matrix in the parent skill. Report classes tried even when none falsifies the implementation.

## Assess contribution quality

Inspect every changed line. Reject unrelated refactors, generated data, secrets, weakened validation, silent fallbacks, unjustified dependencies, architecture violations, stale compatibility snapshots, or missing required documentation and changelog fragments. Check commit identity and issue references against repository rules.

## Validate

Run focused tests that cover the changed behavior. If required CI is green, run the repository's canonical quality bar once unless the environment cannot support it. State exact results and limitations.

## Decide

- `APPROVE`: issue real, patch focused, checklist passes, no falsifying input, and required checks green.
- `REQUEST_CHANGES`: a concrete wrong result, crash, security issue, contract mismatch, or missing meaningful regression test remains.
- `CLOSE`: issue unreal, duplicate, harmful, or not salvageable.
- `NEEDS_INFORMATION`: essential behavior cannot be established.

Return one frozen acceptance checklist containing every blocker and its literal remedy. The parent publishes it as one review.