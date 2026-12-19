# Agent kit

The rules, skills and agents for Claude Code sessions, ready to drop into a new project. Delete this file after setup.

## What is here

| File | What it is | Change it per project? |
|---|---|---|
| `AGENTS.md` | Fixed rules: sessions, stop-and-ask, tests first, boundaries | No (only the security list, if it does not fit) |
| `CLAUDE.md` | Loads `AGENTS.md` and `docs/project.md` | No |
| `.claude/skills/` | `triage`, `feature`, `investigate`, `project-status`, `research` | No |
| `.claude/agents/` | `planner`, `plan-grader`, `build-reviewer` | No |
| `.claude/settings.json` | Deny rules and sandbox | Add the package hosts the project needs |
| `docs/project.md` | Commands, stack, style, invariants | Yes: fill in every `<...>` |
| `docs/gotchas.md` | Symptom → fix. Starts with the sandbox ones | Grows as you go |
| `handoff.md`, `BACKLOG.md`, `plans/` | Where the work stands | Agents keep them |

The skills and agents never name a project. They read the project's facts from `docs/project.md`, by heading: Commands → Verify, Databases, Routes; Stack → Paid calls; Invariants. Keep those headings.

## New project

```bash
rsync -a --ignore-existing --exclude .git --exclude KIT.md ~/Desktop/agent-kit/ <new-project>/
```

`--ignore-existing` means a file the project already has is never overwritten. Then:

1. Fill in `docs/project.md`. Start with Commands → Verify; the `feature` skill cannot finish without it.
2. In `.claude/settings.json`, add the hosts the package manager needs to `allowedDomains` (Go: `proxy.golang.org`, `sum.golang.org`; Python: `pypi.org`, `files.pythonhosted.org`; npm: `registry.npmjs.org`). Add a deny rule for any command that costs money.
3. Commit.

## Updating a project from the kit

The shared files are `AGENTS.md`, `CLAUDE.md`, `.claude/skills/`, `.claude/agents/`. Change them here first, then copy them over:

```bash
rsync -a ~/Desktop/agent-kit/AGENTS.md ~/Desktop/agent-kit/CLAUDE.md <project>/ && rsync -a ~/Desktop/agent-kit/.claude/skills ~/Desktop/agent-kit/.claude/agents <project>/.claude/
```

Run it in your own terminal: the sandbox keeps `AGENTS.md` and `.claude/` read-only for agents.
