# Models & artifacts

## Catalog vs local

| | Catalog (models.dev) | Local inference |
|--|----------------------|-----------------|
| Purpose | Metadata, providers, routing | Actual weights / APIs |
| Commands | `wuji catalog sync`, `wuji list models` | `--model`, `models_dir`, backend dirs |
| Install | Sync does **not** download GGUF/CKPT | You or the backend downloads files |

## Local weights workflow

1. Install driver — [Drivers](Drivers)  
2. `wuji info driver <id>` — expected inputs  
3. `wuji info config` — `default_model`, `models_dir`, `api_base`, …  
4. Place files where **that** backend expects them  
5. Test: `wuji text "hi"` or `wuji image "cat"` with `-d` or `capability_drivers`

## Hugging Face

vLLM/TGI-style drivers: model ID `org/name`, optional `HF_TOKEN` and `HF_HOME`. First run may download.

## Ollama

Models via `ollama pull`; driver talks to the HTTP API (see `drivers.llama` Ollama-related keys in `wuji info config`).

## LoRAs

Define aliases under `loras:` in config.

```bash
wuji list loras
wuji text "…" --lora my-alias
```

Physical files live in the backend (e.g. WebUI `models/Lora/`).

## RAG collections

Not LLM checkpoints—document indexes:

```bash
wuji list collections
wuji info collection <name>
```

[RAG](RAG-Guide).

## Training data

`wuji dataset`, `wuji train` — paths are driver-specific. [Training](Training).
