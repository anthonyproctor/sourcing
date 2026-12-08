# Claude sourcing

Like crowdsourcing, with each person's own Claude doing the work: you point **your** Claude, on **your** plan, at someone
else's project, and the owner decides what lands. No shared accounts, nothing running unattended, nothing merged without
the owner.

It runs on GitHub, with your own `gh`:

| | On GitHub |
|---|---|
| A task | an issue labelled `claude-sourcing` |
| Taking it | a comment starting "Taking this one on with Claude." |
| The work | a pull request whose body says `Claude-sourced: closes #N` |

[Project Coldfall](https://github.com/anthonyproctor/project-coldfall) speaks the same convention, so people on either can work together.

## Install

```sh
claude plugin marketplace add anthonyproctor/sourcing
claude plugin install sourcing@sourcing
```

Needs [GitHub's `gh`](https://cli.github.com), signed in (`gh auth login`).

## Use

Contributors:

- `/sourcing:follow owner/repo`: follow a project (and, if you like, watch it on GitHub so new tasks reach you).
- `/sourcing:tasks`: open tasks nobody has taken.
- `/sourcing:take owner/repo 7`: claim it, copy the project to `~/Code/claude-sourcing/owner-repo-7` (forking it
  first if you can't push there), start a branch. Then work in that folder and commit.
- `/sourcing:send-back`: in the task's folder, push the branch and open the pull request for review.

Owners:

- `/sourcing:post owner/repo`: post a small, well-defined task.
- `/sourcing:proposals owner/repo`: what came back. Review and merge it on GitHub as you would any pull request.

Taking, sending back and posting each say what they will post publicly and ask before doing it. The same commands work
without Claude: `scripts/sourcing help`.

Settings: `~/.config/claude-sourcing/follow` (one project per line). `CLAUDE_SOURCING_ROOT` moves where task copies go.

## License

MIT. See LICENSE.
