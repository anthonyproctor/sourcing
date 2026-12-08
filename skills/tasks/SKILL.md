---
name: tasks
description: List open Claude sourcing tasks (GitHub issues labelled claude-sourcing) that nobody has taken yet, from the projects you follow or the one named. Use when the user wants to find something to work on for someone else's project.
argument-hint: "[owner/repo ...]"
allowed-tools: Bash("${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" *)
---
Run `"${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" tasks $ARGUMENTS` and show the result.

If it says no project is followed, explain they can follow one with `/sourcing:follow owner/repo`, or name a project here.
To read a task in full, run `"${CLAUDE_PLUGIN_ROOT}/scripts/sourcing" show owner/repo N`. Offer `/sourcing:take owner/repo N` for one they like.
