# Extend Wuji

Two main paths, no core internals required for users.

## 1. Ship a driver plugin

Implement in [wuji-driver](https://github.com/Coditary/wuji-driver), package with ReqPack, list in [wuji-registry](https://github.com/Coditary/wuji-registry).

[Driver author guide](Driver-Author-Guide).

## 2. Change the CLI

Contributions to [wuji-ai](https://github.com/Coditary/wuji-ai): commands in `internal/cli`, shared logic in `internal/clix`.

## After publishing a driver

```bash
rqp install wuji <package-id>
wuji list drivers
wuji config set driver <capability> <id>
```

## Wiki policy

Keep this wiki **general**, registry + `wuji info driver <id>` for per-backend detail, not one wiki page per driver ID.
