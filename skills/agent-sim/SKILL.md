---
name: agent-sim
description: >
  Run a blind first-read simulation of an agent or skill bundle on concrete
  tasks: prepares a blind Turn-1 bundle and spawns `agent-sim`, or runs
  `/agent-sim-skill` in a fresh chat where subagents aren't available.
model-invocable: false
skills:
  available: [agent-sim-skill]
subagents: [agent-sim]
metadata:
  type: mode-shift
---

# Agent Simulation Launcher

Test how an agent actually experiences its prompts on Turn 1 — without author
intent coloring the read.

1. **Pick 1–2 concrete tasks** the target agent or skill should handle,
   including at least one borderline or realistic edge case (for example, a
   README rewrite on a nonfiction agent, or a cross-harness review on a tooling
   skill).
2. **Assemble two file lists:**
   - **Loaded on Turn 1:** the exact files the simulated agent receives at
     startup — its agent body, its `skills.load` files, the target repo's
     `AGENTS.md` when it runs there (minus any notes describing the change under
     test), and the `name: description` menu of its `skills.available` or
     workspace skills.
   - **Openable on demand:** the resource files and available skills those
     files point to, so the sim can follow a jump when its walkthrough reaches
     one.
3. **Strip intent and doubts:** never pass what you changed, branch names, what
   you expect to work, or what you suspect is broken.
4. **Run the simulation:**
   - **Where `agent-sim` can be spawned:** spawn `agent-sim` with only those
     two lists and the tasks. Treat its findings as hypotheses and judge each
     yourself; causes and edits belong to you or `prompt-reviewer`, not the sim.
   - **Without subagents (skills-only hosts):** if this chat already has only
     the clean Turn-1 bundle and tasks (no author intent or prior work context),
     load `/agent-sim-skill` directly and run the simulation here. Otherwise
     hand the user the clean bundle and tasks to paste into a fresh chat with
     `/agent-sim`.
