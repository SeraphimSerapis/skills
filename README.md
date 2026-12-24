# Personal Agent Skills

A collection of agent skills I use daily and share with others. Each skill is a
self-contained directory with a `SKILL.md` (plus any supporting files) that any
agent harness can load.

## Skills

| Skill | What it does |
|-------|--------------|
| [ask-astra](ask-astra/) | Consults `gpt-6.3-astra` via non-interactive `codex exec` for a focused second opinion, code or diff review, plan critique, or bug diagnosis, with source validation before acting. |
| [ask-pi](ask-pi/) | Consults a model configured in local `pi` CLI via read-only `pi -p` for a focused second opinion or large-context review, with source validation before acting. |
| [gh-maintainer-review](gh-maintainer-review/) | Maintainer PR review for standalone and stacked pull requests with a frozen acceptance checklist and detached-HEAD checkouts: `INITIAL_REVIEW` for first adversarial assessment, `FOLLOWUP_REVIEW` for bounded verification, and `APPLY_REMEDIES` for authorized maintainer patches. |
| [multi-model-review](multi-model-review/) | Independent multi-model PR, codebase, architecture, and spec reviews across native models, Codex CLI, and `pi` CLI, with source-verified triage, model-signal comparison, and optional coordinated fixes. |
| [optimization-run](optimization-run/) | Manual-only repo-scoped hardening sprint across dependencies, fuzzing, dead code, flaky tests, CI speed, resource use, and docs, with Apple and Linux/Docker platform guides. |
| [socialvoice](socialvoice/) | Drafts and revises LinkedIn and X posts in my social voice — technical-executive tone, brief-first workflow, channel-aware (LinkedIn, X single/long post, thread). Disabled for model self-invocation. |
| [vertical-slice-delivery](vertical-slice-delivery/) | Disciplined code delivery: smallest complete change that is scoped, verified, and resumable. Baseline-first, repository-aware checks, atomic commits, evidence-based handoff. For implementations, refactors, migrations, review-ready changes. |

## Installation

Copy or symlink each skill directory into your agent's skills folder:

```bash
git clone <this-repo-url> ~/agent-skills
mkdir -p ~/.pi/agent/skills
ln -s ~/agent-skills/ask-astra ~/.pi/agent/skills/
ln -s ~/agent-skills/ask-pi ~/.pi/agent/skills/
ln -s ~/agent-skills/gh-maintainer-review ~/.pi/agent/skills/
ln -s ~/agent-skills/multi-model-review ~/.pi/agent/skills/
ln -s ~/agent-skills/optimization-run ~/.pi/agent/skills/
ln -s ~/agent-skills/socialvoice ~/.pi/agent/skills/
ln -s ~/agent-skills/vertical-slice-delivery ~/.pi/agent/skills/
```

For pi, skills in `~/.pi/agent/skills/<name>/SKILL.md` are discovered
automatically. Other agents typically use `~/.agents/skills/` or a per-project
`.agents/skills/` — same layout, same symlink trick.

## Layout

```
<skill-name>/
  SKILL.md            # frontmatter (name, description) + instructions
  agents/             # optional agent-harness config (e.g. openai.yaml)
```

See [AGENTS.md](AGENTS.md) for how to add or update a skill in this repo.
