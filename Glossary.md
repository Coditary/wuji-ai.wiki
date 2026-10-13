# Glossary

## Driver

A backend with a stable **ID** (`llama`, `vllm`, `dummy`, `a1111`, …). Implements one or more **capabilities**.

- `wuji list drivers`
- `wuji info driver <id>`
- `-d <id>` or `default_driver` / `capability_drivers` in config

**Built-in:** e.g. `dummy`, `ffmpeg`, local RAG, cloud APIs after login.  
**Plugin:** `rqp install wuji <id>` — [Drivers](Drivers).

## Capability

A feature class: `text`, `image`, `video`, `audio`, `mesh`, `rag`, `data`, `decision`, `train`, `dataset`, …

`wuji list capabilities`

## Task

A specific operation inside a capability (e.g. image: `generate`, `img2img`, `upscale`). Listed under `wuji info driver <id>`.

## Provider (catalog)

A **models.dev** vendor entry (OpenAI, Anthropic, …). Not the same as a driver ID.

`wuji catalog sync` → `wuji list providers` → `wuji provider login <id>`

## Route

Your config mapping from a model name to a cloud API. `wuji list routes` — [Cloud providers](Cloud-Providers).

## Model (two meanings)

| | Catalog | Local |
|--|---------|--------|
| **What** | Metadata from models.dev | Weights on disk or HF ID |
| **Commands** | `wuji list models` | `--model`, `models_dir`, WebUI checkpoints |

Catalog sync does **not** download GGUF or checkpoints. [Models & artifacts](Models-and-Artifacts).

## LoRA

Adapter weights; aliases in `loras:` config. `wuji list loras`, `--lora` on generate commands.

## WDD

Structured output format for `wuji data` / `wuji rag`. [Data & WDD](Data-and-WDD).

## ReqPack

Installer for `wuji-ai` and driver packages. [ReqPack](ReqPack).

## Scheduler

Cross-process RAM/VRAM coordination for generate commands. [Memory & scheduling](Memory-and-Scheduling).
