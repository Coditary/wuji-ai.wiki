# Data & WDD

`wuji data` returns **structured** results (embeddings, detections, tables, graphs).

## Tasks (pick one)

See `wuji data --help`. Examples:

```bash
wuji data "Hello" --embed
wuji data --image photo.jpg --detect
wuji data --csv-file sales.csv --forecast --horizon 7
wuji data --graph-file net.json --node-classify
```

## Output

Flags such as `--json`, `--csv`, `--msgpack`, `--format`, `--pretty` use the shared **WDD** recordset model.

`wuji decide --recordset` uses the same export path.

## Driver

Capability `data` — tasks listed under `wuji info driver <id>`.
