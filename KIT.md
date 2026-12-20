# Agent kit

The rules, skills and agents for Claude Code sessions. The skills and agents stay here and reach every project through links in `~/.claude`. Each project gets its own copy of `AGENTS.md` and the starter files, made by the `project-setup` skill.

## What is here

| File | What it is | Where it is used |
|---|---|---|
| `.claude/skills/` | `triage`, `feature`, `investigate`, `project-status`, `research`, `project-setup` | Shared, through `~/.claude/skills/` |
| `.claude/agents/` | `planner`, `plan-grader`, `build-reviewer`, `verifier` | Shared, through `~/.claude/agents/` |
| `personal.md` | How you like replies and reports | Every session, through `~/.claude/CLAUDE.md` |
| `AGENTS.md` | Fixed rules: sessions, stop-and-ask, tests first, boundaries | Copied into each project (or shared, see below) |
| `CLAUDE.md` | Loads `docs/project.md` | `project-setup` writes each project's own, with `@AGENTS.md` too |
| `.claude/settings.json` | Deny rules and sandbox | Copied; add the package hosts the project needs |
| `docs/project.md` | Commands, stack, style, invariants | Copied; every `<...>` filled in |
| `docs/architecture.md` | How each part works: behavior, settings, versions | Copied; grows as parts are built |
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
echo '@~/Desktop/agent-kit/personal.md' >> ~/.claude/CLAUDE.md
```

A new skill or agent added to the kit later needs its own `ln -s` line. A change to one that is already linked needs nothing.

## New project

In the project folder, start Claude Code and type `/project-setup`. It copies the starter files (never over a file that exists), writes `CLAUDE.md`, reads the code to fill in `docs/project.md`, asks what the code cannot tell, runs the verify commands once, and commits.

By hand instead:

```bash
rsync -a --ignore-existing --exclude .git --exclude KIT.md --exclude CLAUDE.md --exclude .claude/skills --exclude .claude/agents ~/Desktop/agent-kit/ <new-project>/
```

```bash
printf '@AGENTS.md\n@docs/project.md\n' > <new-project>/CLAUDE.md
```

Then fill in `docs/project.md` (Commands → Verify first; the `feature` skill cannot finish without it), add the package hosts to `.claude/settings.json`, and commit.

A skill for one project only goes in its `.claude/skills/`, with a name the kit does not use: a shared skill wins a name clash.

## Changing the shared parts

Skills and agents: edit them here and commit. Every project sees the change at its next session.

`AGENTS.md`: each project has its own copy, so a change here reaches only new projects. To push it to an existing one, copy it over in your own terminal (`cp ~/Desktop/agent-kit/AGENTS.md <project>/`), after checking `diff` for that project's own changes.

To share one `AGENTS.md` instead, run `echo '@~/Desktop/agent-kit/AGENTS.md' >> ~/.claude/CLAUDE.md`, and remove `AGENTS.md` and its `@AGENTS.md` line from each project. `project-setup` sees that line and skips the copy. A project can then only add rules in `docs/project.md`, never cancel one.

## Sessions without your `~/.claude`

Cloud sessions, other computers and other people start from the repo alone, so they get no shared skills or agents. For a project that needs them there, copy them in:

```bash
rsync -a ~/Desktop/agent-kit/.claude/skills ~/Desktop/agent-kit/.claude/agents <project>/.claude/
```
