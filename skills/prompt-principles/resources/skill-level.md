# Skill-Level Principles

## Write for the Agent Mid-Task

Write the method, criteria, and vocabulary for the work the skill covers, as instructions that hold in any agent that loads it. Leave the agent's job and delegation to the agent's body: a skill that assumes its caller ("the orchestrator", "your lead") or restates a role breaks in every other agent that loads it. A skill can define what its method produces, such as a review's findings and verdict; the agent's body owns its overall report.

## Put Agent Method in Skills

Put an agent's method, procedure, and domain knowledge in skills
(`model-invocable: false`) rather than burying them in the agent body. That
keeps the agent a thin wrapper over its skills and lets someone who prefers not
to use subagents — or runs on a skills-only host (Codex plugins, Claude.ai
`.skill` zips) — load the method directly in any session.

## Name Launchers Apart from Worker Methods

Never give a worker-method skill the same name as a subagent users invoke with
`/<name>`: typing `/<name>` inside a lead session would dump the worker prompt
inline into the lead's context instead of spawning the subagent.

- **Subagent (`agents/<name>.md`):** model, permissions, sandbox,
  `standing-context`, and `skills.load: [<name>-skill, ...]` (or an existing
  shared domain skill such as `/story-review` or `/prompt-review`, rather than
  duplicating it).
- **Worker method (`skills/<name>-skill/SKILL.md`):** `model-invocable: false`;
  holds the execution method loaded by the subagent or invoked directly in a
  session that isn't using subagents.
- **Optional user launcher (`skills/<name>/SKILL.md`):** `model-invocable: false`,
  `metadata.type: mode-shift`; tells the current session how to prepare the
  isolated brief/context and spin up the `<name>` subagent (or hand a clean
  bundle to a fresh chat with `/<name>-skill` without subagents). Add this only
  for subagents users invoke via `/<name>`, since harnesses that ignore
  `model-invocable: false` (`agy`, `opencode`) still include every skill's
  description in the model's list.

## Choose How It Loads

Each way a skill reaches an agent spends a different budget:

- **Always loaded** costs context on every turn of every run. Reserve it for what the agent needs every run, and keep the pool small: in one benchmark 1–3 focused skills helped most (`resources/research.md`), so each further one must be needed on every run.
- **Self-loaded on demand** costs one description line on every turn, and that line's wording decides whether the agent ever loads it. Put the load trigger at the start of the `description` in the concrete tasks and artifacts the agent will be handling ("Load before writing or revising any chapter, article, doc, or README: ..."), plus one inline pointer at the decision step where a calling skill needs it; cut repeated reminders.
- **Attached by a caller** costs nothing until a caller that knows the work needs it attaches it.
- **Invoked only by a human** costs no context and spends the human's memory instead: they have to know it exists.

Pick the cheapest path that still reaches the agent when the work needs it. Meridian's `prompt-authoring__meridian` (`resources/skills.md`) maps each path to its fields.

## Disclose Progressively

`/prompt-principles` covers what goes in the body and what goes behind a pointer. Inside a skill, a resource loads only when the agent opens it, so the body names each resource with when to open it; a resource nothing names is rarely read. Split resources by the cases that use them: if two files always load together, merge them; if one file mixes cases, agents load irrelevant context to reach the paragraph they need.

## Separate Mechanism from Method

Keep tool operation separate from guidance about how to use the tool well. Mechanism is reusable across tasks; method depends on what the worker is trying to accomplish. When they are separate, a tool skill can support many methodologies and a methodology skill can survive a tool change. Put a deterministic step in a script, and say whether the agent runs it or reads it. A script that handles ordinary errors itself keeps them out of the agent's context.
