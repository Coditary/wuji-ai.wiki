# RAG

```bash
wuji rag --help
```

## Operations (pick one)

| Flag | Action |
|------|--------|
| `--index` | Ingest `--dir` / `--file` / stdin into `--collection` |
| `--query` | Retrieve top chunks |
| `--answer` | Retrieve + generate answer via text capability |
| `--list-collections` | Also: `wuji list collections` |
| `--stats`, `--delete`, `--export`, `--import`, … | Manage collections |

## Examples

```bash
wuji rag --index --dir ./docs --collection handbook --glob "*.md"
wuji rag "What is the notice period?" --query --collection handbook --top 5
wuji rag "Question?" --answer --collection handbook --cite --quiet
```

## Storage

`--store-root`, `--store-dir` (e.g. `.taiji`). Metadata: `wuji info collection <name>`.

## Driver

Capability `rag`: built-in local RAG or plugins `raggo` / `gorag`.

```bash
wuji config set driver rag local-rag
wuji list drivers
```

[Drivers](Drivers).

## Output formats

JSON, CSV, MsgPack, etc. [Data & WDD](Data-and-WDD).
