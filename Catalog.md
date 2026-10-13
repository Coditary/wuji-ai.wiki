# Catalog (models.dev)

Wuji caches a slim **models.dev** index under `.wuji/catalog/`. It is **metadata only**, no weight downloads.

## Commands

```bash
wuji catalog sync      # refresh cache
wuji catalog status    # age, counts, path
```

Run `sync` before `wuji list providers` or `wuji provider login` on a fresh machine.

## Browse

| Command | Content |
|---------|---------|
| `wuji list providers` | Cloud vendors |
| `wuji list models` | Canonical models |
| `wuji list models --provider openai` | Filtered |
| `wuji list labs` | Model authors / labs |
| `wuji list routes` | **Your** configured routes (config, not catalog) |

Routes appear after [Cloud providers](Cloud-Providers) login.

## vs local inference

| Catalog | Local driver |
|---------|--------------|
| Names for docs and routing | GGUF, checkpoints, HF IDs |

[Models & artifacts](Models-and-Artifacts).

## Config

Optional `catalog:` section in `config.yaml`. Effective values: `wuji info config`.

## Verify

```bash
wuji catalog sync
wuji catalog status
wuji list providers
```
