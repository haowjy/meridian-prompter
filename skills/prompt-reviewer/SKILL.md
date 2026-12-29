---
name: prompt-reviewer
description: >
  Run a strict adversarial prompt review on an agent, skill, or prompt draft:
  passes draft paths, intent, settled user decisions, and the sessions that led
  to the change (ID and turn) to `prompt-reviewer`, or runs `/prompt-review` in
  a fresh chat without subagents.
model-invocable: false
skills:
  available: [prompt-review]
subagents: [prompt-reviewer]
metadata:
  type: mode-shift
---

# Prompt Reviewer Launcher

Review agent or skill drafts for failure modes before shipping.

1. **Pass what it needs:** the draft paths (or git diff scope), what the change
   is meant to do, any settled user decisions it should respect, and the
   sessions that led to the change (ID and turn) so it can verify the evidence.
2. **Spawn `prompt-reviewer`:** on a host with subagents, spawn
   `prompt-reviewer` with that brief, then judge each finding yourself — apply
   what holds, reject friction or prescriptive edge-case lists, and never undo a
   settled user decision without asking the user first.
3. **Without subagents (skills-only hosts):** if this chat is already a fresh
   review chat with only the brief and draft paths, load `/prompt-review`
   directly (it pulls in `/prompt-principles` and `/llm-writing`) and run the
   review here. Otherwise hand the user the brief and draft paths to paste into
   a fresh chat with `/prompt-reviewer`.
