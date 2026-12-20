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
- How each part works, its settings and exact versions: `docs/architecture.md`. Read the part you touch.

## Style

<!-- One rule per line, plus a 3–10 line snippet from real code where a pattern is ambiguous. -->

- Comments say why, briefly.
- Tests use <framework>. <where unit tests and integration tests sit>.

## Invariants

<!-- Rules that must always hold, stated as absolutes. Some show in the code (all times UTC); some only the user knows (which data is never logged). `project-setup` drafts the first kind; the user confirms. -->

- A missing value stays null. Never fill it with zero or a guess.
- Secrets are never logged and never returned by the API.

## Auto-merge

<!-- The forbidden list. Add to it freely. Removing a line is the user's call. -->

A `feature` pull request turns on GitHub auto-merge by itself (`feature` skill, step 10) unless it touches anything below. Then it waits for the user to merge.

- Payments, billing, or anything that can charge (Stack → Paid calls).
- Infrastructure: deploys, CI (`.github/`), Docker, Terraform, cloud, DNS or server config.
- Auth, sessions, permissions, tokens, keys, encryption.
- A migration that changes or drops data.
- Adding, upgrading or removing a dependency.
- A rule under "Invariants", `AGENTS.md`, `CLAUDE.md`, or anything under `.claude/`.
- These paths: <globs this project never auto-merges, such as `billing/**`, `infra/**`; or "none">.

## Agents and skills

The shared agents (`planner`, `plan-grader`, `build-reviewer`, `verifier`) and skills come from the agent kit, through `~/.claude/agents/` and `~/.claude/skills/`; each agent's model and effort are set in its own file there. The main session's model and effort come from the user's `~/.claude/settings.json`. The shared skills read this file by heading (Commands → Verify, Databases, Routes; Stack → Paid calls; Invariants; Auto-merge): keep those headings. A skill for this project only goes in `.claude/skills/<name>/SKILL.md`, with a name no shared skill uses: a shared skill wins a name clash. List such skills here.
