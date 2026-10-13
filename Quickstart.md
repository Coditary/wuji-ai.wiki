# Quickstart

## Install

```bash
rqp install wuji-ai
wuji --version
```

More options: [Installation](Installation).

## First command

Without extra setup, Wuji uses the built-in **dummy** driver:

```bash
wuji text "Hello, world"
```

## See your setup

```bash
wuji list
wuji info config
```

[Project layout](Project-Layout) explains `.wuji/`.

## Optional: cloud catalog

Only if you plan to use `wuji provider login` or browse catalog models:

```bash
wuji catalog sync
```

[Catalog](Catalog).

## Next

| Goal | Page |
|------|------|
| Local LLM or images | [Drivers](Drivers) |
| Scripts | [Shell & scripting](Shell-and-Scripting) |
| Full command list | [Usage overview](Usage-Overview) |
