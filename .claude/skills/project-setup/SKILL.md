---
name: project-setup
description: Use when the user asks to set up a repo with the agent kit - a new project, or an existing repo that has no AGENTS.md or docs/project.md yet, or types /project-setup. Copies the kit's starter files, reads the code to fill in docs/project.md, asks only what the code cannot tell, runs the verify commands once, and commits. Not for changing behavior (use feature).
---

# Project setup: a repo from the agent kit

The kit is at `~/Desktop/agent-kit`. Its shared skills and agents already reach every repo through `~/.claude/skills/` and `~/.claude/agents/`, so they are never copied. This skill copies only what each repo owns.

## Rules

- Never overwrite a file the repo already has. List what was there before you start, and leave it as it was.
- Never read or print `.env`, keys or tokens.
- Never guess a command. Read it from the `Makefile`, `package.json` scripts, `pyproject.toml`, `Cargo.toml`, `go.mod` or the README, or check it with `--help`. A command you cannot find stays a `<...>` blank and goes on the questions list.
- Installing from an existing lockfile is fine. Adding, upgrading or removing a dependency is not: ask.
- Do not push, and do not open a pull request unless the user asks.
- In a Claude session the sandbox blocks shell writes to `AGENTS.md` and under `.claude/`. If a copy fails with "Operation not permitted", write that file with the Write tool from the kit's copy. Writing `.claude/settings.json` may ask the user to approve: that is expected.

## Steps

1. **Check the start.**
   - `~/Desktop/agent-kit` exists. If not, stop and say so.
   - The folder is a git repo. If not, run `git init`.
   - Note what exists already: `AGENTS.md`, `CLAUDE.md`, `docs/project.md`, `handoff.md`, `BACKLOG.md`, `.claude/settings.json`.
   - If `docs/project.md` exists with no `<...>` blanks left, the repo is already set up: say so and stop.

2. **Copy the starter files.**

   ```bash
   rsync -a --ignore-existing --exclude .git --exclude KIT.md --exclude CLAUDE.md --exclude .claude/skills --exclude .claude/agents ~/Desktop/agent-kit/ ./
   ```

   This brings `AGENTS.md`, `docs/project.md`, `docs/gotchas.md`, `handoff.md`, `BACKLOG.md`, `plans/`, `.gitignore` and `.claude/settings.json`, each only if missing.

   If `~/.claude/CLAUDE.md` already loads the kit's `AGENTS.md` (`grep -q 'agent-kit/AGENTS.md' ~/.claude/CLAUDE.md`), delete the `AGENTS.md` you just copied (only if it was not there in step 1): the rules would load twice.

3. **Write `CLAUDE.md`.**
   - If it is missing: `@AGENTS.md` and `@docs/project.md`, one per line. Leave out `@AGENTS.md` if step 2 removed it.
   - If it exists: add the same import lines at the top, and keep everything else. Facts in it that belong in `docs/project.md` move there in step 4; say which.

4. **Fill in `docs/project.md` from the code.** Read before writing:
   - Language and version, where the code lives, dependencies and the lockfile, from the package files.
   - Every command (setup, test-fast, test-full, test-single, typecheck, lint, build, run, db-up), from the `Makefile`, scripts or README.
   - Verify: the four commands a pull request must pass, and how to see that database tests ran.
   - Databases: names from the config, `docker-compose*.yml` or `.env.example` (never `.env`).
   - Routes: a grep that lists the API routes, or delete the section if there is no API.
   - Paid calls: any SDK or setting that bills (an LLM API, a cloud service). If none: "None."
   - Style: the test framework and where tests sit. One rule per pattern you see repeated, with a short real snippet.
   Fill each `<...>` with what you found. Keep the headings: the shared skills read them by name.

5. **Settings.** In `.claude/settings.json`, add the hosts the package manager needs to `sandbox.network.allowedDomains`: Go `proxy.golang.org`, `sum.golang.org`; Python `pypi.org`, `files.pythonhosted.org`; npm `registry.npmjs.org`; Rust `crates.io`, `static.crates.io`. Add a deny rule for any command that costs money.

6. **Ask once.** One message with every question the code could not answer. Always include:
   - Which database, if any, holds real data.
   - What costs money, if step 4 found nothing sure.
   - Rules that must never break (invariants): data that must never be logged, deleted or sent out.
   In an empty repo, also ask the stack. Put each answer in `docs/project.md`. Blanks the user skips stay `<...>`, listed in `handoff.md`.

7. **Run the verify commands once.** Install from the lockfile first if needed (the setup command). Note each exit code. A failure is not yours to fix here: record it, with the lines that show why.

8. **`handoff.md`.** Rewrite it whole: today's date, "set up from the agent kit", what is still blank, any verify failure, the next step.

9. **Commit.** On a repo with no commits: commit on the current branch. Otherwise: `git checkout -b project-setup`, then commit. Add only the files this skill wrote or changed.

## Answer

Three things, in plain words:

1. What changed: each file copied, written or edited, and what was already there and left alone.
2. What was checked: each verify command and its exit code.
3. What is still open: blanks left in `docs/project.md`, failures, and whether to push the branch and open a pull request.
