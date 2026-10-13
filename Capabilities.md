# Capabilities

```bash
wuji list capabilities
```

| Capability | Typical command |
|------------|-----------------|
| `text` | `wuji text` |
| `image` | `wuji image` |
| `video` | `wuji video` |
| `audio` | `wuji audio` |
| `mesh` | `wuji mesh` |
| `rag` | `wuji rag` |
| `data` | `wuji data` |
| `decision` | `wuji decide` |
| `train` | `wuji train` |
| `dataset` | `wuji dataset` |

Which drivers implement which capability: `wuji info driver <id>`.

Set defaults:

```bash
wuji config set driver text llama
wuji config set driver image a1111
```

[Drivers](Drivers), [Configuration](Configuration).
