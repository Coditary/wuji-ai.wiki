# Observability

## Text stats

```bash
wuji stats
wuji stats --since 24h
wuji stats --since 7d
```

Reads `.wuji/metrics/requests.jsonl` (text generation log). Useful for rough usage and latency trends, not full APM.

## Resources

```bash
wuji resources status
wuji resources detect
wuji resources explain
```

[Memory & scheduling](Memory-and-Scheduling).

## Logs

- `.wuji/logs/` when a background process writes logs  
- Inference backends (vLLM, WebUI) have their own logs  

[Troubleshooting](Troubleshooting).

## Config and MCP status

```bash
wuji info config
wuji list mcp
wuji info mcp <name>
```

## Verify

```bash
wuji stats
wuji resources status
```
