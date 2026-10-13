# Contributing to the wiki

Source repo: **`wuji-ai.wiki`** (submodule or sibling of [wuji-ai](https://github.com/Coditary/wuji-ai)).

Navigation: `_Sidebar.md` · Footer: `_Footer.md`

## Principles

- **English** for all pages  
- **General** docs, no wiki page per driver ID ([Drivers](Drivers) + registry + `wuji info driver`)  
- **CLI first**, copy-paste examples; link to `--help`  
- **No core internals**, usage and extension only  

## When the CLI changes

For new commands or major flags in wuji-ai, update:

- [Usage overview](Usage-Overview) or the topic page (RAG, Decide, …)  
- [Discovery](Discoverability)  
- [Glossary](Glossary) if new terms appear  
- [Deprecated commands](Deprecated-Commands) for deprecated aliases  
- `_Sidebar.md` only when adding a **new top-level page**  

## Page template

```markdown
# Title

One or two sentences.

## …

## Verify
\`\`\`bash
wuji …
\`\`\`
```

## Publish

Commit and push the wiki repository; GitHub Wiki mirrors it when configured.
