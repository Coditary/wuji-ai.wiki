# Shell & scripting

Wuji uses **stdin/stdout** like a normal Unix tool.

## Read prompts from stdin

```bash
echo "Summarize" | wuji text
cat article.md | wuji text --stdin
wuji text --text prompt.txt
```

## Capture output

```bash
wuji text "List three colors as JSON" > out.txt
wuji rag "question" --query --collection docs --json | jq .
```

## Multi-step workflows

One capability per invocation, chain in the shell:

```bash
wuji text --image scan.png "extract labels" > labels.txt
# then feed labels into another command or file
```

## Scripts

```bash
#!/usr/bin/env bash
set -euo pipefail
export WUJI_ROOT="${WUJI_ROOT:-$HOME}"
wuji text "ping" -d llama --max-tokens 16
```

## Structured output

| Command | Flags |
|---------|--------|
| `rag`, `data` | `--json`, `--csv`, `--msgpack`, `--format` |
| `decide` | `--pretty`, `--recordset` |

[Data & WDD](Data-and-WDD).

## Shell completion

```bash
wuji completion bash >> ~/.bashrc   # or redirect to a file and source it
wuji completion zsh --help
```

## Verify

```bash
echo test | wuji text
```
