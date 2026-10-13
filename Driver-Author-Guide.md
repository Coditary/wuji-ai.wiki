# Driver author guide

Goal: a backend installable as **`rqp install wuji <id>`** and visible in `wuji list drivers`.

## Checklist

1. Pick [capabilities](Capabilities) to implement  
2. Add `<id>/` in **wuji-driver** with `cmd/wuji-driver-<id>/`  
3. Implement gRPC protocol (copy an existing driver)  
4. Add `drivers.<id>` config in wuji-core if new keys are needed (PR to wuji-core)  
5. ReqPack metadata (`reqpack.lua`, dependencies)  
6. Entry in **wuji-registry** `packages.json`  
7. Verify: `wuji info driver <id>`, smoke test generate commands  

## What end users rely on

| Artifact | Purpose |
|----------|---------|
| Driver ID | `-d`, `capability_drivers` |
| `wuji info driver` | Capabilities, tasks, formats |
| `wuji info config` | Resolved `drivers.<id>` |

Document behavior in the plugin README; link patterns from [Drivers](Drivers).

## Wiki

Do not add a mandatory wiki page per driver ID, update registry and CLI help instead.

## Links

[ReqPack](ReqPack), [Extend Wuji](Extend-Wuji).
