---
name: post
description: Post a Claude sourcing task to your own GitHub project, as an issue labelled claude-sourcing that anyone following it can take on with their own Claude.
argument-hint: "owner/repo [what the task is]"
disable-model-invocation: true
allowed-tools: Bash("${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" *)
---
The user wants to post a task: $ARGUMENTS

1. Work out the project (owner/repo; if not given, `git remote get-url origin` in the current folder) and help them write a short title and a body that says what to do and how to know it's done. Small, well-defined tasks work best.
2. Show them the title and body, and say it goes up as a public issue. Ask them to confirm. Do not go on without a clear yes.
3. On a yes, run `"${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" post owner/repo "<title>" "<body>"` and give them the issue's address.
