---
name: optimization-run
description: Run a repo-scoped hardening and optimization sprint across dependencies, fuzzing, dead code, flaky tests, CI speed, resource use, and docs, ending on a verified branch.
disable-model-invocation: true
argument-hint: "[lanes or exclusions, e.g. 'fuzz resources' or 'skip deps']"
---

# Optimization run

Run a structured, multi-lane hardening sprint on a single repository. Every lane ends with measured evidence on a task branch; "nothing found" is a valid result. Preserve public contracts (APIs, CLI flags, tool schemas, config formats) by default; defer contract-breaking fixes to **Needs your input**, and call out any intentional behavior fix for a verified bug in the report.

## Scope and endpoint

This skill runs repository-scoped engineering lanes and stops at clean per-lane commits on a task branch with a measured ledger when commits are authorized (or at verified uncommitted changes on the task branch if commits were not requested). Landing (push, PR, merge, task-branch cleanup) and deploy (app store upload, device install, container rollout) are not lanes. Execute them only when explicitly requested in the same turn, after the final gate passes.

Temporary worker worktrees and worker branches created by this run are cleaned up in-scope once their commits are integrated and verified.

## Platform references

Load every guide whose platform appears in the repository (both for mixed monorepos); skip both when neither matches. Always read the guide's **Host** section first, plus the section for your assigned lane.

- Apple (iOS, macOS, Xcode, SwiftPM): [platforms/apple.md](platforms/apple.md)
- Linux and Docker services (Ubuntu, systemd, Docker Compose, server apps): [platforms/linux-docker.md](platforms/linux-docker.md)

## 1. Preflight

Steps 1 to 3 and 5 to 7 are strictly read-only. Create the task branch or worktree in Step 4 only when implementation is authorized (otherwise stay report-only).

1. Read repository instructions (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `README.md`). Repository rules override generic advice here.
2. Check `git status --short`, `git worktree list`, and recent active branches. Record pre-existing dirty paths as off-limits without stashing or reverting them. Stop and confirm if another active worktree or session appears to be editing the same repository. If the caller's checkout is dirty or sits on a live deployment directory, integrate on a task branch inside a clean separate worktree or clone outside that path.
3. If the directory is not a Git repository, stop after preflight and ask whether to run `git init` with a baseline commit or stay report-only. Never run destructive lanes without undo history.
4. Workspace setup (once implementation is authorized): record `BASELINE_BRANCH` and `BASELINE_SHA`. If starting on a default or protected branch, create a task branch (for example `chore/optimization-run`) from `BASELINE_SHA`; otherwise reuse the existing task branch.
5. Locate the repository's verification gate (build, test, lint, typecheck, localization, or CI script). If no automated gate exists, report behavior-changing lanes as blocked until you add a minimal check or the user approves proceeding.
6. Capture **Before** baselines:
   - build, lint, and typecheck status;
   - full test status, total count, passing/failing/skipped test sets, and wall-clock runtime (median and spread across 3 runs for CI/speed claims);
   - CI or local verification script runtime (noting warm vs. cold cache state);
   - flake rate over repeated runs if flakiness is suspected;
   - direct and total dependency counts plus audit findings (high/critical CVEs);
   - resource metrics with stated method and sampling window (if applicable);
   - doc file and line counts.
7. If baseline checks are already red, pause and report the failing baseline instead of fixing unrelated breakage or weakening tests to hit green.

**Done when:** `BASELINE_SHA`, off-limits paths, task branch (and separate worktree if needed), platform guides, explicit file-ownership map, verification commands, and baseline measurements are recorded.

## 2. Lanes and evidence bars

Run all seven default lanes below, or only the subset/exclusions passed as arguments. Opt-in lanes are excluded from default runs and execute only when explicitly named in arguments. Do not invent cosmetic churn to tick a lane box; record zero-yield lanes under **Measured, unchanged**.

| Lane | Scope | Done means |
| --- | --- | --- |
| `deps` | Remove unused packages and zero-value wrappers replaceable by native stdlib; update runtime, dev, and container base-image deps (patch, minor, security) via the repo's package manager or pin scripts; audit without `--force`. | Builds and tests pass; removed packages have zero references across code, tests, scripts, configs, CI, Dockerfiles, and dynamic imports; stdlib replacements keep the minimum supported runtime; breaking majors and unpatched high/critical CVEs (package, version, advisory, fix) are deferred and flagged. Global host toolchains remain untouched. |
| `fuzz` | Audit crash, trap, numeric overflow, parsing, framing, and path-traversal seams; write fast deterministic seeded fuzz or property tests running strictly offline/in-process (or in isolated temp/ephemeral fixtures) with bounded time, iteration, and memory caps. | Every confirmed crash is fixed (or deferred to **Needs your input** if fixing changes API or schema contracts) and covered by a permanent regression test. Keep raw generated corpora out of Git. |
| `dead-code` | Remove verified zero-caller internal code, imports, helpers, unused assets, and low-value tests (tautological mock-only assertions, runtime tests that only re-check what the type system guarantees, duplicate permutations hitting the same branch, dead or permanently skipped tests). | Zero references across code, tests, scripts, and runtime wiring (reflection, config, manifests, routes, cron, env flags, conditional compilation, persisted schemas/migrations). Integration, contract, serialization, boundary, security, concurrency, and regression tests are preserved. Public/exported APIs, CLI flags, config keys, and externally reachable endpoints are flagged, never deleted, unless documented internal. |
| `flakes` | Reproduce flaky tests first, replace blind sleeps, wall-clock deadlines, shared state, and race conditions with deterministic synchronization and isolated temp/defaults state with cleanup. | Pre-fix failure rate recorded when reproducible; passes targeted high-iteration stress (at least 50 iterations, or 10 to 20 relaunch iterations for heavy simulator tests, with retries disabled) plus at least 2 back-to-back full runs. Zero added retries, skips, widened sleeps, or weakened assertions. |
| `ci` | Speed up CI workflows, verification scripts, or slow test harnesses without dropping coverage, security scans, or policy checks. | For local checks, 3-run median and spread recorded before and after under matching cache state (claim a win only when delta exceeds spread). For remote-only CI configs, run syntax/schema validation and mark wall-clock delta pending first CI run. Paid runner or tier changes are flagged, not applied. |
| `resources` | Cut excessive CPU wakeups, RAM retention/leaks, disk/SSD write amplification, missing timeouts, unbounded caches, and FD/socket/pool leaks. Skip speculative micro-optimizations that hurt readability. | Before/after measurement (or documented structural I/O reduction when runtime profiling is unavailable) paired with a stated behavior invariant and a test proving it still holds. |
| `docs` | Run after code lanes are integrated. Update setup, commands, flags, and architecture notes to match live code; keep env vars with placeholders, non-obvious ops, unwritten conventions, and any sections repository instructions require; prune stale boilerplate tutorials, finished phase logs, and cross-file duplication. | Every cut is listed in the report; decision records (ADRs) are preserved; paths and flags match live code. |
| `invariants` (opt-in) | Run only when explicitly requested in arguments (for example `invariants` or `state-machines`). Map implicit state machines, invalid transitions, race conditions, lost updates, or evaluator/grader verdict logic; replay recorded traces read-only where available. | Every confirmed state, race, or grading defect has an explicit guard or transition fix plus a regression test (and read-only trace-replay diff if applicable). |

