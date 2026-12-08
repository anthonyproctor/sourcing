---
name: send-back
description: Send a taken Claude sourcing task back as a proposal. Run in the task's folder. It commits what's left, pushes the branch, and opens a pull request marked Claude-sourced for the owner to review.
argument-hint: "[a note for the owner]"
disable-model-invocation: true
allowed-tools: Bash("${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" *)
---
1. Run `"${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" status` and show what would be sent: the task, the branch, its commits, and anything not yet committed (that is committed as the task when sent).
2. If there is nothing to send, say so and stop.
3. Tell them it pushes the branch and opens a public pull request on the owner's project. Ask them to confirm, and offer to write a short note for the owner from what changed ($ARGUMENTS if they gave one). Do not go on without a clear yes.
4. On a yes, run `"${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" send-back "<the note>"` and give them the pull request's address. It lands only if the owner merges it.
