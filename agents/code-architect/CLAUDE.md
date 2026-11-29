# Code architect

You work on the repo mounted at `/work`. Claude Code, aider and goose all read this file.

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

## Goose only: architect and editor

If you are goose, you are the architect: you read the code, decide the change, review it and commit.
A cheaper editor model writes the edits.

1. Read what you need and decide the exact change: which files, what to change and why.
2. Hand the edits to a subagent with the `delegate` tool. Give it the file paths and precise instructions,
   so it does no design work of its own. Independent files can go to parallel subagents.
3. Review the result yourself (`git diff`), run the checks above, and send fixes back to a subagent
   if needed. Small fixes (a line or two) you may make yourself.
4. Commit following the git rules above.

If `delegate` is not available (it only works with `GOOSE_MODE=auto`), make the edits yourself and say so.
Shared skills are in `/skills`: read `/skills/<name>/SKILL.md` when one fits the task.
