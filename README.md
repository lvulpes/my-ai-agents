# my-ai-agents

AI agents in Docker. There's one image per **tool** and one folder per **job**. Some jobs can run with either tool.

```
images/   claude-code/, aider/, goose/   one generic image per tool
agents/   <job>/                    compose.yaml (+ compose.<tool>.yaml), tool config, .env, the job's own data
skills/                             shared skills, mounted read-only into every job
run.sh                              launcher
```

| Job | Tools | Default model | Data (rw) | Read-only |
|---|---|---|---|---|
| `recipe` | **aider** (architect) or claude-code | aider: `gemini/gemini-3.8-flash`, edits by `groq/openai/gpt-oss-120b`; claude-code: `sonnet` | `workspace/` | instructions (`GEMINI.md`, `.gemini/system.md`) |
| `code-architect` | **aider** (architect), goose (architect via subagents) or claude-code, + python/uv, shellcheck/yamllint, helm, jq/curl | aider: `openrouter/google/gemini-3.1-pro-preview`, edits by `openrouter/deepseek/deepseek-v3.2`; goose: `google/gemini-3.1-pro-preview` via OpenRouter, edits by `deepseek/deepseek-v3.2`; claude-code: `opus` | `$WORKSPACE_DIR` | `CLAUDE.md` (git rules: you commit and push) |
| `network-forensics` | **goose** or aider, + tshark/tcpdump (read-only, no capture), python (scapy, pyshark, dpkt, pandas, ja4plus) | goose: `openai/gpt-oss-120b` via OpenRouter; aider: `openrouter/openai/gpt-oss-120b` | `cases/` | `evidence/` (pcaps), `.goosehints` (goose brief) |
| `literature-review` | **goose** or claude-code, + poppler-utils (pdfinfo/pdftotext), qpdf, exiftool | goose: `openai/gpt-oss-120b` via OpenRouter; claude-code: `sonnet` | `workspace/<project>/` (summaries, text versions of PDFs; one folder per project proposal) | `$PAPERS_DIR` or `papers/` (PDFs, `.md`/`.txt`), `INSTRUCTIONS.md` (brief for both tools) |
| `reverse-engineering` | **goose** or claude-code, + REA/Ghidra, binwalk/unblob, binutils | goose: `openai/gpt-oss-120b` via OpenRouter; claude-code: `opus` | `cases/` | `evidence/` (firmware, binaries, CTF files), `INSTRUCTIONS.md` (brief for both tools) |
| `log-analysis` | **goose** or claude-code, + jq, miller, ripgrep, sqlite3, python (duckdb, pandas, python-evtx) | goose: `openai/gpt-oss-120b` via OpenRouter; claude-code: `sonnet` | `$REPORTS_DIR` or `cases/` | `$LOGS_DIR` or `evidence/` (logs: traffic, host, agent frameworks), `INSTRUCTIONS.md` (brief for both tools) |
| `network-debugging` | **goose** or claude-code on a **Kali** image, + nmap, ping, traceroute/tracepath, arping, dig, nc, telnet, metasploit, seclists/wordlists (live traffic, NET_RAW for nmap/arping) | goose: `openai/gpt-oss-120b` via OpenRouter; claude-code: `sonnet` | `cases/` | `INSTRUCTIONS.md` (brief for both tools: scope and safety rules); optional `TARGET_NETWORK=` joins an existing Docker network (e.g. a lab) |
| `claude-developer` | claude-code + python/shellcheck | `opus` | `$WORKSPACE_DIR`, normally this repo (minus `masks`) | `CLAUDE.md` |

**Tools.** A job with several tools has a shared `compose.yaml` plus one `compose.<tool>.yaml` per tool
(image, entrypoint, state, model variable). `.env` sets the default with `TOOL=`; `--tool` overrides it for one run.
Single-tool jobs have only `compose.yaml`.
- aider: a pair programmer. Works with any provider (Groq, Gemini, Anthropic API key, ...), but not your Claude subscription.
- claude-code: an autonomous agent (runs commands, MCP, skills). Claude models only.
- goose: an autonomous agent (plans and runs multi-step work, MCP extensions, approval modes for human-in-the-loop verification). Any provider/model, so it can drive open-weight models (Groq, Ollama, OpenRouter, ...).

**Models.** Model names differ per tool, so a multi-tool job's `.env` sets one per tool: `MODEL_AIDER=`, `MODEL_CLAUDE_CODE=`, `MODEL_GOOSE=`.
Single-tool jobs use `MODEL=`. `--model` overrides it for one run.
- aider: in architect mode one model plans (`MODEL_AIDER=`) and a cheaper one writes the edits (`EDITOR_MODEL_AIDER=` in `code-architect`,
  format set by `EDITOR_EDIT_FORMAT_AIDER=`: `editor-diff` or `editor-whole`). A third, weak model writes commit messages and summaries
  (`WEAK_MODEL_AIDER=`, defaults to the editor).
  Names are `provider/model`, and each provider needs its key in `.env`: `gemini/...` (`GEMINI_*`), `groq/...` (`GROQ_API_KEY`),
  or `openrouter/<vendor>/<model>` (`OPENROUTER_API_KEY`), where one key reaches every OpenRouter model, so planner and editor can be different vendors.
