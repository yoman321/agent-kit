---
name: debt
description: Use when the user asks to find or remove tech debt or code debt in code that already exists - "/debt", "clean up this repo", "remove dead code", "find duplicates", "what can we delete", "this code is a mess". Two modes - look (read only, writes a ranked list with proof) and fix (one kind of mess per pull request, through the feature skill). Never changes what the code does. Not for code changed just now (use the built-in /simplify), and not for bugs (use investigate or feature).
argument-hint: "[look | fix] [folder, kind, or numbers from the list]"
---

# Debt: find old mess, remove it, change nothing else

`AGENTS.md` and `docs/project.md` win over this file. This chat leads: it launches the agents that look, checks what they say, and hands each fix to its own session. It never edits code itself.

**Debt** is code that costs work and gives nothing back. Removing it must not change what the program does. If removing it would change that, it is a bug or a feature, not debt.

## Which mode

| The user says | Do |
|---|---|
| `/debt`, `/debt look`, "what debt do we have?" | Look. Show the list. Ask which to fix. |
| `/debt fix 2 5`, "fix the dead code ones" | Fix those, from the list. |
| `/debt fix`, "clean it up", "remove the debt" | Look if there is no list, or its commit is not `origin/main`. Then fix every **safe** find without asking. Show the rest and ask. |

A folder or a kind in the request limits both modes to it.

## Kinds

One pull request holds one kind.

| Kind | What it is | Proof a find needs |
|---|---|---|
| `dead` | A file, function, export or branch nothing reaches | Every check under "Proof that code is dead" |
| `leftover` | Commented-out code, a flag that is always on or always off, a shim for something already gone | What it was for, and what shows that is over |
| `copy` | The same rule written in two or more places | Each place, and a line-by-line compare. They must do the same thing |
| `tangle` | A wrapper that only forwards, a layer with one user, nesting or length that hides what the code does | A number (lines, depth, callers), and the simpler shape in one line |
| `package` | A dependency nothing uses | No import, no script, no config, no plugin name, no type-only use |

Not debt, so leave it out: style a formatter would fix, names you would have picked differently, old code that is clear and works, code with a comment or a `docs/gotchas.md` line that says why it is odd.

**Copies that differ are not debt.** One of them may be a bug, or the difference may be on purpose. List the difference under `## Questions` and never merge them.

## Proof that code is dead

Not finding a name is not proof. All of these must hold:

1. A search for the name in the **whole repo**, not just the source folder: tests, config, scripts, CI, templates, docs, SQL. Say the command and what it printed.
2. Nothing reaches it without writing its name: dynamic imports, names built from strings, reflection, registries, decorators, dependency injection, files loaded by their folder or file name (routes, migrations, plugins, commands). Read how this project loads things, and say what you checked.
3. Nothing outside the repo can call it: a published package's exports, an API route, a CLI command, a webhook, a scheduled job. If something outside could, it is **ask**.
4. It is not new work waiting for its other half: `git log -S'<name>' --oneline`, open pull requests, `plans/`, `BACKLOG.md`.

What each answer means:

- **A check shows it is alive** (something uses it, or it is new work that waits): not a find. Leave it out.
- **A check cannot be settled**: **blocked**. A name built from a string that *could* reach it counts as this, unless you list every caller, each passes a fixed value that is not it, and no config or outside input names it.
- **Used only by its own tests**: dead. Name those tests in the find.

If the project already has a tool for this (in its lockfile, or its compiler or linter), run it: it finds more than a search does. A tool's word still needs checks 2 to 4. Never install one, and never run one that downloads itself (`npx` with a package the lockfile does not have): that is a dependency.

## Grades

- **safe**: kind `dead` or `leftover`, every proof holds, the Verify commands pass today, and one of them loads the file the find is in (a test that imports it, a typecheck or a build).
- **careful**: it can be shown to change nothing, but only with tests that hold today's behavior in place first. Every `copy` and `tangle` starts here. So does everything in a repo with no tests.
- **ask**: it hits "Stop and ask" in `AGENTS.md`, or something outside the repo may use it. Every `package` is here.
- **blocked**: a proof cannot be settled. Say which one, and what would settle it. Never fix a blocked find.

Two grades fit: take the later one in this list.

# Look

Read only. It changes no code and makes no commit. Running the tests is fine.

1. **Start.** Read `docs/project.md`, `docs/gotchas.md`, `BACKLOG.md` and an old `plans/debt-list.md` if there is one. Bring the main folder up to date (`triage` step 0). If it is now clean and level with `origin/main`, the agents read it there. If not, they read a worktree on `origin/main`.
2. **Search.** Launch `general-purpose` agents, effort `high`, read only. One for a small repo. Up to three at the same time for a big one (more than about 200 code files), each with its own folders and no overlap. Give each the path of this file and say: follow "Kinds", "Proof that code is dead" and "Grades"; return at most ten finds, in the order step 4 gives, and how many more you saw; for each find give the kind, the grade, `file:line`, the proof with the commands and what they printed, the lines it would remove (code only, after what the fix adds; not tests or blank lines), and the files a fix would edit; then the questions: copies that differ, and anything that looks like a bug, each with the input that shows it.
3. **Doubt.** Launch one fresh `general-purpose` agent, effort `medium`, read only. Give it the finds and the path of this file, not your reasoning. Its job is to prove each one wrong: find a use, a way in, or a difference between two copies. Not sure means **blocked**. Here a false alarm costs nothing, and a wrong delete breaks the program.
4. **Write the list**: `plans/debt-list.md` in the main folder. Never commit it: it is this computer's record. Write it whole each time, but keep `## Keep` and every find with an open pull request from the old one.

