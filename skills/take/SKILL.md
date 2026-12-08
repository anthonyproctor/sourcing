---
name: take
description: Take a Claude sourcing task. It claims the GitHub issue with a public comment, copies the project into a folder of its own (forking it first if you can't push to it), and starts a branch.
argument-hint: "owner/repo task-number"
disable-model-invocation: true
allowed-tools: Bash("${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" *)
---
The user wants to take task $ARGUMENTS.

1. Run `"${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" show $ARGUMENTS` and show them the task.
2. Tell them plainly what taking it does: a public comment on the issue saying they're taking it, as them on GitHub; a copy of the project in ~/Code/claude-sourcing (and a fork on their GitHub if they can't push to the project); a new branch. Ask them to confirm. Do not go on without a clear yes.
3. On a yes, run `"${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" take $ARGUMENTS`.
4. Tell them the folder. The work happens there, ideally in a new Claude Code session started in that folder (`cd <folder> && claude`), so it stays on that project. Keep the change to what the task asks, commit to the branch, and don't push: `/sourcing:send-back` does that.