When `deps`, `fuzz`, `resources`, `invariants`, or `docs` judges behavior governed by an active protocol or moving standard (for example MCP, OpenAPI, web APIs, or container specs), verify the current official specification first; if unreachable, mark the finding unverified. When any lane edits HTML, CSS, or client-side JavaScript, verify current modern web platform standards and accessibility requirements before finalizing.

## 3. Orchestration

1. **Dependencies first when shared.** Run `deps` first and alone if it changes shared lockfiles, runtime versions, or compile-time APIs, then re-capture baselines before remaining lanes branch off it. Parallelize `deps` only when its pins are isolated.
2. **Skip zero-yield lanes and partition cleanly.** Skip spawning a worker for any lane whose preflight scan finds nothing worth changing, and record the scan evidence under **Measured, unchanged**. On repos under roughly 25 source files, run active lanes sequentially. On larger repos, publish an explicit file/module ownership map assigning shared files (manifests, lockfiles, generated files, shared test helpers, string catalogs) to one owner before fan-out. Bootstrap each isolated worktree with documented setup/pin prerequisites so tests do not silently skip. Give each worker its lane, its platform **Host** section plus lane section, off-limits paths, and build/check rules.
3. **Cross-lane handoffs.** If a worker spots a defect or dead symbol inside another lane's owned file, report `file:line`, trigger, and smallest fix to the owning worker instead of editing across boundaries.
4. **Respect host limits.** Enforce concurrency caps from the loaded platform guides. Redirect verbose build and test output to log files outside tracked paths (or verified gitignored paths) and remove scratch logs on exit.
5. **One commit per lane.** Stage only owned paths explicitly (never `git add -A` or `git add .`). Follow repository commit conventions with clean user authorship (no AI trailers or agent attribution). Integrate worker commits with `git cherry-pick` so history stays linear and bisectable.
6. **Final gate (sequential).** After all code lanes integrate, run `docs` and commit it. Then run a fresh, independent, read-only `verifier` (inheriting no author context) against `BASELINE_SHA..HEAD`:
   - run the full verification gate at least 2 times back to back;
   - re-run the dependency audit and capture **After** values for every **Before** metric;
   - compare test totals, failing set (subset of baseline), and skipped set (no new skips; explain any drop in total from deleted tests);
   - review `git diff <BASELINE_SHA>..HEAD` and `git log <BASELINE_SHA>..HEAD` for broken public contracts (APIs, CLI flags, schemas, config formats), edits to off-limits paths, masked races, weakened assertions, questionable test deletions, dropped invariants, doc accuracy, leaked secrets, and clean commit metadata.
   If `verifier` fails, bisect by lane commit, fix the offending lane (or revert it and list it under **Needs your input**), and re-run `verifier`. Stop after 2 failed fix attempts for the same root cause with no new diagnostic signal and report the blocker.

**Done when:** all active lanes are integrated on the task branch, `docs` is committed, `verifier` passes against final `HEAD`, working tree matches the preflight dirty set, and temporary worker worktrees and branches created by this run are removed.

## 4. Report and handoff

Deliver a concise **Before vs. after** table (dependencies and CVEs, test count and runtime, build/lint/typecheck status, measured CI or resource deltas with units/window/cache state, and doc footprint). Back every cell with command output from this run; mark skipped or unmeasured items `not measured`. Follow with a three-part ledger:

1. **Changed with evidence:** per lane, commit SHA, touched files, before/after numbers (with units, window, and cache state), preserved invariants, and any intentional bug-fix behavior changes.
2. **Measured, unchanged:** lanes checked or skipped with scan evidence (and why nothing changed).
3. **Needs your input:** deferred major upgrades, unpatched CVEs, global toolchain updates, missing or red baseline gates, contract-breaking bug fixes, ambiguous dead code, reverted lanes, or optional follow-ups.

If push, PR, merge, task-branch cleanup, or deploy was explicitly requested, proceed through the repository's documented Git and release workflow now that the final gate is green.
