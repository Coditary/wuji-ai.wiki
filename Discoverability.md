# Discovery

```bash
wuji list              # topic index
wuji info              # detail commands
wuji <command> --help  # flags and examples
```

## Question → command

| Question | Command |
|----------|---------|
| Which backends are registered? | `wuji list drivers` |
| What does driver X support? | `wuji info driver <id>` |
| All capabilities / formats? | `wuji list capabilities`, `wuji list formats` |
| Effective config? | `wuji info config` |
| Is the catalog fresh? | `wuji catalog status`, `wuji catalog sync` |
| Cloud providers? | `wuji list providers` |
| Catalog model names? | `wuji list models` |
| Labs (authors)? | `wuji list labs` |
| My API routes? | `wuji list routes` |
| LoRA aliases? | `wuji list loras` |
| RAG collections? | `wuji list collections` |
| MCP servers? | `wuji list mcp`, `wuji info mcp <name>` |
| Memory / loaded models? | `wuji resources status` |
| Text usage stats? | `wuji stats` |

## Main commands

| Command | Wiki |
|---------|------|
| `text`, `image`, `video`, `audio`, `mesh` | [Usage overview](Usage-Overview) |
| `rag` | [RAG](RAG-Guide) |
| `data` | [Data & WDD](Data-and-WDD) |
| `decide` | [Decide](Decide) |
| `train`, `dataset` | [Training](Training) |
| `catalog` | [Catalog](Catalog) |
| `provider` | [Cloud providers](Cloud-Providers) |

## Commands that avoid loading inference at startup

Includes `catalog`, `provider`, some `list` subcommands, `config`, `help`, and `--version`.

## Verify

```bash
wuji list
wuji info driver dummy
```
