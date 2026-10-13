# Configuration

Files and paths: [Project layout](Project-Layout). Secrets: [Secrets](Secrets-and-Credentials).

```bash
wuji info config
```

## `config.yaml` sections

| Key | Purpose |
|-----|---------|
| `default_driver` | Fallback when `-d` is not set |
| `capability_drivers` | Default backend per capability |
| `drivers.<id>` | Per-plugin settings (paths, models, URLs) |
| `providers` / `apis` | Cloud credentials and routes |
| `loras` | LoRA alias library |
| `drivers.resources` | RAM/VRAM budgets |
| `catalog` | models.dev source URL/settings |
| `driver_endpoints` | gRPC endpoints for remote plugins |
| `pricing` | Optional cost metadata |

## Common commands

```bash
wuji config set default-driver llama
wuji config set driver text vllm
wuji config set driver image a1111
wuji config set llama models_dir /data/gguf
wuji config set vllm default_model meta-llama/Llama-3.2-1B-Instruct
wuji driver connect <endpoint> --save
```

Driver patterns: [Drivers](Drivers). Full surface: `wuji config --help`.

## Verify

```bash
wuji info config
wuji list routes
```
