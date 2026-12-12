---
name: multi-model-review
description: Run a parallel multi-model code or architecture review combining native swarm models with Codex CLI (such as gpt-6.3-astra), validate findings as judge, and fan out disjoint fix implementation. Use when auditing a codebase for weakspots, bugs, security issues, or bottlenecks, reviewing a high-risk PR or subsystem across multiple models, or pairing Codex CLI with swarm reviewers.
---

# Multi-Model Review

Run independent models in parallel against one pinned commit using orthogonal review lenses, validate every finding against live source before editing, and fan out accepted fixes across disjoint file slices.

## Setup and Scope Sizing

1. Confirm a clean commit before spawning reviewers (`git rev-parse HEAD`, `git status --short`). Point every reviewer at the same `HEAD`.
2. Discover available models dynamically before building the roster:
   - Query the harness's model list (for example `swarm(action: "models", all: true)`). Pick distinct model families across slices rather than duplicating one model.
   - Verify Codex CLI availability (`codex --version`, plus `codex exec --help` if unsure of flags).
3. Match roster size to scope:
   - **Focused PR or feature review (2 models):** 1 adversarial security/logic reviewer plus Codex CLI (`gpt-6.3-astra` or current flagship) on cross-cutting edge cases and failure modes.
   - **Full-stack codebase audit (4 to 6 models):** 1 reviewer per orthogonal subsystem slice plus Codex CLI on cross-boundary seams (protocol drift, cross-language invariants, network failure modes, end-to-end scaling bottlenecks).

### Model-to-Lens Pairing

Assign one sharp lens per model with intentional overlap only at subsystem boundaries so convergent findings carry extra confidence. Substitute current equivalents from the same families as models evolve:

| Model family | Strongest review lens |
| --- | --- |
| Codex CLI (`gpt-6.3-astra`) | Cross-boundary contracts, cross-language drift, protocol evolution, network failure modes, end-to-end bottlenecks |
| Opus family | Adversarial security, auth/approval bypasses, live repro proofs in `/tmp` |
| Carbon / high-precision family | Low-level confinement, parsers, serialization, wire/protocol parity |
| Hydrogen / runtime family | Server lifecycles, concurrency, locking, shutdown races, resource leaks |
| Neon / UI family | Native client state, view identity, redraw churn, platform lifecycles |
| Sonnet family | Web/PWA durability, caching, reconnect UX, browser edge cases |

## Stage 1: Read-Only Parallel Fan-Out

1. Create a scratch directory outside the repository worktree (such as the session scratch directory or `/tmp/multi-model-review-<short-sha>`).
2. Launch all native reviewers and Codex CLI in the same parallel wave:
   - **Native swarm reviewers:** When a multi-model `swarm` tool is available, spawn each reviewer with `swarm(action: "add", workspace: "inherit", model: "<model>", ...)` so all reviewers read the shared checkout without cloning. Otherwise use read-only subagents.
   - **Codex CLI reviewer:** Write its prompt to `<scratch>/review-astra-prompt.md` and run non-interactively in the background so it never stalls on interactive approvals:
     ```bash
     codex exec -m gpt-6.3-astra -s read-only -C <repo-root> -o <scratch>/review-astra.md - < <scratch>/review-astra-prompt.md
     ```
3. Include this brief contract for every reviewer:
   - **Read-only rule:** Inspect code and run read-only lookups only. Never edit repository files, commit, or leave build outputs in the worktree. Any probe script or reproduction test goes in `/tmp` and is deleted before reporting.
   - **Design context first:** Read repository instructions (`AGENTS.md`, `CLAUDE.md`) and architecture/decision logs first so intentional trade-offs are not flagged as defects.
   - **Explicit slice ownership:** Name the exact directories or subsystems owned, state which slices belong to peer reviewers, and call out shared seams to cross-check.
   - **Severity rubric:**
     - **P0:** Security bypass, crash, data loss, or broken core user flow.
     - **P1:** Confirmed logic bug, high-impact bottleneck, or cross-client parity gap.
     - **P2:** Architectural weakness, maintainability debt, or defense-in-depth hardening.
   - **Evidence bar:** Require exact `file:line`, concrete trigger or reproduction mechanism, impact, and minimal recommended fix for every finding. Skip speculative style nits.
   - **Compact board output:** Write the full report to `<scratch>/review-<name>.md`. Return only severity counts, top P0/P1 one-line headlines, and the report path so the coordinator thread stays scannable.
