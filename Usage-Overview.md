# Usage overview

Authoritative flags: **`wuji <command> --help`**.

Related: [Shell & scripting](Shell-and-Scripting), [Tasks & formats](Tasks-and-Formats).

## Global flags

| Flag | Meaning |
|------|---------|
| `-d, --driver` | Backend ID ([Drivers](Drivers)) |
| `-h, --help` | Help |
| `-v, --version` | Version |

## `wuji text`

Prompts, `--stream`, multimodal input (`--image`, `--video`, `--audio`, `--document`), translation, LoRA, inline `--train`.

```bash
wuji text "Summarize TCP in one sentence"
echo "long prompt" | wuji text --stdin
wuji text --image photo.jpg "What is shown?"
```

## `wuji image`, `video`, `audio`, `mesh`

Tasks are usually **inferred from flags** (init image → img2img, `--upscale`, `--sfx`, `--play` on audio, etc.).

```bash
wuji image "a cat in space"
wuji video "ocean waves" --seconds 4
wuji audio "soft rain" --sfx --play
```

## `wuji rag`

[Index, query, answer](RAG-Guide).

## `wuji data`

[Embeddings, vision, CSV, graphs](Data-and-WDD).

## `wuji decide`

[Structured decisions](Decide).

## `wuji train` / `wuji dataset`

[Training](Training). List datasets: `wuji list datasets`.

## Memory and metrics

```bash
wuji load vllm --model org/model
wuji unload all
wuji resources status
wuji stats --since 24h
```

[Memory & scheduling](Memory-and-Scheduling), [Observability](Observability).

## Cloud

```bash
wuji catalog sync
wuji provider login openai
```

[Catalog](Catalog), [Cloud providers](Cloud-Providers).

## Legacy

`wuji generate text` → use `wuji text`. [Deprecated commands](Deprecated-Commands).
