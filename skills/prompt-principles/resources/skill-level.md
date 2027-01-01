# Skill-Level Principles

## Write for the Agent Mid-Task

Write the method, criteria, and vocabulary for the work the skill covers, as instructions that hold in any agent that loads it. Leave the agent's job and delegation to the agent's body: a skill that assumes its caller ("the orchestrator", "your lead") or restates a role breaks in every other agent that loads it. A skill can define what its method produces, such as a review's findings and verdict; the agent's body owns its overall report.

## Put Agent Method in Skills

Put an agent's method, procedure, and domain knowledge in skills
(`model-invocable: false`) rather than burying them in the agent body. That
keeps the agent a thin wrapper over its skills and lets someone who prefers not
to use subagents — or runs on a skills-only host (Codex plugins, Claude.ai
`.skill` zips) — load the method directly in any session.

## Match Skill Naming to Agent Mode

Split how a skill pairs with an agent by whether the agent runs inline as a primary interactive lead or is spawned by default:

- **Primary interactive leads (`mode: primary` run inline via `/<name>`):** when a primary lead has a user-invocable skill, `/<name>` IS the method skill itself, with no `<name>-skill` twin. Typing `/<name>` runs in the current chat (never spawning a `<name>` subagent) and pulls in its companions via `skills:` and `subagents:` cascades; `agents/<name>.md` is a thin wrapper that loads `/<name>`.
- **Spawned workers (`mode: subagent`, or a `mode: primary` agent spawned by default such as `sweeper`):** never give a worker-method skill the same name as a spawned agent users invoke with `/<name>`, because typing `/<name>` inside a lead session would dump the worker prompt inline into the lead's context instead of spawning the agent.
  - **Subagent (`agents/<name>.md`):** model, permissions, sandbox, `standing-context`, and `skills.load: [<name>-skill]` (or an existing shared domain skill such as `/story-review` or `/prompt-review`, rather than duplicating it), letting cascades supply companions.
  - **Worker method (`skills/<name>-skill/SKILL.md`):** `user-invocable: false` and `model-invocable: false`; holds the execution method loaded by the subagent or by the launcher on skills-only hosts. Because a user-invocable launcher listing `<name>-skill` in `skills.available` keeps it model-loadable in native harnesses (such as Claude Code), narrow its description opening (`"Worker method for the <name> agent, or for /<name> where subagents aren't available: ..."`) rather than `"or any session..."`, which invites leads to run the work inline instead of spawning.
  - **Optional user launcher (`skills/<name>/SKILL.md`):** user-invocable (default), `model-invocable: false`, `metadata.type: mode-shift`, `skills: { available: [<name>-skill] }`, and `subagents: [<name>]`. Tells a host with subagents how to prepare the isolated brief and spawn `<name>`. Add a launcher only for subagents users invoke via `/<name>`, since harnesses that ignore `model-invocable: false` still include every skill's description in the model's list.
  - **Skills-only fallback in launchers:** without subagents, tell the model to load `/<name>-skill` directly — never ask the user to type a hidden `/<name>-skill` command. For blind or clean-context workers (`cold-reader`, `reader-sim`, `character-sim`, `agent-sim`), split the step: if the chat already carries only the clean inputs, load `/<name>-skill` inline; otherwise hand the clean inputs to the user for a fresh chat with `/<name>`.

## Cascade Companions and Hide Internal Skills

Declare companion `skills: { load, available }` and `subagents: [...]` on the skill that needs them, so agent profiles stay thin and companion dependencies travel with the skill. In a chat started by hand only `load` carries over, so name each `available` skill and subagent in the body where it is used.

- **Know what expands at Turn 1:** `skills.load` expands transitively and merges every transitively loaded skill's `available:` and `subagents:` onto the loading agent. `skills.available` stays lazy until activated.
- **Name subagents on the skill that uses them — after checking who loads it:** `subagents:` lets every agent that loads the skill spawn, even one with `tools.agent: deny`. Before adding it, check which agents load the skill here and in dependent packages. Where one must stay unable to spawn, set `subagents: []` in its config or `capabilities.spawn: false` on that agent, or keep the key off the skill.
- **Guard against `load`/`available` leaks:** keep lead-only or blind-breaking skills out of `load` and `available` on skills loaded by narrow or blind workers.
- **Hide internal and worker skills with `user-invocable: false`:** keep `/` menus limited to real user entry points and verbs (some harnesses ignore it; see Mars's skill compilation page). Hidden skills stay model-loadable wherever an agent or invocable skill reaches them via `skills:`; never leave a skill with both `model-invocable: false` and `user-invocable: false` and no inbound references.

## Choose How It Loads

Each way a skill reaches an agent spends a different budget:

- **Always loaded** costs context on every turn of every run. Reserve it for what the agent needs every run, and keep the pool small: in one benchmark 1–3 focused skills helped most (`resources/research.md`), so each further one must be needed on every run.
- **Self-loaded on demand** costs one description line on every turn, and that line's wording decides whether the agent ever loads it. Put the load trigger at the start of the `description` in the concrete tasks and artifacts the agent will be handling ("Load before writing or revising any chapter, article, doc, or README: ..."), plus one inline pointer at the decision step where a calling skill needs it; cut repeated reminders.
- **Attached by a caller** costs nothing until a caller that knows the work needs it attaches it.
- **Invoked only by a human** costs no context and spends the human's memory instead: they have to know it exists.

Pick the cheapest path that still reaches the agent when the work needs it. Meridian's `prompt-authoring__meridian` (`resources/skills.md`) maps each path to its fields.

## Disclose Progressively

`/prompt-principles` covers what goes in the body and what goes behind a pointer. Inside a skill, a resource loads only when the agent opens it, so the body names each resource with when to open it; a resource nothing names is rarely read. Split resources by the cases that use them: if two files always load together, merge them; if one file mixes cases, agents load irrelevant context to reach the paragraph they need. When another skill in the same package needs one of those resources directly, link it with a relative symlink inside the package (`resources/<file>.md` → `../../<owner>/resources/<file>.md`) instead of forcing a two-hop load through the owning skill's menu — Mars dereferences package symlinks into copies on sync and plugin build while git keeps one source of truth.

## Separate Principles, Methods, and References

Keep three kinds of guidance in separate skills so changing one never corrupts the others:

- **Principles (`metadata.type: principle`):** first-principles truth about what makes the work good — durable across models, workflows, and humans. Keep model-era workarounds, style-ban checklists, and adherence scaffolds out of `principle` skills.
- **Methods (`metadata.type: method`):** working procedures and scaffolds for how an agent does the work — including ad-hoc techniques used to push current models to hit the principles (drafting loops, comment/scratchpad workflows, model-specific anti-tell lists). Methods may echo or point to the principles they serve, while staying isolated so they can be A/B tested, swapped, or deleted as models improve without touching timeless principles.
- **References (`metadata.type: reference`):** passive lookup knowledge — domain craft vocabulary, lenses, formats, and tool manuals consulted when relevant rather than executed as a procedure.

Keep tool operation (mechanism) separate from guidance about how to use the tool well: a tool reference can support many methods, and a method survives a tool change. Put deterministic steps in scripts, say whether the agent runs or reads them, and let scripts handle ordinary errors so noise stays out of context.
