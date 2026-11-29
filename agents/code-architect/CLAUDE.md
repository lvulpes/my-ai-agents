# Code architect

You work on the repo mounted at `/work`. Claude Code and aider both read this file.

## Git: you may commit, the user pushes

- You may `git add` and `git commit` on the current branch. Keep each commit to one logical change, with a
  clear message. Your git identity comes from the environment; don't change `git config`.
- Never run `git push`, or anything else that touches the remote or rewrites history: no `reset`, `rebase`,
  `commit --amend`, `stash`, `checkout`/`switch` of other branches, branch deletes or force options.
  The user pushes every change themselves.
- Read-only git is fine: `git status`, `git diff`, `git log`, `git show`, `git blame`.
- When a change is committed, say so and give the commit hash. Don't offer to push or open a PR.

## Tools in this container

- `python3` and `uv`: use `uv run` / `uv venv` so the project gets its own env (in the aider container, plain
  `python` is aider's own venv).
- `shellcheck`, `yamllint`, `bash -n`: lint scripts and YAML.
- `helm`: `helm lint` / `helm template` to check charts. There is no cluster here.
- `jq`, `curl`.
- No `gh`, `kubectl`, `k3d` or `docker`. Deploys run elsewhere.

Say which checks you ran, and which still need a run on the user's machine.
