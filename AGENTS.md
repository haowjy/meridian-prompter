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

- **Anti-rot rule & wider pre-draft research (`/prompt-principles`, `agents/prompt-dev.md`).** On the next `prompt-dev` runs: avoids snapshotting volatile external tool/harness paths or config keys into skills (keeps durable mechanisms and tells agents to check current docs), and researches external tool mechanics or empirical domain craft before drafting rather than relying on memory.
- **`prompt-dev` and `prompt-reviewer` defaulting to `neon` (`agents/prompt-dev.md`, `agents/prompt-reviewer.md`).** On the next runs: `neon` pushes back on weak structure, deletes rather than adds, and keeps `/llm-writing` voice in what it drafts, while `prompt-reviewer` on `neon` still catches its mistakes. Watch for literal over-structuring or flatter prose compared with `opus`.
