# Deprecated commands

Older aliases may still work but should be avoided.

## `wuji generate`

| Old | Use |
|-----|-----|
| `wuji generate text …` | `wuji text …` |
| `wuji generate image …` | `wuji image …` |
| `wuji generate video …` | `wuji video …` |
| `wuji generate audio …` | `wuji audio …` |
| `wuji generate mesh …` | `wuji mesh …` |

## `wuji driver` listings

| Old | Use |
|-----|-----|
| `wuji driver list` | `wuji list drivers` |
| `wuji driver info <id>` | `wuji info driver <id>` |
| `wuji driver formats` | `wuji list formats` |
| `wuji driver capabilities` | `wuji list capabilities` |

`wuji driver connect` remains valid for remote gRPC.

## Dataset

| Old | Use |
|-----|-----|
| `wuji dataset list` | `wuji list datasets` |

Other `wuji dataset` subcommands: `wuji dataset --help`.

## Capability alias

`3d` is a deprecated alias for **mesh** in capability names.

## Verify

```bash
wuji text --help
wuji list drivers
```
