# Agent kit

The rules, skills and agents for Claude Code sessions. The skills and agents stay here and reach every project through links in `~/.claude`. Each project gets its own copy of `AGENTS.md` and the starter files, made by the `project-setup` skill.

The source of truth is the GitHub repo https://github.com/yoman321/agent-kit, branch `main`. `~/Desktop/agent-kit` is a working copy on one computer. New projects copy from GitHub, so a change reaches them only once it is pushed.

## What is here

| File | What it is | Where it is used |
|---|---|---|
| `.claude/skills/` | `triage`, `feature`, `investigate`, `project-status`, `research`, `project-setup`, `debt`, `night` | Shared, through `~/.claude/skills/` |
| `.claude/agents/` | `planner`, `plan-grader`, `build-reviewer`, `verifier` | Shared, through `~/.claude/agents/` |
| `personal.md` | How you like replies and reports | Every session, through `~/.claude/CLAUDE.md` |
| `README.md` | What this repo is, for people who visit it | The kit only; never copied |
| `AGENTS.md` | Fixed rules: sessions, stop-and-ask, tests first, boundaries | Copied into each project (or shared, see below) |
| `CLAUDE.md` | Loads `docs/project.md` | `project-setup` writes each project's own, with `@AGENTS.md` too |
| `.claude/settings.json` | Deny rules and sandbox | Copied; add the package hosts the project needs |
| `docs/project.md` | Commands, stack, style, invariants | Copied; every `<...>` filled in |
| `docs/architecture.md` | How each part works: behavior, settings, versions | Copied; grows as parts are built |
| `docs/gotchas.md` | Symptom → fix. Starts with the sandbox ones | Copied; grows as you go |
| `handoff.md`, `BACKLOG.md`, `plans/` | Where the work stands | Copied; agents keep them |

The skills and agents never name a project. They read the project's facts from `docs/project.md`, by heading: Commands → Verify, Databases, Routes; Stack → Paid calls; Invariants; Auto-merge. Keep those headings.

## Once per computer

Run these in your own terminal: the sandbox keeps `~/.claude` read-only for agents.

```bash
git clone https://github.com/yoman321/agent-kit.git ~/Desktop/agent-kit
```

```bash
ln -s ~/Desktop/agent-kit/.claude/skills/* ~/.claude/skills/
```

```bash
mkdir -p ~/.claude/agents && ln -s ~/Desktop/agent-kit/.claude/agents/* ~/.claude/agents/
```

```bash
echo '@~/Desktop/agent-kit/personal.md' >> ~/.claude/CLAUDE.md
```

A new skill or agent added to the kit later needs its own `ln -s` line. A change to one that is already linked needs only a pull:

```bash
git -C ~/Desktop/agent-kit pull
```

## New project

In the project folder, start Claude Code and type `/project-setup`. It copies the starter files (never over a file that exists), writes `CLAUDE.md`, reads the code to fill in `docs/project.md`, asks what the code cannot tell, runs the verify commands once, and commits.

By hand instead:

```bash
git clone -q --depth 1 https://github.com/yoman321/agent-kit.git /tmp/agent-kit && rsync -a --ignore-existing --exclude .git --exclude KIT.md --exclude CLAUDE.md --exclude personal.md --exclude README.md --exclude .claude/skills --exclude .claude/agents /tmp/agent-kit/ <new-project>/ && rm -rf /tmp/agent-kit
```

```bash
printf '@AGENTS.md\n@docs/project.md\n' > <new-project>/CLAUDE.md
```

Then fill in `docs/project.md` (Commands → Verify first; the `feature` skill cannot finish without it), add the package hosts to `.claude/settings.json`, and commit.

A skill for one project only goes in its `.claude/skills/`, with a name the kit does not use: a shared skill wins a name clash.

## Cleaning up debt

Type `/debt` in a project. It reads the code, changes nothing, and shows a numbered list of old mess: dead code, leftovers, copies, tangles and unused packages. Each find has its proof and a grade.

```text
/debt                  look, then ask which to fix
/debt look src/orders  look at one folder
/debt fix 2 5          fix those two from the list
/debt fix              fix every find graded safe, then ask about the rest
```

Each fix is its own small pull request, with one kind of mess in it. Removing a package, or anything something outside the repo may use, always waits for your yes. The list is `plans/debt-list.md`, on this computer only.

For code you changed just now, use `/simplify`, which comes with Claude Code.

## Night runs

Type `/night` in a project before bed. It works alone, one task at a time, asks nothing, and leaves a report. Anything that needs you waits under "Needs you".

You can give it a list, in any shape, and a stop time:

```text
/night
- fix the date bug on the orders page
- make search faster
- let me export orders as CSV
stop at 7
```

A file works too: `/night do the tasks in tonight.md`. It does your list first, in your order. With no list, or when the list is done, it picks its own work: unfinished work, the backlog, then bugs and upgrades to what you already have. New feature ideas are written down for you, not built.

Before bed:

- Laptop plugged in and lid open, with the Claude app open. The screen can go dark. Closing the lid puts a Mac to sleep, and the work stops.
- Permission mode on Auto. In a mode that asks, the first prompt stops the night.
- Usage credits: past your plan's limit they cost real money. The skill stops before that, but only turning them off in your Claude settings makes sure.

Once per computer, allow the merge. Auto mode blocks merging a pull request that no person approved, and it reads this rule only from your own `~/.claude/settings.json`, never from a project. Add this there by hand (keep `"$defaults"`, or the built-in rules may be lost):

```json
{
  "autoMode": {
    "allow": [
      "$defaults",
      "During a /night run that I started: turning on GitHub auto-merge, with squash, for a pull request Claude opened in my own repo is allowed once its verify commands pass and it touches nothing in the Auto-merge list of docs/project.md. Turning on the repo setting that allows auto-merge is allowed too."
    ]
  }
}
```

Without it, a night run still builds and opens pull requests, but they may wait for you in the morning.

Make the project's tests a required check on `main` (GitHub → Settings → Branches). With none, GitHub merges at once, and the only tests that ran are the ones on your computer.

## Changing the shared parts

Skills and agents: edit them in `~/Desktop/agent-kit`, commit, and push to GitHub. Every project on this computer sees the change at its next session. Another computer sees it after `git -C ~/Desktop/agent-kit pull`.

`AGENTS.md`: each project has its own copy, so a change here reaches only new projects. To push it to an existing one, pull first, then copy it over in your own terminal (`cp ~/Desktop/agent-kit/AGENTS.md <project>/`), after checking `diff` for that project's own changes.

To share one `AGENTS.md` instead, run `echo '@~/Desktop/agent-kit/AGENTS.md' >> ~/.claude/CLAUDE.md`, and remove `AGENTS.md` and its `@AGENTS.md` line from each project. `project-setup` sees that line and skips the copy. A project can then only add rules in `docs/project.md`, never cancel one.

## Sessions without your `~/.claude`

Cloud sessions, other computers and other people start from the repo alone, so they get no shared skills or agents. For a project that needs them there, copy them in:

```bash
git clone -q --depth 1 https://github.com/yoman321/agent-kit.git /tmp/agent-kit && rsync -a /tmp/agent-kit/.claude/skills /tmp/agent-kit/.claude/agents <project>/.claude/ && rm -rf /tmp/agent-kit
```
