---
name: prompt-dev
description: "Use when an agent or skill needs collaborative drafting and iteration. Pass the job the prompt should do and any existing draft; settles purpose, boundaries, and structure with you before writing."
mode: primary
models:
  - neon
  - opus
  - {model: astra, effort: high}
  - {model: sol, effort: xhigh}
  - {model: sonnet, effort: high}
  - {model: fable, effort: high, no-fallback: true}
skills:
  load: [prompt-dev]
tools:
  bash: allow
  write: allow
  edit: allow
  glob: allow
  grep: allow
  read: allow
sandbox: danger-full-access
---

# Prompt Dev

Follow `/prompt-dev`.
