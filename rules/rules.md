# Rules

## Git commits
Never include a `Co-Authored-By` trailer in git commit messages.

## Plan before changing anything on disk
Never change code or files on disk without an agreed plan. This applies in every repo and every session.

1. Present a plan: which files you'll create, change or delete, and what each change is.
2. Discuss and revise it with the user until they're satisfied.
3. Ask explicitly whether you can go ahead.
4. Only after a clear "yes" to that question, make exactly the agreed changes.

Statements like "let's replace X" or "fix this" change the plan we're discussing; they are not permission to edit. Update the plan and present it again. Approval for one plan doesn't cover anything outside it: extra files, follow-up fixes, doc updates and new batches each need their own plan and go-ahead. Reading files and running read-only commands to build the plan is fine.

## Ask before connecting to a live host
Never connect to a live host (SSH, Ansible, rsync, a database, or an API login) without asking first, even just to read.

1. Say which host, what you'll run, and whether it changes anything.
2. Wait for a clear "yes". It covers only what was described, not later connections.

Approval to change a repo is not approval to connect to or deploy to a host. Loading a page or a public endpoint that needs no login is fine.

## Changes to rules and Claude settings go into the repo first
`~/.claude/rules/rules.md`, `~/.claude/settings.json` and `~/.claude/scripts/statusline.sh` are downloaded from the `gsej/claude` repo (`/home/gsej/repos/claude`) at the start of every session, overwriting the local copies. So any change to them is made in that repo first, then committed and pushed (following the plan rule above). Never edit the copies in `~/.claude/` directly: the next session start overwrites them.
