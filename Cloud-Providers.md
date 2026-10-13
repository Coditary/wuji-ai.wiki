# Cloud providers

Cloud text (and configured APIs) use **providers** from the models.dev catalog—not local GGUF files.

Prerequisite: [Catalog](Catalog) (`wuji catalog sync`).

## Setup flow

```bash
wuji catalog sync
wuji list providers
wuji provider login openai
wuji list routes
wuji text "Hello" --model <route-model-name>
```

`provider login` stores credentials and usually adds **routes** to `.wuji/config.yaml`.  
Security: [Secrets](Secrets-and-Credentials).

## Commands

```bash
wuji provider list
wuji provider logout <provider-id>
```

The CLI prints hints (API key URLs) during login.

## Catalog vs local

| | Cloud | Local |
|--|-------|--------|
| Driver | API entries after login | llama, vllm, a1111, … |
| Model names | `wuji list models` | [Models & artifacts](Models-and-Artifacts) |
| GPU on your machine | Usually no | Often yes |

## Labs and routes

- **Labs:** `wuji list labs` — catalog metadata  
- **Routes:** `wuji list routes` — your active config  

## Environment variables

`wuji provider list` shows relevant env vars when set (e.g. AWS for Bedrock).

## Verify

```bash
wuji catalog status
wuji list routes
wuji provider list
```
