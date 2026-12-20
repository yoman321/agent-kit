# Project facts

Read fully before writing code, after `AGENTS.md`.

`AGENTS.md` holds the fixed rules: how a session works, when to stop and ask, boundaries. This file holds what changes as the project grows: commands, stack, style, invariants. Keep it current: when your work changes a command, the stack, a style rule or adds a fact, update it in the same pull request.

Changing or removing a rule under "Invariants" is a Stop-and-ask item (`AGENTS.md`). Adding a new invariant is not: state it in the pull request.

<!-- Fill in every <...> below. The skills and agents read these sections by name: keep the headings. -->

## Commands

```bash
<setup>                                          # setup: first-time install
<test-fast>                                      # test-fast: unit tests only, no database
<test-full>                                      # test-full: every test, with the database
<test-single>                                    # test-single: one test, verbose, no cache
<typecheck>                                      # typecheck
<lint>                                           # lint
<build>                                          # build
```

Dev server and database (allowed without asking):

```bash
<db-up>                                          # start the database
<run>                                            # start the dev server
```

### Verify

Before a pull request (`feature` skill, step 7). Each must exit 0:

```bash
<test-full>
<typecheck>
<lint>
<build>
```

Check that the database tests ran, not skipped: <how>.

### Databases

- `<name>_test`: the test database. Use it freely.
- `<name>`: the user's real data. Ask before reading it.

### Routes

List the API routes: `<grep command>`. Delete this section if there is no API.

## Stack

- <language and version>. <where the code lives>.
- Dependencies: <list>. Nothing else. Lockfile is `<file>`; installed source is under `<path>`.
- Paid calls: <which settings or commands cost money, and what they bill>. If none: "None."

## Style

<!-- One rule per line, plus a 3–10 line snippet from real code where a pattern is ambiguous. -->

- Comments say why, briefly.
- Tests use <framework>. <where unit tests and integration tests sit>.

## Invariants

<!-- Rules that must always hold, stated as absolutes. Some show in the code (all times UTC); some only the user knows (which data is never logged). `project-setup` drafts the first kind; the user confirms. -->

- A missing value stays null. Never fill it with zero or a guess.
- Secrets are never logged and never returned by the API.

## Models

Which model runs each step of a session (`AGENTS.md` → Sessions). Each agent's model is set in its own file in the agent kit (`~/.claude/agents/` links there); change both together.

| Step | Who | Model |
|---|---|---|
| Plan, decide findings | `planner` | opus |
| Grade the plan | `plan-grader` | sonnet |
| Gates, build, fixes, pull request | main session | the user's own setting |
| Review the build | `build-reviewer` | sonnet |

## Skills

Shared workflows come from the agent kit, through `~/.claude/skills/`. A skill for this project only goes in `.claude/skills/<name>/SKILL.md`, with a name no shared skill uses: a shared skill wins a name clash. Claude picks one by its `description` line; typing `/<name>` forces it. Each follows `AGENTS.md`, which wins if they disagree.

| Skill | Use for | Changes code |
|---|---|---|
| `triage` | Any request; always when one message asks for several things. Picks a skill per task and decides what runs in parallel. | No |
| `feature` | Build or change behavior, plan to pull request. | Yes |
| `investigate` | "Why does X happen?", a failing test, an error. | No |
| `project-status` | "What is left?", "What blocks X?", "What next?" | No |
| `research` | "Find ideas for X": searches the web and connected tools, answers with sources. | No |
| `project-setup` | Set up a repo from the agent kit: starter files, `docs/project.md` filled from the code. | Docs only |
