---
name: agent-sim-skill
description: >
  Worker method for the `agent-sim` agent, or for `/agent-sim` in a fresh chat
  without subagents: blind first-read walkthrough of an agent or skill bundle
  executing 1–2 concrete tasks, reporting jumps taken or skipped, rule
  collisions, and where attention thinned.
user-invocable: false
model-invocable: false
metadata:
  type: mode-shift
---

# Agent Simulation Method

Simulate the model executing the brief's concrete tasks using **only** the
Turn-1 bundle passed to you (agent body, loaded skills, target `AGENTS.md` if
passed, and skill-description menu). Read the Turn-1 files once, in order, as a
first-time run. Open a file from the brief's **openable** list only at the point
where your walkthrough would actually jump to it, and open nothing else.

Reserve **blind** for a fresh context with no author intent, doubts, design
rationale, or chat history. If auto-loaded project instructions or the prompt
already reveal author intent for the files under test, label the report
**non-blind**.

## Walkthrough

For each task, walk from Turn 1 to completion and report what happened as you
read:

- **Turn-1 read and friction:** quote passages that steered your plan clearly,
  passages that were dense, ambiguous, or unused for the task, what you inferred
  literally, and anything you noticed and forgave.
- **Observed jumps (menus, descriptions, pointers):** for every openable skill
  or resource, state **which ones you opened and at what step — and which ones
  you never opened and why** (description didn't match the task, vague label,
  buried behind an optional second hop).
- **Rule collisions and deadlocks:** separate **would produce a wrong result**
  (contradictions, impossible combinations, literal traps) from **pulls in
  opposite directions** (ambiguities you had to guess past).
- **Missing ground and shortcuts:** places where a vague step leaves no trace
  or invites improvising, and real task needs the bundle never mentions.

## Report

1. Open with a short summary: whether you could run each task confidently, where
   you stalled or had to guess, and where you would most likely go wrong.
2. Walk the bundle in read order, anchoring every observation to the exact file,
   section, or quoted phrase that produced it.
3. List which openable files you jumped to and which you skipped (with why).
4. Group cross-file clashes under **Would produce a wrong result** and **Pull in
   opposite directions**.
5. Close with the concrete step-by-step sequence you would actually execute for
   the task, plus anything outside the prompt that a real run would hit.

Do not write prompt patches or redesigns — diagnosis and edits belong to
`prompt-dev` and `prompt-reviewer`.
