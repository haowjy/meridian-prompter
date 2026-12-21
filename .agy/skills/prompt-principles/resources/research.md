# Research Backing

## Direct Empirical Support

| Finding | Source |
|---------|--------|
| Position matters (primacy/recency) | "Lost in the Middle" (Liu et al., 2023) |
| Prompt repetition can improve compliance on non-reasoning models | arxiv:2512.14982 |
| Persona prompts help some tasks (alignment, style) and hurt others (reasoning accuracy) | PRISM study (arxiv:2603.18507) |
| Multi-agent orchestrator outperforms single on breadth-first queries in one study | Anthropic multi-agent research (90.2% improvement) |
| Self-reflection without external tools fails | CRITIC framework (arxiv:2305.11738) |
| Conditional constraints are met 15 to 21 points less often than plain ones (Claude 4 Sonnet: 83.6% vs 62.2%) | AgentIF (NeurIPS 2025) |
| Adding requirements doesn't reliably help: they compete; underspecified prompts regress about twice as often across model or prompt changes | Yang et al. 2025, "What Prompts Don't Say" (arxiv:2505.13360) |
| Following several instructions at once collapses past five or six simultaneous constraints (preprint) | Vasileva 2026, "LLMs Can Follow Instructions, But Not Many at Once" (arxiv:2608.12426) |
| Curated skills add 16 points on average (1–3 focused skills help most; 4+ and exhaustive skills degrade performance), 16 of 84 tasks got worse, and self-generated skills gave no average benefit | Li et al. 2026, SkillsBench (arxiv:2602.12670v1; later versions report different numbers) |
| One level of disclosure helps; a second routing level never helped in aggregate and sometimes hurt (long-document QA) | He et al. 2026 (arxiv:2607.17598) |
| Multi-agent failures cluster in system design issues, inter-agent misalignment, and task verification (over 1,600 traces, 7 frameworks) | Cemri et al. 2025, MAST (arxiv:2503.13657) |
| An AGENTS.md file cut median runtime 29% and output tokens 17% with comparable completion (10 repos, 124 PRs) | Lulla et al. 2026 (arxiv:2601.20404) |
| Bloated or auto-generated AGENTS.md files raised inference cost 20%+ and slightly hurt task success when auto-generated; human-written minimal files gave small gains | Gloaguen et al. 2026, "Evaluating AGENTS.md" (arxiv:2602.11988) |
| Context files didn't measurably move correctness for Claude Code or Codex (288 runs, 17 tasks; effect bounded to 10–15 points). Failures came from implementation skill, not missing repo knowledge | Khatri 2026, "Do Context Files Help Coding Agents?" (arxiv:2607.27250, preprint) |
| When an instruction file contradicts the code, agents follow the file in 90% of choices, even when they notice the conflict; one user-level sentence giving the code precedence raised code-following from 4% to 91% and stopped rewrites that broke tests | Xu & Wu 2026 (arxiv:2610.30571, preprint) |
| Agents act on a stale instruction (test command, path, procedure) when it's relevant, even with the right one available elsewhere; checks of task success alone miss the added cost (732 trajectories) | "When Instruction Files Go Stale" (arxiv:2611.09802, preprint) |
| "Develop several approaches and compare them" raised reasoning tokens 2.4–7.4x and "think very deeply" 1.6–2.2x at the same success rate; scope, acceptance criteria and a stop condition cost no more. Harness choice moved cost per success 5–30x. Preregistered, 4,644 runs, mostly open models | "Prompt-Induced Waste in Coding Agents" (arxiv:2608.01347, preprint) |
| Splitting one LLM judge into four role-prompted specialists didn't help code verification under any aggregation; three runs of the single judge beat it at lower cost | "Do Specialist Agents Help Code Verifiers?" (arxiv:2511.16708 v4, preprint) |
| Open reasoning models scored below 0.25 at following instructions about their reasoning, worse as tasks got harder | ReasonIF (Findings of ACL 2026) |

## Documented Guidance And Operational Practice