4. Wait reactively (`swarm_wait` or background-task completion; never poll with `sleep`).
5. Once all reviewers finish, verify every `<scratch>/review-<name>.md` is non-empty, confirm `git status --short` is still clean, and retire read-only reviewers before starting Stage 2.

## Stage 2: Judge and Validate (Gate Before Any Edit)

Treat every reviewer finding as an unverified hypothesis until confirmed in live source. Never send raw reviewer output directly to implementers.

1. Read every full scratch report, not just summary posts.
2. Weight convergence: issues surfaced independently by 2 or more models at overlapping seams are high-signal priorities. Verify single-model findings line by line against current source and existing tests.
3. Classify every finding into one of three buckets:
   - **Accept:** Confirmed bug, bottleneck, or high-value hardening within scope.
   - **Defer:** Real issue that requires risky live-data/auth migration, coordinated multi-host rollout, or an out-of-scope rewrite. Record it explicitly for follow-up.
   - **Reject:** False positive, already mitigated at another layer, or contradicts a documented design decision. Note the concrete refutation.
4. Lock shared contracts upfront: when accepted fixes cross languages, packages, or client/server boundaries (canonical IDs, wire formats, validation rules), write out the exact contract and shared test vectors before any edits begin.
5. For review-only requests, stop here and deliver the validated triage (accepted, deferred, rejected with file references) before changing any code. Continue to Stage 3 only when implementation is requested.

## Stage 3: Disjoint Fix Fan-Out and Verification

1. Create a task branch from the clean base commit if currently on a default or protected branch.
2. Partition accepted fixes:
   - For small or tightly coupled changes, implement sequentially in one workspace.
   - For multi-subsystem fix sets, partition strictly by disjoint file ownership across 2 to 4 isolated `workspace: "share"` workers (for example backend/host, web/shared, native client). Guarantee zero file overlap between workers.
3. Give each fixer only its validated items, exact shared contracts and test vectors, owned paths, and required checks. Require focused regression tests (including bypass tests for security or guard changes) and a clean commit on its isolated branch.
4. Integrate before retiring workers: cherry-pick or merge each fixer's commit(s) onto the coordinator's task branch, inspect cross-seam diffs for parity, and only then kill isolated workers (killing deletes their workspace).
5. Run full repository verification (typecheck, lint, unit/integration tests, and builds across every touched platform). Fix any failure at the root cause.
6. Remove temporary `/tmp` repros, verify `git status --short` is clean, and report validated triage outcomes (accepted, deferred, rejected), landed fixes, and actual verification results.

## Common Pitfalls

- **Duplicate prompts dilute findings:** Asking every model to review the whole repository wastes tokens on shallow overlap. Orthogonal slices with seam overlap find deeper bugs and enable real cross-validation.
- **Skipping decision docs breeds false positives:** Point reviewers to `AGENTS.md` and architecture decision logs first.
- **Unchecked fixes break working code:** Reviewers miss call-site guards or intentional fallbacks. Validate every P0/P1 against source before scheduling a fix.
- **Interactive CLI stalls:** Run Codex CLI with `codex exec -s read-only -C <repo> -o <out> - < <prompt>` so background runs never wait for terminal input.
- **Premature worker cleanup loses commits:** Land commits from `workspace: "share"` or `"branch"` workers onto the task branch before calling `swarm(action: "kill", ...)`.
