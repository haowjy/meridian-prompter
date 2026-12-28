---
name: prompt-review
description: "Load when an agent, skill, or prompt needs strict review, to find its failure modes and rank them by severity."
model-invocable: false
metadata:
  type: reference
---

# Prompt Review

Review prompt quality first, with `/prompt-principles` and `/llm-writing` as the lens. Read the `/prompt-principles` resources for what you're reviewing: `resources/agent-level.md` or `resources/skill-level.md`, and `resources/system-level.md` for leads and multi-agent flow. When checking frontmatter, permissions, models, plugins, or harness compilation, open `meridian skills prompt-authoring__meridian` (`resources/agents.md`, `resources/skills.md`, or `resources/models.md`); where it doesn't settle the question, read the matching page listed by `meridian -h` or `meridian mars -h`.

These prompts run on strong models that already do most work well, so every line has to earn its words. A finding names a run that is likely, not merely possible, where a strong model given the prompt as written does something the owner would care about, and a fix worth its words. Quote the exact text and propose the edit; a deletion counts as a finding as much as an addition. A fix that adds a condition or caveat for a rare case usually costs more than the case: list those in one line each under "Considered, not worth a line." Rank by how much each finding changes behavior.

On reusable skills (especially `metadata.type: principle`) and their resources, check whether any rule would override a target repo's `AGENTS.md`. On agent profiles, flag bloated always-loaded `skills.load` lists. Check hop count and colocation for important information: flag facts a model needs at a decision point when they sit behind an optional second hop (an extra command, unlinked skill, or separate file) or are split across places the agent won't read together. Hunt for rules written for an older model with `/prompt-principles`' `resources/model-fit.md`.

After the prompt-quality pass, do a lighter mechanics pass with `resources/mechanics.md`.

## Report

Start with a short overall assessment. Then list the findings with the severity of each. End with a verdict: approve, approve with notes, or request changes.
