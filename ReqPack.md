# ReqPack

Wuji distributes the **CLI** and **driver plugins** as ReqPack packages.

## CLI

```bash
rqp install wuji-ai
```

## Drivers

```bash
rqp install wuji llama
rqp install wuji vllm
```

Use the **wuji** package manager driver: `rqp install wuji <id>`.

Catalog: [wuji-registry](https://github.com/Coditary/wuji-registry) → `packages.json`.

## wuji-ai release index

`wuji-ai-index.json` in the registry points to GitHub release `.rqp` artifacts.

## After install

```bash
wuji list drivers
wuji info driver llama
```

[Drivers](Drivers).
