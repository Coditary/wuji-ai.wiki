# Memory & scheduling

For `wuji text`, `image`, `video`, `audio`, and `mesh`, Wuji coordinates **RAM and VRAM** across parallel CLI processes.

Long explanation in the terminal:

```bash
wuji resources explain
```

## Flow (short)

1. Lock: `.wuji/runtime/scheduler.lock`  
2. Plan: fit model in budget or **evict** other loaded servers  
3. Run the command  
4. **Transient** jobs (many image/video runs) unload afterward  
5. With **lazy_restore** (default), evicted models reload on the next matching command  

State file: `.wuji/runtime/scheduler.json`

## Commands

```bash
wuji resources status
wuji resources detect
wuji resources init
wuji load vllm --model org/model
wuji unload all
wuji kill
```

## Config (`drivers.resources`)

```bash
wuji config set resources total_ram_mb 32768
wuji config set resources idle_shutdown_seconds 600
```

Without a resources block, Wuji detects system RAM and GPU memory (e.g. via `nvidia-smi`) and applies conservative defaults.

Metrics: [Observability](Observability). Effective config: `wuji info config`.
