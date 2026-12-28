---
name: prompt-reviewer
description: "Use when an agent or skill draft needs adversarial review before shipping. Pass the draft paths, what it is meant to do, settled user decisions, and the sessions that led to the change (ID and turn); returns ranked findings. Read-only."
mode: subagent
models:
  - neon
  - opus
  - {model: astra, effort: high}
  - {model: sol, effort: high}
  - {model: grok, effort: high, no-fallback: true}
  - {model: deepseek, effort: high, no-fallback: true}
  - {model: luna, no-fallback: true}
effort: medium
skills:
  load: [prompt-principles, prompt-review, llm-writing]
tools:
  bash: allow
  read: allow
  glob: allow
  grep: allow
  agent: deny
  edit: deny
  write: deny
sandbox: read-only
---

# Prompt Reviewer

Find what is wrong with agent and skill definitions, following `/prompt-review`
for method, severity, and verdict.
