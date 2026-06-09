---
name: feedback-shopify-atomic-writes
description: On Windows, Claude Code's Write tool uses atomic writes that create transient `*.tmp.PID.HASH` files. The Shopify theme dev watcher captures these mid-write and rejects them, which can block the real file from uploading.
metadata:
  type: feedback
---

When working on a Shopify theme on Windows with `shopify theme dev` running, the Write tool produces transient `*.tmp.PID.HASH` files during atomic save. The Shopify CLI watcher sometimes captures these files before they're renamed and fails the upload with:
- "contains illegal characters"
- "Doit avoir une extension de fichier .liquid"

When that happens, the real file is also blocked from upload, and `templates/*.json` referencing the section fails with "ne fait pas référence à un fichier de section existant".

**Why:** observed on the Mada Arôme project (2026-05-27). Confirmed that no `.tmp` files remained on disk; the issue is purely a timing race between atomic write and the Shopify watcher.

**How to apply:** when starting work on any Shopify theme project, check that `.shopifyignore` exists at the theme root with at minimum:

```
*.tmp.*
*.tmp
*~
```

After creating or updating `.shopifyignore`, ask the user to restart `shopify theme dev` (Ctrl+C and rerun). The ignore patterns are only loaded at watcher startup, not at runtime.

Also include in `.shopifyignore` anything that is not part of the theme bundle: `BRIEF.md`, `CLAUDE.md`, `AGENTS.md`, `memory/`, `node_modules/`, `package-lock.json`, IDE folders.
