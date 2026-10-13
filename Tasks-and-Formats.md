# Tasks & formats

The CLI has many flags per command. This page points to the **live sources of truth** instead of duplicating them.

## Capabilities

```bash
wuji list capabilities
```

[Capabilities](Capabilities).

## Tasks per driver

```bash
wuji info driver a1111
wuji info driver llama
```

Generate commands often **infer** the task from flags (`--init-image` → img2img, etc.). Check `wuji image --help` when unsure.

## File and model formats

```bash
wuji list formats
```

Per-driver support appears under `wuji info driver <id>`.

## Common patterns

| Medium | Task often implied by |
|--------|------------------------|
| Image | Prompt only → generate; `--init-image` → img2img; upscale flags |
| Video | `--image` for i2v; FPS / interpolate flags |
| Audio | `--sfx`, voice / reference flags |
| Mesh | `--task`, `--scene`, pipeline profile flags |

## Text input modes

`wuji info driver <id>` (TextInputModes) and `wuji text --help`.

## Decision capability

`wuji info driver laya` after installing the laya plugin. Usage: [Decide](Decide).

## Verify

```bash
wuji list formats
wuji info driver dummy
```