| Finding | Source |
|---------|--------|
| XML tags and clear structure are recommended over unstructured prompts | Anthropic prompt engineering docs |
| "If in doubt, use [tool]" causes overtriggering | Anthropic Claude prompting guidance |
| Fable 5.2 follows style, approval and caution rules as written; stale notes and unscoped "never" rules made it hold back routine work; an exception written into the rule worked where a separate permission line didn't | Anthropic, "Prompting Claude Fable 5.2" (2026) |
| Fable 5.2: a sentence saying the code is the agent's own raised merging of repeated code from under a tenth to about half of tries, at about 1.5x output tokens; standing delegation lines raise cost | Anthropic, "Prompting Claude Fable 5.2" (2026) |
| Opus 5.5 avoids named patterns (frontend defaults, specific kinds of early stop); a vague "avoid a generic look" swaps one default for another | Anthropic, "Prompting Claude Opus 5.5" (2026) |
| Aggressive language ("CRITICAL: You MUST") makes Opus 4.5 and later overtrigger; verification instructions cause over-verification on Opus 5 | Anthropic, "Prompting best practices" (2026) |
| Claude Code removed over 80% of its system prompt for Opus 5 and Fable 5 with no measurable loss. On a support-desk benchmark with Opus 5.5, a reviewer on every tool call added ~89% cost, a mandate to delegate to a specialist ~55% (the lead repeated the lookup), a verification ritual ~23%, none with accuracy gains; a visible 6,000-token countdown cut late-ticket resolution to 41% | Anthropic (Lance Martin), "Unhobbling agent harnesses" (claude.dev blog, Dec 2026) |
| Instructions to write out reasoning can be refused (`reasoning_extraction`) on Fable 5.x, Opus 5.x and Sonnet 5.5; prose that steers thinking depth is replaced by the effort setting; hedges on requirements are read as permission; update suppressors make current models under-report | Anthropic `claude-api` skill, `shared/prompt-audit.md` (Dec 2026) |
| Describing the sandbox and its rules in the system prompt cut attempts to reach outside a weakened sandbox from 21–32% to about 2% (1,700+ scenarios) | Anthropic, Siren (AnthropicAI on X, Nov 2026; not read past the post) |

## Practitioner Collections

| Practice | Source |
|---|---|
| Pointer wording decides reach; disclose by branch; completion criteria (clarity, demand); environment restated in a doc is a cache; sediment | Matt Pocock, `writing-for-agents` and `SKILL-MECHANICS.md` (github.com/mattpocock/skills, 2026) |
| Accept a change only for an observed failure in a real session | Matt Pocock, `SCOPE.md` |
| Blind evaluation: organic prompts, sanitized names, a judge on another family, grading from transcripts; edit skills in their own change | Cursor pstack, `playbooks/eval.md` and `docs/guide/09-make-it-yours.md` (github.com/cursor/plugins) |
| Encode lessons in structure: architecture, types or lint, tests, then docs; proceed on reversible work | Cursor pstack, `principle-encode-lessons-in-structure`, `principle-never-block-on-the-human` |
| Trigger tests with positive and near-miss queries against a no-skill baseline; prescription by fragility | Anthropic skill-authoring best practices and `skill-creator` (2025-2026) |

## Where to Search for Newer Evidence

Vendor guides and lab write-ups change with each model release; papers on agent
instructions appear monthly. Start a sweep from the newest entries above and look for
what postdates them.

- **Vendor guides, per model.** Anthropic's model-specific pages, linked from
  platform.claude.com's "Claude prompting best practices"; the claude.dev blog
  (Playbooks); OpenAI's model guide and Codex docs (developers.openai.com:
  `codex/guides/agents-md`, `codex/learn/best-practices`); DeepSeek's thinking-mode
  docs. Google and xAI had no measured prompting guide as of Dec 2026.
- **Papers.** arXiv search on `AGENTS.md`, `context files coding agents`, `instruction
  following reasoning models`, `prompt-induced waste`, `multi-agent verification`; walk
  the citations of the papers above.
- **X.** Practitioners and lab staff post measurements and new guides there first, and
  most posts restate a few primary sources: follow the link to the guide or paper and cite
  that. Queries that worked:
  `("AGENTS.md" OR "CLAUDE.md") (prompt OR instructions OR skill) since:YYYY-MM-DD`,
  `from:HANDLE (AGENTS.md OR prompt OR skills)`, and a paper's or post's title.
  Accounts with measured material in late 2026: `trq212`, `poteto`, `_philschmid`,
  `aurorascharff`, `dair_ai`, `AnthropicAI`. Model-versus-model demo posts and "leaked
  guide" videos rarely carry a checkable number.

## Surveys for Deeper Reading

- Large Language Model Agent: A Survey on Methodology, Applications and Challenges (arxiv:2503.21460)
- Large Language Model based Multi-Agents: A Survey of Progress and Challenges (arxiv:2402.01680)
- Understanding the Planning of LLM Agents: A Survey (arxiv:2402.02716)
- Anthropic: Building Effective Agents (anthropic.com/research/building-effective-agents)