```markdown
_Status: debt list on <commit>, <date>. Not a plan: nothing here is approved until the user picks it._

## Finds
### 1. <kind>, <grade>: <what, in one line>
Where: <file:line>. Removes about <n> lines. A fix edits: <files>.
Proof: <commands and what they printed>.
State: open | in <pull request link> | merged | gone

## Questions
<copies that differ, and anything that looks like a bug: both places, and the input that shows it>

## Keep
<finds the user said to leave, with their reason. Never list these again.>
```

Order finds by grade (**safe**, **careful**, **ask**, **blocked**), then by lines removed, most first. Number them in that order. On a later look, a find that is still there keeps its number, and a new one gets the next unused number: the user may still be thinking of the old ones.

5. **Tell the user.** A short table: number, kind, grade, what, lines. Then the questions, then what was not looked at. End by asking which to fix. Nothing worth fixing: say so, and do not pad the list.

# Fix

1. **Can it be checked?** The Verify commands in `docs/project.md` must be filled in and pass on `origin/main`. Missing or still `<...>`: stop, the repo needs `/project-setup` first. One fails: stop, fixing that comes before any cleanup.
2. **Group.** Put the picked finds into pull requests:
   - one kind in each, never two;
   - five files or fewer to edit. More: split by folder into more pull requests of the same kind;
   - each **careful** find gets its own, unless two edit the same lines;
   - an **ask** find starts only after the user says yes to that one find by name. "Fix them all" is not that yes. Each package gets its own pull request.
3. **Check again.** The code may have moved since the look. Run each find's proof again on `origin/main`. Not true any more: set its state to `gone` and drop it.
4. **Hand off.** Each group is one `feature` task: give it its own session as `triage` step 4 says. Groups that share a file go one after another. At most three debt pull requests open at once: more than that and nobody reads them well. Put the finds, whole, in the brief (the session cannot see the list), with the code and test files it may edit (its own files in `plans/` and the docs `feature` step 8 names are always allowed) and the block below.

> Use the `feature` skill, all steps. This is a cleanup: the program must do exactly the same thing after it. So these points say how to do some of its steps. Copy them into the plan, so the graders and reviewers see them.
> - **First, prove each find again** yourself, before the plan. The list can be wrong.
> - **Gates** (step 5). The gates check that the mess is gone. Put them in one script, `plans/<feature>.gates.sh` (make `plans/` if it is not there), not in the test suite: a test that says "this function does not exist" would be new debt. Each gate prints a number and compares it with the number the plan sets: uses of a name (leave `plans/` out of the search: the plan names it too), copies of a rule, lines or depth of a function. For a `tangle`, the plan takes its numbers from the simpler shape in the find, and says how they are counted. Each must fail now because the mess is there. Run it, paste what it printed, and commit it alone. It never changes after that.
> - **Pin tests**, for a **careful** find. After the gates commit and before any cleanup, write tests in the normal suite for what the code does today, odd cases and errors too. They are not gates: they must pass on the old code. Run them there, show it, and commit them alone. They must pass after the cleanup with no edit. If you cannot pin what it does, stop and report the find as blocked.
> - **Old tests are frozen.** No edit, no skip, no looser check. Two exceptions, each named in the plan before the build: a test that tests only the deleted code goes in the same commit as that code, and an import line may change. No test moves to a "new spec" (`feature` step 5), because there is none. Any other test that fails means the cleanup changed something: undo it.
> - **Only the finds.** No renames, no reformatting, no "while I am here". For `dead` and `leftover`, added lines in the code should be zero or close to it: show `git diff --numstat origin/main...HEAD`. Something else you notice goes in `BACKLOG.md`, as always, and in the report.
> - **A surprise stops that find.** If the code turns out to be used, or two copies turn out to differ, do not work around it. Put the code back, take the find out of the plan, and report it as blocked with what you saw. Go on with the other finds in the group. None left: open no pull request, just report.
> - The pull request title starts with `debt(<kind>):`. Its body gives the proof for each find, the lines removed, and the gate numbers before and after.

5. **Check what comes back.** A report is a claim. Read the diff yourself: one kind, only the named files, no test changed except the ones the plan named, and the gates and pins committed before the cleanup. Auto-merge follows `feature` step 10, with no change.
6. **Update the list**: the state of each find, and new ones that were reported. Start the next group.

Then tell the user the three things: what changed (each pull request, its kind, lines removed), what was checked, and what is still open (the finds left, blocked ones with the missing proof, and the questions).
