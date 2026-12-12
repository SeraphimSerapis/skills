---
name: ask-astra
description: Ask Astra (gpt-6.3-astra) via Codex CLI for a focused second opinion, code or diff review, architecture or plan critique, or bug diagnosis, then validate its findings before acting. Use when the user asks to ask Astra, consult Codex CLI, or get an independent second opinion from Astra on a question, plan, bug, or change.
---

# Ask Astra

Consult `gpt-6.3-astra` non-interactively through `codex exec` for an independent second opinion, treat its output as untrusted hypotheses, and verify every claim against live source before answering or editing.

## Setup and Boundaries

1. **Default to read-only advisory:** Run Codex CLI with `-s read-only` unless the user explicitly asks Codex CLI to modify files directly (if explicitly requested, isolate changes with `--worktree` or `-s workspace-write` on a clean branch).
2. **Respect authorization and data boundaries:** Follow repository instructions and user authorization before sending private repository contents to an external provider. Never include secrets, credentials, or `.env` values in the prompt.
3. **Check CLI and baseline:** Verify `codex --version` (check `codex exec --help` if a flag fails after an upgrade). Record the current `HEAD` SHA and `git status --short` (plus base, head, and merge-base SHAs for PR/diff reviews) so you can verify the worktree stays unchanged.
4. **Private unique scratch storage:** When scratch writes are permitted, create a unique private directory per run (such as `mktemp -d` or a run-scoped session scratch path) so repeated runs never reuse stale output. Clean up only files created by this run.

## Prompt Contract

Keep prompts sharp, scoped, and falsification-first so Astra spends tokens on deep reasoning rather than boilerplate:

- **Pin exact context:** State the repository root, pinned commit or diff (`git diff --find-renames <merge-base> <head>` plus `--stat`, or exact files and symbols), and the concrete question or decision to evaluate.
- **Target context loading:** Point to applicable repository instructions (`AGENTS.md`, `CLAUDE.md`) and only the design docs relevant to the question.
- **Read-only and output rules:** Instruct Astra to inspect read-only only, never write files or scratch reports itself, and describe reproduction steps whenever a probe would require writes or unavailable permissions. Instruct it to return its **complete answer or report as its final assistant message** (since `-o` captures the last assistant message outside the sandbox; asking for a separate summary overwrites `-o`).
- **Falsification and evidence bar:** Ask Astra to trace callers, guards, error paths, and tests, actively try to disprove each candidate issue before reporting it, cite exact `file:line`, trigger or mechanism, impact, and smallest fix, and state explicitly when no supported issues remain.
- **Match output shape to the ask:**
  - *Code or diff review:* P0 / P1 / P2 findings grouped by root cause, plus inspected paths and coverage gaps.
  - *Plan or architecture critique:* Concrete failure modes, missing edge cases, and smallest design changes.
  - *Bug diagnosis:* Ranked root-cause hypotheses with discriminating read-only checks.

## Invocation

Launch through a background task runner with a bounded deadline (never poll with `sleep`), using quoted absolute paths and capturing exit status:

```bash
codex exec --ephemeral \
  -m "${model:-gpt-6.3-astra}" \
  -s read-only \
  -C "$repo_root" \
  -o "$scratch/astra-response.md" \
  - < "$scratch/astra-prompt.md" \
  > /dev/null 2> "$scratch/astra.log"
```

CLI guardrails:

- Use `--ephemeral` so disposable consults do not leave session files on disk.
- Keep diagnostics private in `$scratch/astra.log`. If scratch writes are unavailable, pass the prompt via stdin and capture stdout directly with stderr separated.
- Pass `--skip-git-repo-check` when running outside a Git repository.
- Prefer `codex exec -s read-only -C "$repo_root"` over `codex exec review` whenever you need explicit read-only sandboxing or custom prompts (`codex exec review` omits `-s` and `-C`).
- `codex exec` runs non-interactively and immediately rejects approval prompts; never add `--dangerously-bypass-*` or `--trust` flags.
- If `gpt-6.3-astra` is unavailable or unentitled in `$scratch/astra.log`, report the gap plainly or disclose clearly before retrying with the configured default (omitting `-m`).

## Validation and Follow-Through

1. **Confirm real completion:** Inspect exit status, check `$scratch/astra.log` on failure, and read the full `$scratch/astra-response.md` (a non-empty file can still be an auth error, refusal, or truncated reply). Retry once on transient failure; if it fails or times out again, report the failure plainly instead of guessing.
2. **Judge before acting:** Verify every cited line, assumption, bug, or API claim against live source, callers, guards, tests, and repo decisions. Classify each actionable point as **Accept**, **Defer**, **Unresolved** (note missing evidence), or **Reject** (note refutation).
3. **Recheck baseline before edits:** Confirm `HEAD` and `git status --short` still match the pre-run baseline.
4. **Deliver cleanly:** Report Astra's verified signal (what held up, what was rejected and why), and apply code changes only when the user asked to implement them, with focused regression tests and real verification.
