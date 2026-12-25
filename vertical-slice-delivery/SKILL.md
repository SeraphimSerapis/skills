---
name: vertical-slice-delivery
description: Code delivery through scoped, verified, resumable changes, repository-aware checks, and evidence-based handoff. Use for implementation or refactoring, project setup, migrations, or changes prepared for review or release.
---

# Vertical Slice Delivery

Deliver the smallest complete change that is **scoped, verified, and resumable**. Follow the repository's established workflow before introducing new process.

A **vertical slice** is the unit of work: one requested outcome, one logical diff, one verification method, and a buildable repository state.

## Hard Guardrails

| Risk | Required response |
|------|-------------------|
| Pre-existing or unrelated user changes | Record the baseline; leave them untouched; stage only this change |
| Secrets, credentials, tokens, keys, or unsafe local config | Keep them out of the index; fix ignore rules; track only safe templates |
| Destructive or costly action, production deployment, or applying a stateful migration | Confirm the target, impact, recovery path, and required authority before acting |
| Work expanding beyond the requested outcome | Stop at the planned boundary; ask before taking on a materially different concern |
| A check fails | Determine whether this change caused it; fix regressions from this work, otherwise preserve baseline evidence and report it |

## 1. Establish the Baseline

Before editing:

- Find the project root and inspect `git status --short` and relevant diffs when Git is present.
- Read applicable `AGENTS.md`, `README.md`, contribution guidance, package scripts, test configuration, CI, and nearby code.
- State the requested outcome and the evidence that will demonstrate it.
- Identify affected contracts, callers, data, migrations, credentials, deployment, cost, and destructive-action risks.
- Identify the repository-provided commands that cover the likely change.
- Use existing architecture, conventions, dependencies, and tooling unless the task requires a departure whose benefit is explicit and proportionate.

Initialize Git only for a clearly scoped project-initialization task, when requested, or when version control is part of the acceptance criteria.

For a small reversible ambiguity, state the assumption and proceed. Ask before acting when the answer could change the design, expose secrets, lose data, incur cost, or affect deployment.

**Complete when:** the outcome and evidence are recorded, verification commands are named, and every uncertainty is resolved or recorded with its impact.

## 2. Plan the Smallest Complete Change

For non-trivial work, write a short plan that:

- Splits the outcome into independently verifiable vertical slices that leave the repository buildable.
- Assigns every requested outcome to a slice.
- Names likely code, tests, contracts, migrations, documentation, and risk points.
- Gives every slice a focused verification method.
- Uses a disposable spike only when an unknown could invalidate the approach.

For a tiny fix, use one slice: inspect, change, verify, report. Keep the plan current as slices complete.

**Complete when:** every requested outcome and identified risk has an implementation or verification path.

## 3. Implement to the Quality Gate

For each vertical slice:

1. Establish the smallest appropriate evidence:
   - For new or changed behavior, add a check that fails for the missing behavior.
   - For a bug, reproduce the failure before fixing it when practical.
   - For a refactor, establish characterization or existing regression coverage.
   - For documentation, configuration, migrations, or generated output, use the most direct structural, build, dry-run, or manual check.
   - If no suitable harness exists, add a minimal one when proportionate; otherwise explain the manual evidence.
2. Make the smallest complete change using existing project conventions.
3. Account for every applicable quality boundary:
   - Preserve or deliberately update public contracts, callers, schemas, compatibility, and migrations.
   - Handle relevant inputs, edge cases, failure paths, cleanup, retries, and concurrency.
   - Protect security, privacy, authorization, and secret boundaries.
   - Keep names, control flow, dependencies, and ownership clear; prefer concrete code until a stable abstraction or domain boundary justifies extraction.
   - Consider performance, resource use, observability, rollout, and rollback in proportion to the change's risk.
   - Update tests, documentation, examples, and operational instructions with the behavior they describe.
4. Run the focused check plus applicable format, lint, typecheck, build, or migration checks for the touched area.
5. Inspect the diff for scope, correctness, secrets, generated noise, stale instructions, and accidental changes.
6. Commit only when requested or required by the established workflow. Follow the repository's commit convention and stage only the verified slice. For stacked pull requests, keep layers ordered bottom-up and follow the repository's branch and merge workflow.

When no commit convention exists, use `<type>: <summary>` and add a body when the reason is not obvious.

**Complete when:** the requested outcome is demonstrated by the slice's named evidence; each applicable quality boundary is reflected in code, tests, documentation, or a recorded risk; focused checks pass; and the diff contains one logical concern.

## 4. Apply Hygiene Only Where Needed

On project initialization, or when the task exposes a relevant gap:

- Maintain a secret-safe `.gitignore` for local secrets, dependencies, outputs, caches, logs, OS/editor files, and stack artifacts. Keep safe templates such as `.env.example` tracked.
- Maintain `README.md` when purpose, setup, usage, operation, or verification instructions are missing or changed.
- Maintain `AGENTS.md` when future agents need repository-specific commands, conventions, architecture notes, safety constraints, or protected areas.
- Remove stale documentation or configuration when replacing it.

Use existing lint, hook, and CI tooling. Add new quality tooling only when requested, required by the task, or justified by an explicit and proportionate benefit.

**Complete when:** the files needed to build, verify, operate, and continue the changed work are accurate and secret-safe, without unrelated process churn.

## 5. Verify the Whole Change

Before declaring completion or preparing a push:

- Run the broadest practical relevant test suite.
- Run repository-provided build, typecheck, lint, format, pre-commit, migration, and packaging checks that cover the changed files.
- Manually verify user-facing or operational behavior not adequately covered by automation and capture the evidence.
- Review the final diff and `git status --short`; account for every changed file.
- Map each requested outcome to passing evidence.
- If a check fails, establish whether it is a regression from this work. Fix in-scope regressions; preserve evidence and ask before expanding into unrelated repairs.
- Resolve every remaining in-scope failure, or obtain explicit user acceptance and record the risk.

**Complete when:** every requested outcome and changed file is accounted for, relevant checks pass, the final repository state is understood, and every skipped check or accepted risk has a recorded reason.

## 6. Report Evidence and Continuation State

Report:

- What changed and why, including affected contracts or migrations.
- Exact checks run and their results, including relevant manual evidence.
- Final repository state and commits created, if any.
- Skipped checks, baseline failures, accepted risks, remaining work, and decisions needed.

If work stops before completion, record completed work, the current slice, the next action, and the exact verification already run. When an approved plan or V1 milestone completes, stop and offer a concise handoff so follow-up features start in a fresh session rather than stacking onto the same thread.

**Complete when:** another person or agent can verify the result and continue without rediscovering the repository state or prior decisions.
