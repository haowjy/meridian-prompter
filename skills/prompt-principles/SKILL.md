---
name: prompt-principles
description: "Load when writing or reviewing anything an agent reads: agent prompts, skills, AGENTS.md. The principles that make it steer behavior reliably."
user-invocable: false
model-invocable: true
skills:
  available: [llm-writing]
metadata:
  type: principle
---

# Prompt Principles

Use `/llm-writing` alongside this skill. For Meridian and Mars package formats, frontmatter, plugin compilation, and harness mechanics, open `meridian skills prompt-authoring__meridian` directly (and its `resources/agents.md`, `resources/skills.md`, or `resources/models.md`); where it doesn't settle the question, read the matching page listed by `meridian -h` or `meridian mars -h`.

Assume a strong model that already codes, reviews, plans, interviews, and tests well, and follows what it reads literally. Most of the work is deleting what it doesn't need and stating the rest unambiguously.

## Core Principles

- **Write for the layer's reader.** A *description/pointer* tells a caller when to load, what to bring, and what comes back. An *agent body* states the job for every run. A *skill body* holds in any agent partway through another job. A *resource* serves an agent that chose that depth. `AGENTS.md` serves every agent entering that directory (`/qi-layer`). An *authoring guide* addresses the prompt author, not the running agent.
- **Progressive disclosure and colocation.** Keep every-run judgment and the facts a decision needs colocated at the point the agent makes that decision; put variants, examples, and long procedures behind one-hop pointers. Optional second-hop lookups are routinely skipped (`resources/research.md`), so count the hops to reach important information and keep a concept's definition, rules, and caveats under one heading. Pointer wording decides reach: put the triggering word first, give one trigger per distinct case, sharpen weak pointers before inlining, and point straight to the target (no pure routing layers).
- **Place what matters first (and last).** Put purpose and the main constraint first, the most important reminder last. Separate kinds of information with headers, XML tags, and short sections — structure adds weight where ALL CAPS, repeated "must", and "CRITICAL" cause overtriggering.
- **Every line must change behavior.** If deleting a sentence doesn't change what the models this agent normally runs on do, delete it; settle disagreements with observed behavior. Context only the author knows (the audience, environment facts, the quality bar, the reason for a constraint) usually changes behavior; what goes is what the model would do anyway.
- **Delete and repair root causes before patching.** Before adding a rule for a failure, check whether an existing rule, wording, or structure invited it. If so, fix or delete that and stop: don't also add caps, allowlists, or bans for the symptoms it caused. When a guardrail or workaround causes friction, ask whether the original failure still reproduces on current models — delete the rule or replace scattered exceptions with one clean structure instead of stacking caveats on top. Distinguish broad style-ban lists (usually delete or replace with a judgment cue) from concrete scope or safety prohibitions (keep when the failure still reproduces, `resources/research.md`).
- **Keep one source of truth.** Put each meaning in one place and point to it. Never restate what the environment already shows (config, directory layout, `--help`, harness-injected guidance); record only unwritten conventions, reasons, and gotchas. Outside a dedicated harness-mechanics skill, don't snapshot fast-moving external tool or harness internals (cache paths, CLI flags, config keys, override precedence) into a skill — state the durable principle and tell the agent to check live docs or `--help` at runtime. Agents follow an instruction file over code that contradicts it, so a stale line misleads every run until someone deletes it.
- **Name what to do — and what to avoid — exactly.** State target behavior. Name forbidden patterns concretely ("no pill-shaped buttons", "don't end the turn announcing the next step"); vague bans ("avoid a generic look") only swap one default for another.
- **Separate hard constraints from soft defaults — and put exceptions inline.** Enforce hard constraints (safety, irreversible actions, user-mandated invariants) in permissions, hooks, or code where possible, and state them plainly without hedges. For judgment-heavy defaults, label them explicitly as defaults ("sensible default; adjust when...") or replace them with a judgment cue ("match surrounding style"). Give a short concrete *why* when the model must generalize across open judgment calls; keep exact mechanical rules short and direct (`resources/research.md`). Write scope, named safe actions, and exceptions **inline inside the rule they modify** ("ask before deleting files you didn't create", "...except when..."); a separate "use judgment" line doesn't cancel a `"never"` (`resources/research.md`).
- **Prescribe at the right altitude.** Give exact steps only where mistakes are irreversible or silent (destructive commands, releases, machine-parsed output). Elsewhere state what to optimize for, the boundaries, and what done looks like, reasoning from first principles: one line giving the fact and the action it implies covers more cases than a checklist. If a judgment rule needs a carve-out to be safe, restate the rule. Leave how to think and how often to check to the model: reasoning scaffolds, asking for alternatives where no choice is open, and a check after every action raise cost without better results (`resources/model-fit.md`). Reasoning depth is the effort setting's job. Cut fixed counts, required filenames, and always-run procedures unless the work supplies a reason.
- **Leave no easy way out.** Cut hedges on requirements ("try to", "if possible"), which current models read literally as permission to skip them. End steps on checkable, demanding completion criteria ("every changed caller accounted for", not "once you understand it"). Never offer a weaker option beside the thorough path. State a method as the default tied to a point in the work ("once the draft is approved"), because "when asked" or "optional" never runs. Keep instructions flat — reserve conditions for skill/resource triggers and two-sided checkable rules, and check that any flattened rule is safe when it always fires.
- **Use leading words.** Recruit concepts the model already holds ("adversarial", "throwaway", "regression", "proof of concept") instead of explaining a mode in three sentences; repeat the word, not the explanation.
- **Say who owns the work.** State ownership where you want restructuring and refactoring; omit it where minimal change is wanted. Offer subagents where they add clear value, and say what each adds. Require a spawn only for independent review or a capability the caller lacks: a mandate to delegate work the caller could do costs more, and the lead often repeats the work.
- **Encode lessons in structure first.** Prefer a deny permission, frontmatter field, script, or failing check over a prompt rule; write a prompt line only when the lesson requires judgment.
- **Keep the core harness-agnostic.** Agent bodies and core skills state intent (what to delegate, pass, and satisfy), not CLI flags or tool names. Contain harness mechanics in one skill so the core survives a harness swap unchanged.
- **Verify proportionally.** Read the final diff and surrounding instructions for contradictions, broken pointers, and scope drift. Use real-task runs as behavioral evidence — name what to watch on the next run and distinguish observed behavior from unexercised rules. Dedicated experiments require user approval (`resources/evaluation.md`).

## Deeper Resources

- Writing an agent (role, boundary, description, cognitive mode): `resources/agent-level.md`.
- Writing a skill (its reader, primary vs. subagent naming, cascades, visibility, principle vs. method types, resources): `resources/skill-level.md`.
- Writing leads or multi-agent flow (handoffs, verification, loop control, model staffing): `resources/system-level.md`.
- Writing cross-repo or plugin skills that must yield to a repo's `AGENTS.md`: `resources/reusable-skills.md`.
- Writing code, design, or prompt reviewer prompts: `resources/reviewer-prompts.md`.
- Designing an approved behavioral experiment: `resources/evaluation.md`.
- Auditing prompts written for an older model, or after a model in an agent's list changes: `resources/model-fit.md`.
- Empirical evidence behind these principles, and where to search for newer evidence: `resources/research.md`.
