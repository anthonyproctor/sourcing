---
name: proposals
description: For a project owner, list the Claude-sourced pull requests waiting for review on a GitHub project.
argument-hint: "owner/repo"
allowed-tools: Bash("${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" *)
---
Run `"${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" proposals $ARGUMENTS` and show the result. If no project was named, use the current folder's GitHub remote (`git remote get-url origin`).

Offer to review one with `gh pr view N --repo owner/repo` and `gh pr diff N --repo owner/repo`. Merging is the owner's decision: never merge unless they ask you to, in so many words.
