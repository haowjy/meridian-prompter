# meridian-prompter

Agents and skills for writing and improving LLM prompts: `prompt-dev` drafts agents and
skills with the user, `prompt-reviewer`, `agent-sim`, and `prompt-tester` check them, and
`/prompt-principles` carries the principles they share. The evidence behind those
principles is in `skills/prompt-principles/resources/research.md`.

## Models

Model names (`opus`, `neon`) and their descriptions come from [meridian-base-models](https://github.com/haowjy/meridian-base-models),
through meridian-base. Add a model or change its description there (`../meridian-base-models/AGENTS.md`), never in a
`[models]` table here.

## Watching

- **Separate principles, methods, and references (`skills/prompt-principles/SKILL.md`, `resources/skill-level.md`):** On the next `prompt-dev` and `prompt-reviewer` runs: timeless first-principles stay in `metadata.type: principle`, active working procedures and ad-hoc LLM scaffolds in `metadata.type: method`, and passive lookup knowledge (craft vocabulary, formats, tool manuals) in `metadata.type: reference`. Watch for `prompt-reviewer` over-splitting stable skills or mislabeling durable craft references as methods.
- **Delete-first failure fixes (`agents/prompt-dev.md`, `skills/prompt-principles/SKILL.md`, `skills/prompt-review/SKILL.md`, 30 Dec 2026).** On the next run that diagnoses a real failure: `prompt-dev` names the line that invited it, or says there was none, and adds nothing after a deletion that fixes the cause; `prompt-reviewer` proposes no carve-outs. Watch for sound lines blamed and deleted, and for abstract reasons replacing concrete boundaries.

- **Skill cascades and two-mode naming (`skill-level.md`, `/prompt-review`, 29 Dec 2026).** On the next runs: `prompt-reviewer` checks agents resolved from the branch, not an old sync; it treats `subagents:` on a skill as a grant to confirm rather than an automatic defect; `/agent-sim` and `/prompt-reviewer` work in a fresh chat without subagents. Watch for it flagging primary leads that have no skill of their own, or library skills used only by other packages.

- **Evidence verification and PR-branch mechanics (`skills/prompt-review`, `resources/mechanics.md`):** On the next `prompt-reviewer` run for a prompt PR: opens every cited session and reports each as supports, doesn't support, or couldn't open (rather than accepting a summary), checks that before-and-after examples label which parts are real runs, and does not ask PR authors to commit `plugin/` when the release rebuilds it.
- **Reviewer brief evidence, pre-push leak checks, and example sourcing (`agents/prompt-dev.md`, `agents/prompt-reviewer.md`, `skills/prompt-reviewer`):** On the next `prompt-dev` run opening a prompt PR: passes the sessions that led to the change (ID and turn) in the reviewer brief, runs the PR and leak checks named in the package's `AGENTS.md` files before pushing, and labels which parts of before-and-after examples are real runs.
- **Delete-first review, semantic-jump walkthroughs, and `agent-sim` (`skills/prompt-review`, `agents/agent-sim.md`, `skills/agent-sim`, `skills/agent-sim-skill`).** On the next `prompt-reviewer` and `agent-sim` runs: `prompt-reviewer` reads the combined loaded prompt, flags patch accretion / blanket override clauses / easy ways out / weak pointer wording, and uses the blocking/important verdict scale cleanly; `agent-sim` opens the Turn-1 bundle on Codex as well as Claude, opens listed openable resources only at the jump point, labels blindness accurately, and surfaces Turn-1 jump misses and cross-file deadlocks without proposing rewrites.
- **Research currency & guardrail calibration (`skills/prompt-principles`, `resources/research.md`, `agents/prompt-dev.md`).** On the next `prompt-dev` runs: older-generation rows in `research.md` are treated as priors to re-check rather than settled truth, and hard constraints vs. soft defaults use inline exceptions rather than blanket flexibility clauses.
- **Hop-count and colocation checks (`/prompt-principles`, `/prompt-review`):** On the next `prompt-dev` and `prompt-reviewer` runs: flags important decision-time facts hidden behind optional 2nd-hop lookups or split across files, without bloating always-loaded bodies with variants or reference material.
- **Research-first verification on claims and recommendations (`agents/prompt-dev.md`):** On the next `prompt-dev` runs when asked about model behavior, tool/harness mechanics, or empirical prompting/domain-craft claims: checks `resources/research.md`, local research, and live web/benchmarks before stating confident conclusions (even in discussion, not only before file edits), labels anything unchecked as a guess, and skips web searches on routine `/prompt-principles` structure/wording calls.
- **Anti-rot rule & wider pre-draft research (`/prompt-principles`, `agents/prompt-dev.md`).** On the next `prompt-dev` runs: avoids snapshotting volatile external tool/harness paths or config keys into skills (keeps durable mechanisms and tells agents to check current docs), and researches external tool mechanics or empirical domain craft before drafting rather than relying on memory.
- **`prompt-dev` and `prompt-reviewer` defaulting to `neon` (`agents/prompt-dev.md`, `agents/prompt-reviewer.md`).** On the next runs: `neon` pushes back on weak structure, deletes rather than adds, and keeps `/llm-writing` voice in what it drafts, while `prompt-reviewer` on `neon` still catches its mistakes. Watch for literal over-structuring or flatter prose compared with `opus`.
