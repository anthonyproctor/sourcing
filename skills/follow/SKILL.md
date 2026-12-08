---
name: follow
description: Follow (or unfollow) a GitHub project for Claude sourcing, so /sourcing:tasks lists its open tasks. Can also watch it on GitHub so new tasks reach you by email and the GitHub app.
argument-hint: "owner/repo | unfollow owner/repo"
allowed-tools: Bash("${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" *)
---
If $ARGUMENTS starts with "unfollow", run `"${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" unfollow <owner/repo>`. If it's empty, run `"${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" following`.

Otherwise ask whether they also want to watch the project on GitHub (it changes their GitHub notification settings for that project, so new tasks reach them by email and the GitHub app). Then run `"${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" follow <owner/repo>`, adding `--watch` only if they said yes.