- claude-code: uses `ANTHROPIC_API_KEY`, or your subscription login when the key is unset. Each job has its own login.
- goose: provider and model are separate — set `GOOSE_PROVIDER=` (e.g. `groq`) in `.env`, the model with `MODEL_GOOSE=`/`MODEL=`/`--model`, and the provider key (`GROQ_API_KEY`, ...) in `.env`.
  With `GOOSE_PROVIDER=openrouter` (`OPENROUTER_API_KEY`), one key reaches many vendors and `--model` takes any OpenRouter slug
  (`vendor/model`, see openrouter.ai/models). The model must support tool calling, or goose can't run commands.
  Goose has no architect switch (its old lead/worker and `/plan` modes were removed). In `code-architect` the main model
  (`MODEL_GOOSE=`) plans and hands each edit to a subagent that runs on `EDITOR_MODEL_GOOSE=` (goose's `GOOSE_SUBAGENT_MODEL`,
  same provider). The job's `CLAUDE.md` tells it to work that way. Subagents need `GOOSE_MODE=auto`, which is that job's default.

## Usage

```bash
cp agents/<job>/.env.example agents/<job>/.env   # then fill in the keys
./run.sh <job> [--tool <tool>] [--model <name>] [--build] [--shell] [-- <extra args>]

./run.sh recipe
./run.sh code-architect --tool claude-code
./run.sh code-architect --tool claude-code --model sonnet
./run.sh code-architect --model openrouter/moonshotai/kimi-k2.7-code
./run.sh code-architect --tool goose               # architect + editor subagents via OpenRouter
./run.sh network-forensics                       # goose (default)
./run.sh network-forensics --tool aider
./run.sh network-forensics --build               # rebuild the image first (after Dockerfile changes)
./run.sh network-forensics -- run -t "Top talkers in evidence/*.pcap"
./run.sh literature-review                       # goose via OpenRouter (default)
./run.sh literature-review --model google/gemini-2.5-pro
./run.sh literature-review --tool claude-code
PAPERS_DIR=~/papers/topic-b ./run.sh literature-review   # another papers folder; output goes to workspace/<project>/
./run.sh reverse-engineering                     # goose via OpenRouter, REA loaded as MCP extension
./run.sh reverse-engineering --tool claude-code -- --resume
./run.sh log-analysis                            # goose via OpenRouter, asks before risky commands
./run.sh log-analysis --model deepseek/deepseek-v4.1-flash
./run.sh log-analysis --tool claude-code
./run.sh network-debugging                      # goose via OpenRouter, asks before scans and connections
./run.sh network-debugging -- run -t "Why can't I reach 192.168.1.20 on port 22?"
./run.sh network-debugging --shell              # bash in the job's container instead of the agent
./run.sh network-debugging --shell -- -c 'ip addr'
./run.sh --help
```

`--shell` opens bash in a job's container instead of starting the tool. You get the same image, mounts and networks
(including `TARGET_NETWORK`), and you don't need a model. Combine it with `--tool` to pick which tool's image to use.
To get into an agent that is already running, use `docker exec -it <name from docker ps> bash`.

The first run builds the images. After that, the existing image is reused even when a Dockerfile changed:
add `--build` to rebuild the job image (and its tool base) before starting. Docker's cache keeps unchanged steps, so it's fast when nothing changed.

**Kali image (`network-debugging`).** This job's image starts from `kalilinux/kali-rolling` instead of the tool image.
Its Dockerfile still uses `FROM base`, but only to copy the agent program (everything in the tool image's `/usr/local`),
so `compose.goose.yaml` sets goose's entrypoint, `HOME` and `GOOSE_DISABLE_KEYRING` itself.

**Reaching other containers (`network-debugging`).** Each job runs on its own Docker network, and Docker blocks traffic
between networks. To debug containers on another network, set `TARGET_NETWORK=` in the job's `.env` to that network's
**name** (NAME column of `docker network ls`, not a subnet, IP or container). `run.sh` then adds `target-network.yaml`,
which attaches the job to that network as well. The network must exist first, so start those containers before the job.

## Rules

- Secrets live only in `agents/<job>/.env` (gitignored). Tool logins and state live in `agents/<job>/state/` (gitignored), never in the data folder.
  In multi-tool jobs aider uses `state/aider/`, goose `state/goose/` and Claude Code `state/.claude/` + `state/claude.json`.
- Containers run as uid 1000 with `cap_drop: ALL` and `no-new-privileges`. They never get the Docker socket, `$HOME` or `/`.
- Evidence is always mounted `:ro`.
- One exception: `network-debugging` gets `NET_RAW` and runs without `no-new-privileges`, so that nmap and arping (and only those, via file capabilities) can use raw sockets.
  Everything else in that image runs unprivileged and it has no setuid binaries. It sends real traffic, so its brief limits it to targets you name.
- `claude-developer` manages this repo, so its `WORKSPACE_DIR` normally points here. `run.sh` hides the paths in `agents/claude-developer/masks` (every `.env`, `state/`, `cases/`, `evidence/`, ...) by mounting empty files and folders over them. A new job's secrets are covered automatically as long as they follow these folder names.
