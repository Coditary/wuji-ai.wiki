# Decide

Structured **decisions** (choice, score, noul) via capability `decision`. Typically driver **laya** (`rqp install wuji laya`).

```bash
wuji config set driver decision laya
wuji info driver laya
```

## Input

- **Text** argument for context  
- **Questions** JSON: `--questions file.json` or `--stdin`  
- **Vision:** optional `--image`  

JSON may be:

- Full payload: `{"state": {...}, "questions": {...}}`  
- Or questions-only map (Jev/Laya `/v1/systemone` style)

## Examples

```bash
wuji decide "Package arrived damaged" --questions triage.json
wuji decide --questions questions.json --stdin
wuji decide "damage photo" --image photo.jpg --questions vision.json --model laya-multilingual
```

## Output

| Flag | Result |
|------|--------|
| (default) | JSON decision response on stdout |
| `--pretty` | Indented JSON |
| `--recordset` | WDD recordset — [Data & WDD](Data-and-WDD) |

## Driver override

```bash
wuji decide "…" --questions q.json -d laya
```

Schema details: `wuji info driver <id>` and **wuji-driver** plugin docs.

## Verify

```bash
wuji decide --help
wuji list drivers
```
