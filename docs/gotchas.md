# Gotchas

Symptom → fix. Delete an entry once its cause is fixed.

These first ones come from Claude Code's sandbox on macOS. They apply to any project.

- In a Claude session, `git checkout` or `git stash` fails with "unable to unlink 'AGENTS.md': Operation not permitted" → the sandbox keeps `AGENTS.md` read-only. Run that git command in your own terminal.
- In a Claude session, `gh` fails with "x509: OSStatus -26276" → the sandbox blocks the macOS certificate check for Go tools. Run `gh` outside the sandbox.
- In a Claude session, `git fetch` or `git push` fails with "Permission denied (publickey)" → the sandbox hides SSH keys, and the remote is a `git@github.com:` address. Run that git command outside the sandbox.
- In a Claude session, `git push -u` prints "could not lock config file .git/config: Operation not permitted" → the sandbox blocks `.git/config`; the push itself worked. Ignore it, or set the upstream in your own terminal.
- In a Claude session, a shell command that writes under `.claude/skills/` or `.claude/agents/` fails with "Operation not permitted" → the sandbox blocks those folders for shell commands. Use the Edit or Write tool, which works there.
- In a Claude session, a command is denied that should be allowed → it contains text that `.claude/settings.json` denies (a deny pattern matches anywhere in the command, even inside a quoted string). Reword the command.
- A skill typed as `/name` does nothing, or opens something else → its name is a built-in command (`/status` is one). Rename the skill folder and its `name:` line; never reuse a built-in command name.
