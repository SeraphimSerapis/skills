# AGENTS.md

This repo is a collection of agent skills. Agents working here maintain the
skills; they do not write application code.

## Layout

```
<skill-name>/
  SKILL.md            # required: frontmatter + instructions
  agents/             # optional: harness config (openai.yaml etc.)
```

## Rules

- **One directory per skill.** The directory name is the skill name; keep it
  `kebab-case`.
- **`SKILL.md` frontmatter is mandatory** and must include at least `name` and
  `description`. The description is what the agent uses to decide when to load
  the skill — make it concrete about triggers ("Use when…").
- **Skills must be self-contained.** Everything the skill needs lives in its
  directory; no cross-skill imports.
- **No secrets or personal data.** These skills are shared publicly. Keep
  credentials, tokens, and private info out; use placeholders and safe
  templates.
- **Keep instructions directive.** Write for an agent that will execute the
  skill: concrete steps, guardrails, and outputs — not essays about intent.
- **Update `README.md`** when adding, renaming, or removing a skill: adjust
  the index table and install notes.
- **One commit per change**, atomic and descriptive. Verify with
  `git status --short` and `git diff` before committing.
