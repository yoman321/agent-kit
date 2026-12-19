# Agent kit

The rules, skills and agents for Claude Code sessions, shared by every project. The shared parts stay here and reach every project through links in `~/.claude`. A project only holds its own facts.

## What is here

| File | What it is | Where it is used |
|---|---|---|
| `AGENTS.md` | Fixed rules: sessions, stop-and-ask, tests first, boundaries | Shared, through `~/.claude/CLAUDE.md` |
| `.claude/skills/` | `triage`, `feature`, `investigate`, `project-status`, `research` | Shared, through `~/.claude/skills/` |
| `.claude/agents/` | `planner`, `plan-grader`, `build-reviewer` | Shared, through `~/.claude/agents/` |
| `CLAUDE.md` | Loads `docs/project.md` | Copied into each project |
| `.claude/settings.json` | Deny rules and sandbox | Copied; add the package hosts the project needs |
| `docs/project.md` | Commands, stack, style, invariants | Copied; fill in every `<...>` |
| `docs/gotchas.md` | Symptom → fix. Starts with the sandbox ones | Copied; grows as you go |
| `handoff.md`, `BACKLOG.md`, `plans/` | Where the work stands | Copied; agents keep them |

The skills and agents never name a project. They read the project's facts from `docs/project.md`, by heading: Commands → Verify, Databases, Routes; Stack → Paid calls; Invariants. Keep those headings.

## Once per computer

Run these in your own terminal: the sandbox keeps `~/.claude` read-only for agents.

```bash
ln -s ~/Desktop/agent-kit/.claude/skills/* ~/.claude/skills/
```

```bash
mkdir -p ~/.claude/agents && ln -s ~/Desktop/agent-kit/.claude/agents/* ~/.claude/agents/
```

```bash
echo '@~/Desktop/agent-kit/AGENTS.md' >> ~/.claude/CLAUDE.md
```

A new skill or agent added to the kit later needs its own `ln -s` line. A change to one that is already linked needs nothing.

## New project

```bash
rsync -a --ignore-existing --exclude .git --exclude KIT.md --exclude AGENTS.md --exclude .claude/skills --exclude .claude/agents ~/Desktop/agent-kit/ <new-project>/
```

`--ignore-existing` means a file the project already has is never overwritten. Then:

1. Fill in `docs/project.md`. Start with Commands → Verify; the `feature` skill cannot finish without it.
2. In `.claude/settings.json`, add the hosts the package manager needs to `allowedDomains` (Go: `proxy.golang.org`, `sum.golang.org`; Python: `pypi.org`, `files.pythonhosted.org`; npm: `registry.npmjs.org`). Add a deny rule for any command that costs money.
3. A skill for this project only goes in its `.claude/skills/`, with a name the kit does not use: a shared skill wins a name clash.
4. Commit.

## Changing the shared parts

Edit them here and commit. Every project sees the change at its next session. Nothing to copy.

## Sessions without your `~/.claude`

Cloud sessions, other computers and other people start from the repo alone, so they get no shared rules or skills. For a project that needs them there, copy the shared parts in:

```bash
rsync -a ~/Desktop/agent-kit/AGENTS.md <project>/ && rsync -a ~/Desktop/agent-kit/.claude/skills ~/Desktop/agent-kit/.claude/agents <project>/.claude/
```

Then add `@AGENTS.md` to that project's `CLAUDE.md`. On your own computer the rules then load twice; that costs tokens but breaks nothing.
