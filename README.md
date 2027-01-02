# Agent kit

My setup for working with AI coding agents in Claude Code. It holds the rules, skills and agents that every one of my projects uses. Each project reads them in every session, so agents work the same way everywhere.

`KIT.md` has the details: what each file is, how to install the kit, and how to set up a project.

## How a request flows

Every request starts with the `triage` skill. It splits the request into tasks and hands each one to a workflow:

| Skill | What it does |
|---|---|
| `feature` | Builds one change, from plan to pull request |
| `investigate` | Answers a "why" or "how" question about the code. Changes nothing |
| `project-status` | Says where the project stands and what blocks the next step |
| `research` | Finds ideas and examples on the web and in connected tools |
| `project-setup` | Sets up a new repo with this kit |
| `debt` | Finds old mess (dead code, copies, tangles) and removes it, one kind per pull request. What the code does stays the same |
| `night` | Works alone while I sleep: one task after another, no questions, a report in the morning |

The main chat only plans and hands off. The building happens in separate sessions.

## How a feature gets built

1. A `planner` agent writes the plan.
2. Fresh `plan-grader` agents grade it. Every finding is either applied or rejected, with a reason.
3. Tests come first. They must fail before the code exists.
4. The code is built. Then the verify commands (tests, typecheck, lint, build) must pass.
5. Fresh `build-reviewer` agents review the work. `verifier` agents try to prove each finding wrong.
6. It ships as a pull request.

The pull request merges itself unless it touches something on the project's forbidden list: payments, infra, auth, data migrations, dependencies, or the rules themselves. Those wait for me.

## The rules in short

- Agents stop and ask before anything about security, money, dependencies, data loss, or product direction.
- A grader never grades its own work.
- Agents write their progress to disk as they go, so a stopped session can pick up where it left off.
- Agents make the smallest change that does the job. No side refactors.

The full rules are in `AGENTS.md`. Each project's commands, stack and invariants (rules that must always hold) go in its `docs/project.md`.

## Use it

Install it once per computer, then run `/project-setup` in each project. The steps are in `KIT.md`.

This repo is the source of truth. If you fork it, change the repo URL in `KIT.md` and `.claude/skills/project-setup/SKILL.md`.
