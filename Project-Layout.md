# Project layout

Wuji uses a **root directory**. Runtime state lives in **`.wuji/`** under that root.

## How the root is chosen

1. Walk up from the current working directory until `.wuji/` exists, or  
2. Set **`WUJI_ROOT`** (e.g. `$HOME` for `~/.wuji`)

```bash
wuji info config
```

## Directory tree

```
<WUJI_ROOT>/
└── .wuji/
    ├── config.yaml       # main config
    ├── drivers.yaml      # optional / legacy endpoints
    ├── mcp.json          # MCP servers (Cursor-compatible format)
    ├── catalog/          # after wuji catalog sync
    ├── metrics/
    │   └── requests.jsonl   # wuji stats
    ├── runtime/
    │   ├── scheduler.lock
    │   └── scheduler.json
    ├── logs/             # depending on daemon / driver setup
    └── run/              # sockets when using remote drivers / daemon
```

RAG indexes may live **outside** `.wuji/` via `--store-root` / `--store-dir`. [RAG](RAG-Guide).

## What goes where

| Data | Location |
|------|----------|
| API credentials | Config + auth store — [Secrets](Secrets-and-Credentials) |
| GGUF files | `drivers.<id>.models_dir` — [Models & artifacts](Models-and-Artifacts) |
| SD checkpoints | Backend install (e.g. WebUI `models/`) |
| Application source | Your git repo; independent of `.wuji/` |

Commit `.wuji/` without secrets, or gitignore it—team choice.

## Global vs per-project

| Setup | `WUJI_ROOT` | Typical use |
|-------|-------------|-------------|
| Global | `$HOME` | One config for all shells |
| Per repo | Repository root | `.wuji/` next to your code |

## Verify

```bash
wuji info config
wuji catalog status
```
