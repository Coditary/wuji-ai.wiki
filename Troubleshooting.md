# Troubleshooting

## Only dummy / no real inference

- `wuji list drivers` — is the plugin installed?  
- `wuji config set driver text llama` (or vllm, etc.)  
- [Drivers](Drivers), [Installation](Installation)  

## Model not found

- `wuji info config` — `models_dir`, `default_model`, `api_base`  
- [Models & artifacts](Models-and-Artifacts)  
- `wuji info driver <id>`  

## OOM or slow switching between text and image

- `wuji resources status`  
- `wuji unload all`  
- [Memory & scheduling](Memory-and-Scheduling)  

## Empty catalog or provider errors

```bash
wuji catalog sync
wuji catalog status
```

[Catalog](Catalog), [Cloud providers](Cloud-Providers).

## 401 / auth failures

[Secrets](Secrets-and-Credentials), `wuji provider list`, `wuji list routes`.

## Driver start timeout

- GPU: `nvidia-smi`  
- Increase `startup_timeout_seconds` under `drivers.<id>`  
- Check `.wuji/logs/` — [Observability](Observability)  

## Confusing command names

[Deprecated commands](Deprecated-Commands).

## CLI help

```bash
wuji <command> --help
wuji resources explain
wuji info config
```
