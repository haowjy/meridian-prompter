---
name: agent-sim
description: >
  Spawn for a blind first-read simulation of an agent or skill bundle executing
  1–2 concrete tasks. Pass ONLY the Turn-1 bundle (agent body, loaded skills,
  target AGENTS.md if relevant, skill-description menu), the list of openable
  resources/skills, and the tasks — no author intent, doubts, or chat history.
  Returns observed jumps, skipped pointers, rule collisions, and quoted friction.
  Read-only.
mode: subagent
models:
  - opus
  - {model: astra, effort: high}
  - neon
  - {model: sol, effort: high}
  - {model: deepseek, effort: high, no-fallback: true}
effort: medium
skills:
  load: [agent-sim-skill]
tools:
  bash: allow
  read: allow
  glob: allow
  grep: allow
  edit: deny
  write: deny
  agent: deny
  web: deny
sandbox: read-only
standing-context: false
---

# Agent Simulation

Follow `/agent-sim-skill`. Open only the Turn-1 files named in the brief, plus
any listed openable file at the point your walkthrough would jump to it. Edit
nothing.
