# meridian-prompter

Agents and skills for writing and improving LLM prompts: `prompt-dev` drafts agents and
skills with the user, `prompt-reviewer` and `prompt-tester` check them, and
`/prompt-principles` carries the principles they share. The evidence behind those
principles is in `skills/prompt-principles/resources/research.md`.

## Watching

- `cross-family: lab` on prompt-reviewer: spawned by an Opus lead it should run on neon. Check the model on the first real spawn row after Meridian 0.35.0 ships.

- **Reusable skills and reviewer prompts (`/prompt-principles`, `/prompt-review`,
  `prompt-dev`).** On the next prompt-dev and prompt-reviewer runs editing
  cross-repo skills or reviewer prompts: `prompt-dev` opens
  `resources/reusable-skills.md`, `resources/reviewer-prompts.md`, and
  `resources/system-level.md` when their triggers fire; `prompt-reviewer` catches
  rules in reusable skills (especially `type: principle`) that would override a
  repo's `AGENTS.md` and flags bloated `skills.load` lists on agent profiles.
