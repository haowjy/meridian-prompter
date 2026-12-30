---
name: prompt-review
description: >
  Review method for the `prompt-reviewer` agent, or for `/prompt-reviewer` in a
  fresh chat without subagents: finds failure modes in agents, skills, or
  prompts and ranks them by severity.
user-invocable: false
model-invocable: false
skills:
  load: [prompt-principles, llm-writing]
metadata:
  type: reference
---

# Prompt Review

Read the target **together with what loads beside it** (its agent profile, always-loaded `skills.load`, what its skills cascade in, linked skills, caller-visible descriptions, and downstream agents that load a changed skill) before judging any single line. Review prompt quality first with `/prompt-principles` and `/llm-writing` as the lens, opening the matching `/prompt-principles` resources (`resources/agent-level.md` or `resources/skill-level.md`, `resources/system-level.md` for leads and multi-agent flow, and `resources/model-fit.md` when editing a `models` list or hunting older-model fossils). For frontmatter, permissions, models, plugins, or harness compilation, check `meridian skills prompt-authoring__meridian` (and where it doesn't settle it, the matching page listed by `meridian -h` or `meridian mars -h`).

These prompts run on strong models that already do most work well, so every line has to earn its words. A finding names a run that is likely, not merely possible, where a strong model given the prompt as written does something the owner would care about, and a fix worth its words. Quote the exact text and propose the edit. A fix that adds a condition or caveat for a rare case usually costs more than the case: list those in one line each under "Considered, not worth a line."

## What to Check

- **Delete or restructure before patching.** Deletion is the first-choice fix. Whenever you see a new rule, guardrail, caveat stack (`"unless..."`, `"except..."`, `"remember to still..."`), or scattered harness/edge exceptions, ask: *what existing line, bad structure, or old-model failure is behind this?* Propose deleting or reshaping that, or collapsing scattered exceptions into one clean rule or table, before adding another caveat. Hold your own proposed fixes to the same test. Flag blanket override clauses beside hard rules (`"use judgment to override"`, `"just go ahead"`), judgment rules missing a concrete `why`, and guardrails that clash with the target model family (`/prompt-principles` `resources/research.md`).
- **Continuity and easy ways out.** Check across all loaded files for conflicting rules and for `description` promises that the body never delivers. Ask of every requirement: *how could a literal model claim it obeyed this without doing the real work?* Flag hedges (`"try to"`, `"if possible"`), steps that leave no trace, weaker options placed beside the thorough path, reusable skills (`metadata.type: principle`) that would override a target repo's `AGENTS.md`, and skills in `skills.load` that the agent doesn't need on every run.
- **Semantic jumps and real-job walkthrough.** Trace 2 realistic tasks (including one borderline case) from Turn 1 to finish across skill descriptions, inline pointers, resource hops, and alternate entry paths (skills-only hosts, mid-session slash commands). Flag labels or descriptions whose wording wouldn't let an agent predict what's behind the jump before opening it, decision-changing constraints hidden behind an optional second hop, or rules that collide at the end of the job. Recommend spawning `agent-sim` when a multi-file bundle needs a fresh blind first-read simulation.
- **Evidence check.** Open every session cited as the reason for the change and read the cited turns: do they show the failure or request claimed, and does the edit address its cause? Report each one as supports, doesn't support, or couldn't open. A summary in the brief doesn't count as opening it. Check that before-and-after examples say which parts are real runs.

After the prompt-quality pass, run a lighter mechanics pass with `resources/mechanics.md`.

## Report

Start with a short overall assessment and list the files read. Rank findings by how much they change behavior, tagging each **blocking** (likely wrong action, silent skip, broken jump, or cross-file contradiction) or **important** (materially weakens steering or wastes context); anything below that bar goes under "Considered, not worth a line." End with a verdict: **request changes** if any blocking finding exists, **approve with notes** if only important findings exist, or **approve**.
