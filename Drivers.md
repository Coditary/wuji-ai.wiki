# Drivers

A **driver** runs work for a [capability](Capabilities). The CLI stays the same; pick a driver with config or `-d`.

## Types

| Type | Examples | Install |
|------|----------|---------|
| Built-in | `dummy`, `ffmpeg`, local RAG, API after login | with `wuji` |
| Plugin | `llama`, `vllm`, `a1111`, `laya`, … | `rqp install wuji <id>` |

```bash
wuji list drivers
wuji info driver <id>
```

## Install a plugin

```bash
rqp install wuji llama
wuji list drivers
```

IDs are listed in [wuji-registry](https://github.com/Coditary/wuji-registry) (`packages.json`). [ReqPack](ReqPack).

## Enable a driver

```bash
wuji config set default-driver llama
wuji config set driver text vllm
wuji config set driver image a1111
wuji text "hi" -d vllm
```

[Configuration](Configuration).

## Models (by backend class)

There is no single global models folder.

| Backend style | Where weights live | Selection |
|---------------|-------------------|-----------|
| GGUF / llama.cpp | `drivers.llama.models_dir` | `default_model`, `--model` |
| vLLM / HF | HF cache or path | HF ID, `HF_TOKEN`, `--model` |
| Ollama | Ollama daemon | `ollama pull`, config API URL |
| SD WebUI family | UI install `models/` | checkpoint name on `--model` |
| Cloud API | N/A | [Cloud providers](Cloud-Providers) |
| RAG | collection store | [RAG](RAG-Guide) |

[Models & artifacts](Models-and-Artifacts). Catalog names ≠ local files.

## Config keys (`drivers.<id>`)

```bash
wuji info config
wuji config set llama models_dir /data/gguf
wuji config set vllm default_model org/model-name
wuji config set a1111 api_base http://127.0.0.1:7860
```

Common concepts: `default_model`, `auto_start_driver`, `grpc_addr`, `driver_bin`, `api_base`.

## Remote gRPC

```bash
wuji driver connect <endpoint> --save
```

## Package catalog (groups)

Text: llama, vllm, ollama, tgi, sglang, localai, mlx, koboldcpp, tabby, lightllm, mlc, …  
Image/video: a1111, forge, sdnext, comfyui, invokeai, fooocus, ffmpeg, rife, …  
RAG: raggo, gorag (+ built-in local RAG)  
Decision: laya  
Upscale: realesrgan, waifu2x, upscayl, chainner, …

Authoritative list: **wuji-registry**, not this wiki. No per-driver wiki pages, use `wuji info driver <id>` and the plugin README in **wuji-driver**.

## Ship a new driver

[Driver author guide](Driver-Author-Guide).

## Verify

```bash
wuji list drivers
wuji info driver llama
```
