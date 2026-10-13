# Installation

## CLI (end users)

```bash
rqp install wuji-ai
```

Or via the Wuji ReqPack driver catalog:

```bash
rqp install wuji wuji-ai
```

The installed binary is **`wuji`** (not `wuji-ai`).

GitHub release tarballs and `.rqp` artifacts are published on tagged releases of [wuji-ai](https://github.com/Coditary/wuji-ai).

## Build from source

In the Coditary monorepo:

```bash
cd apps/wuji-ai
make build    # → bin/wuji
```

Requires [wuji-core](https://github.com/Coditary/wuji-core) on the `replace` path in `go.mod`.

## Driver plugins

The CLI alone is enough for **dummy**, built-in **API** routes (after provider login), and **ffmpeg** when it is on `PATH`. For llama, vLLM, Stable Diffusion, etc.:

```bash
rqp install wuji llama
rqp install wuji vllm
```

Package IDs live in [wuji-registry](https://github.com/Coditary/wuji-registry). Enable a driver: [Drivers](Drivers).

## Environment

| Variable | Effect |
|----------|--------|
| `WUJI_ROOT` | Directory that contains `.wuji/` ([Project layout](Project-Layout)) |
| `WUJI_DAEMON=1` | Talk to a separate background core process (advanced; usually unnecessary) |

## Verify

```bash
wuji --version
wuji list drivers
```
