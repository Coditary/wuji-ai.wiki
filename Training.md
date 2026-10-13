# Training

```bash
wuji train --help
```

Subcommands by modality: `text`, `image`, `video`, `audio`, `mesh`, `voice` (availability depends on installed drivers).

## Inline training

Some generate commands accept `--train` (see `wuji text --help`, `wuji image --help`).

## Datasets

```bash
wuji dataset --help
wuji list datasets
wuji dataset create mydata --path ./data
```

Prefer `wuji list datasets` over deprecated `wuji dataset list`. [Deprecated commands](Deprecated-Commands).

## Requirements

- Driver with `train` / `dataset` — `wuji info driver <id>`  
- Base model and dataset paths are backend-specific — [Drivers](Drivers), [Models & artifacts](Models-and-Artifacts)  

## Resources

Long jobs interact with the [scheduler](Memory-and-Scheduling). Logs: [Observability](Observability).

## Verify

```bash
wuji train --help
wuji list datasets
```
