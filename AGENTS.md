# meridian-prompter

Agents and skills for writing and improving LLM prompts: `prompt-dev` drafts agents and
skills with the user, `prompt-reviewer` and `prompt-tester` check them, and
`/prompt-principles` carries the principles they share. The evidence behind those
principles is in `skills/prompt-principles/resources/research.md`.

## Models

Model names (`opus`, `neon`) and their descriptions come from [meridian-base-models](https://github.com/haowjy/meridian-base-models),
through meridian-base. Add a model or change its description there (`../meridian-base-models/AGENTS.md`), never in a
`[models]` table here.

## Watching

- **Reusable skills and reviewer prompts (`/prompt-principles`, `/prompt-review`,
  `prompt-dev`).** On the next prompt-dev and prompt-reviewer runs editing
  cross-repo skills or reviewer prompts: `prompt-dev` opens
  `resources/reusable-skills.md`, `resources/reviewer-prompts.md`, and
  `resources/system-level.md` when their triggers fire; `prompt-reviewer` catches
  rules in reusable skills (especially `type: principle`) that would override a
  repo's `AGENTS.md` and flags bloated `skills.load` lists on agent profiles.
- **Model fit and research (`resources/model-fit.md`, `web-researcher`).** On the
  next `prompt-dev` run that changes an agent's models, and the next `prompt-reviewer`
  pass:
  - `prompt-dev` sends behavior claims that `research.md` doesn't settle to
    `web-researcher` with `research.md` in the brief, and doesn't send ones it does settle;
  - the researcher searches past the vendor's own guide and labels claims that rest on
    one vendor or one person;
  - the reviewer flags dated patterns, but not alignment reviews where work narrows,
    required independent review, or comparing real alternatives (`/architecture`,
    `design-lead`).
- **`prompt-dev` defaulting to `neon` (`agents/prompt-dev.md`).** On the next
  `prompt-dev` runs: `neon` pushes back on weak structure, deletes rather than
  adds, and keeps `/llm-writing` voice in what it drafts, while `prompt-reviewer`,
  also on `neon`, still catches its mistakes. Watch for literal over-structuring or
  flatter prose compared with `opus`.
