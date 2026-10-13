# Wuji Wiki

**Wuji** is a unified CLI for local AI backends and cloud APIs. This wiki covers how to **use** and **extend** Wuji (drivers, ReqPack)—not internal core implementation details.

When this wiki and the CLI disagree, trust **`wuji <command> --help`**.

## Getting started

| Goal | Page |
|------|------|
| Run your first command | [Quickstart](Quickstart) |
| Install CLI and drivers | [Installation](Installation) |
| Terms (driver, capability, route, …) | [Glossary](Glossary) |
| `.wuji/` directory | [Project layout](Project-Layout) |
| `config.yaml` | [Configuration](Configuration) |
| Find the right command | [Discovery](Discoverability) |

## Using Wuji

| Topic | Page |
|-------|------|
| Commands | [Usage overview](Usage-Overview) |
| Pipes and scripts | [Shell & scripting](Shell-and-Scripting) |
| What Wuji can do | [Capabilities](Capabilities) |
| Tasks and file formats | [Tasks & formats](Tasks-and-Formats) |
| Backends | [Drivers](Drivers) |
| Weights, LoRAs, paths | [Models & artifacts](Models-and-Artifacts) |
| models.dev cache | [Catalog](Catalog) |
| Cloud APIs | [Cloud providers](Cloud-Providers) |
| API keys and credentials | [Secrets](Secrets-and-Credentials) |
| RAM and VRAM | [Memory & scheduling](Memory-and-Scheduling) |
| Retrieval | [RAG](RAG-Guide) |
| Embeddings and tables | [Data & WDD](Data-and-WDD) |
| Structured decisions | [Decide](Decide) |
| Fine-tuning | [Training](Training) |
| MCP servers | [MCP](MCP) |
| Stats and logs | [Observability](Observability) |

## Extending Wuji

| Topic | Page |
|-------|------|
| Overview | [Extend Wuji](Extend-Wuji) |
| Ship a new driver | [Driver author guide](Driver-Author-Guide) |
| ReqPack packages | [ReqPack](ReqPack) |

## Help

- [Deprecated commands](Deprecated-Commands)
- [Troubleshooting](Troubleshooting)
- [Contributing to the wiki](Contributing-Wiki)

## Repositories

- [wuji-ai](https://github.com/Coditary/wuji-ai) — CLI  
- [wuji-driver](https://github.com/Coditary/wuji-driver) — plugin drivers  
- [wuji-registry](https://github.com/Coditary/wuji-registry) — ReqPack catalog  
