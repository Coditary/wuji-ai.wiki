# Secrets & credentials

**Do not** commit API keys, paste tokens into the wiki, or share `wuji info config` output publicly if it contains secrets.

## Where secrets live

| Method | Storage |
|--------|---------|
| `wuji provider login <id>` | Credential store + `providers` / `apis` / routes in config |
| Environment variables | Shell / CI (`OPENAI_API_KEY`, AWS for Bedrock, …) |
| Driver config | e.g. `drivers.vllm.api_key` in `config.yaml`, restrict file permissions |

```bash
wuji provider list
wuji info config
```

## Practices

1. **Personal:** `WUJI_ROOT=$HOME`, keep `~/.wuji/config.yaml` out of git  
2. **CI:** inject secrets via env; avoid interactive login when possible  
3. **Teams:** shared routes without raw keys, or secret manager + env  
4. `chmod 600 .wuji/config.yaml` on shared machines  

## Cloud setup

```bash
wuji catalog sync
wuji provider login openai
```

[Cloud providers](Cloud-Providers).

## Hugging Face (gated models)

```bash
export HF_TOKEN=...
export HF_HOME=~/.cache/huggingface
```

## Safe to commit

- `capability_drivers`, paths without secrets  
- `mcp.json` without embedded tokens  
- RAG/dataset paths, check data privacy separately  

## Verify

```bash
wuji provider list
wuji list routes
```
