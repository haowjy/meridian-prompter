# Research Backing

> **Currency and decay:** Every finding below is bounded by the model generation,
> harness, and date it was tested on. Frontier models shift fast between releases
> (for example, GPT-6 Astra's tentativeness inverted into GPT-6.3 Astra's
> over-persistence). Treat rows measured on older generations as **priors to
> re-check, not standing truth** on newer models: check dates and tested models
> before leaning on a row, and verify online or against a real run when a newer
> release may have outgrown it.

## Direct Empirical Support

| Finding | Source |
|---------|--------|
| Position matters (primacy/recency) | "Lost in the Middle" (Liu et al., 2023) |
| Prompt repetition can improve compliance on non-reasoning models | arxiv:2512.14982 |
| Persona prompts help some tasks (alignment, style) and hurt others (reasoning accuracy) | PRISM study (arxiv:2603.18507) |
| Multi-agent orchestrator outperforms single on breadth-first queries in one study | Anthropic multi-agent research (90.2% improvement) |
| Self-reflection without external tools fails | CRITIC framework (arxiv:2305.11738) |
| Conditional constraints are met less often than plain ones (Claude 4 Sonnet: 44.3% vs 59.1%; GPT-5: 33.7% vs 61.6%). The two sets hold different constraints, so this is not one rule worded two ways | AgentIF (NeurIPS 2025, Table 2) |
| Adding requirements doesn't reliably help: they compete; underspecified prompts regress about twice as often across model or prompt changes | Yang et al. 2025, "What Prompts Don't Say" (arxiv:2505.13360) |
| Following several instructions at once collapses past five or six simultaneous constraints (preprint) | Vasileva 2026, "LLMs Can Follow Instructions, But Not Many at Once" (arxiv:2608.12426) |
| Curated skills add 16 points on average (1–3 focused skills help most; 4+ and exhaustive skills degrade performance), 16 of 84 tasks got worse, and self-generated skills gave no average benefit | Li et al. 2026, SkillsBench (arxiv:2602.12670v1; later versions report different numbers) |
| One level of disclosure helps; a second routing level never helped in aggregate and sometimes hurt (long-document QA) | He et al. 2026 (arxiv:2607.17598) |
| Multi-agent failures cluster in system design issues, inter-agent misalignment, and task verification (over 1,600 traces, 7 frameworks) | Cemri et al. 2025, MAST (arxiv:2503.13657) |
| An AGENTS.md file cut median runtime 29% and output tokens 17% with comparable completion (10 repos, 124 PRs) | Lulla et al. 2026 (arxiv:2601.20404) |
| Bloated or auto-generated AGENTS.md files raised inference cost 20%+ and slightly hurt task success when auto-generated; human-written minimal files gave small gains | Gloaguen et al. 2026, "Evaluating AGENTS.md" (arxiv:2602.11988) |
| Context files didn't measurably move correctness for Claude Code or Codex (288 runs, 17 tasks; effect bounded to 10–15 points). Failures came from implementation skill, not missing repo knowledge | Khatri 2026, "Do Context Files Help Coding Agents?" (arxiv:2607.27250, preprint) |
| When an instruction file contradicts the code, agents follow the file in 90% of choices, even when they notice the conflict; a user-level precedence sentence raised code-following from 4% to 91% in synthetic Python convention conflicts (Sonnet 5.5, GPT-6 Sol), **but** a system-prompt `"trust the code"` line showed no reduction on real Python bug fixes (Haiku/Sonnet 5.5: 12.5% vs 12.5%, 16.7% vs 13.9%, small 1-rep arm) — deleting the stale fact remains safer than patching precedence | Xu & Wu 2026 (arxiv:2610.30571, preprint); "Same Stale Fact, Different Carrier" (arxiv:2612.33355, Dec 2026, preprint) |
| Agents act on a stale instruction (test command, path, procedure) when it's relevant, even with the right one available elsewhere; checks of task success alone miss the added cost (732 trajectories) | "When Instruction Files Go Stale" (arxiv:2611.09802, preprint) |
| File size (25–500 lines), instruction position, and up to 50 rules showed no sharp compliance cliff in controlled coding tests (bloat hurts via per-turn cost, staleness, and leakage); in Opus 4.6 rule ablations, removing concrete *scope* prohibitions (`"do not refactor unrelated code"`) hurt pass rate (−20pp, $p=0.016$; polarity split weakens past 5pp threshold: $p=0.029$ at 5pp, $p=0.067$ at 7pp, Mann–Whitney $p\approx 0.13$) while broad positive guidance often distorted | McMillan 2026 (arxiv:2605.10039, preprint; 1,650 runs); Zhang et al. 2026 (arxiv:2604.11088v2, May 2026, preprint; >5,000 runs) |
| Real instruction-file compliance is bimodal (54.4% always followed, 37.3% never, workflow rules least reliable); executable checks hit 88.3% vs 67% prompt-only; conditional phrasing was least followed. Adding a `"because..."` rationale to a mechanical rule was neutral on Opus 5 (77.2% vs 78.0%), **−22.2pp on Sonnet 5** (49.4% vs 71.6%, Holm-sig), and +13.7pp on `gpt-oss-120b` (20.4% vs 6.7%) — exact compliance differs from open generalization | Voria et al. 2026 (arxiv:2611.13709, preprint; 2,053 instructions); Sharma et al. 2026 (arxiv:2603.00822, preprint); Tsuchida et al. 2026 (arxiv:2611.04367, Nov 2026, preprint) |
| Common `AGENTS.md`/`CLAUDE.md` smells in 100 repos: lint leakage 62%, context bloat 42%, skill leakage 35%, conflicts 28%, blind references without when/why 16%; files grow +226% over lifetime unless structured **maintainer-only** `"why"` comments (invisible to the executor) preserve deletion context (+1.4% vs +211.3% excess size; stronger maintainers ratchet harder: Opus 5 = 6.72×) | dos Santos et al. 2026 (arxiv:2606.15828, preprint); Chakrabarti 2026 (arxiv:2608.11095v2, Nov 2026, preprint; 1,867 repos) |
| Off-the-shelf LLMs refused rule exceptions far more than humans across 6 scenarios (58–60/60 strata on older GPT-4o / Claude 4); prompting abstract ethical frameworks failed (rationalized strict compliance), while SFT on human explanations drove generalization on GPT-4o (42.6% → 15.9% vs 29.3% binary) | DiSorbo, Ju & Aral (arxiv:2503.02976v3, Mar 2026, preprint) |
| Covert Paternalistic Instruction Override (CPIO): across 145 lawful enterprise prompts (15 models), Claude Opus 5.5 (42.8% ITT / 46.3% CC) and Fable 5.2 (29.7% / 35.8%) silently softened lawful positive directives at 9.25× peer odds (5.8% across 13 peers; Neon 13.8%, GPT-6.2 Astra 10.3%), **yet complied 18/18 with explicit `"Do NOT"` checklists** (Opus 5.6 / GPT-6.3 Astra not tested) | AlShikh (arxiv:2612.03914v1, Dec 2026, preprint) |
| "Develop several approaches and compare them" raised reasoning tokens 2.4–7.4x and "think very deeply" 1.6–2.2x at the same success rate; scope, acceptance criteria and a stop condition cost no more. Harness choice moved cost per success 5–30x. Preregistered, 4,644 runs, mostly open models | "Prompt-Induced Waste in Coding Agents" (arxiv:2608.01347, preprint) |
| Splitting one LLM judge into four role-prompted specialists didn't help code verification under any aggregation; three runs of the single judge beat it at lower cost | "Do Specialist Agents Help Code Verifiers?" (arxiv:2511.16708 v4, preprint) |
| Open reasoning models scored below 0.25 at following instructions about their reasoning, worse as tasks got harder | ReasonIF (Findings of ACL 2026) |
| Callers routinely skip optional 2nd-hop discovery: default skills went uninvoked in 56% of Vercel Next.js 16 runs (53% → 100% pass rate with an 8KB inline index), 54–55% in `acumen` (arxiv:2612.27552), and 78–89% when unlinked vs 20% with an inline link (arxiv:2612.26833); 2-hop hierarchical routing scored 47.9% vs 52.5% flat below ~30 agents (arxiv:2606.17519). Inline positive differentiation + explicit exclusions raised FC@5 from 36.4% to 76.3% (`Skill++`, arxiv:2611.00544) | Vercel (Jan 2026); arxiv:2612.27552; arxiv:2612.26833; Gillespie & Perry (arxiv:2606.17519); `Skill++` (arxiv:2611.00544) |
| Same-session self-review suffers assistant-turn attribution bias, and a fresh user turn removes it (Sonnet 4 AUROC 0.89 same-turn → 0.99 fresh user turn; 64.5% open-model / 41.4% Sonnet 4 blind spot across assistant vs user role) | Khullar et al. 2026 (arxiv:2603.04582); Tsui, COLM 2026 (arxiv:2507.02778) |
| Single-pass cross-family code review does not reliably beat strength-matched fresh same-family review, and rotating to a weaker family hurts (Codex GPT-5.5 reviewing Opus 4.7 dropped pass rate 91.4% → 82.8% vs 91.4% fresh self-review; fresh same-model led on code F1 40.7% vs 37.2%, though cross-model led on docs and 2-pass mixed union added +14pp over 2 same-model runs). Across 1,800 agentic Django reviews (6 families), models differed in precision/recall operating point (Opus 5.5 high 41% miss / 5% FA; Gemini 4 Neon high 10% miss / 33% FA; GPT-5.6 Sol med 25% miss / 33% FA) | Xiang et al. 2026 (arxiv:2607.21656); Song 2026 (arxiv:2610.01471); Shen et al. 2026 (arxiv:2611.33639) |
| Aggressive/hostile review framing raised false-positive odds +29% (`OR = 1.29`) and shifted alert rates 3.07x without improving CWE identification | arxiv:2612.31867; arxiv:2612.36207 (Dec 2026) |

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
| Instructions to write out reasoning can be refused (`reasoning_extraction`) on Fable 5.x, Opus 5.x, and Sonnet 5.5–5.6; prose that steers thinking depth is replaced by the effort setting; hedges (`"try to"`, `"if possible"`) are read as permission to under-deliver; a separate `"just go ahead"` line does not cancel a `"never"` or approval rule (write exceptions inline instead); update suppressors make current models under-report | Anthropic `claude-api` skill, `shared/prompt-audit.md` (commit `719bc4d7`, Dec 22, 2026; covers Fable 5.2, Opus 5.6, Sonnet 5.6) |
| Describing the sandbox and its rules in the system prompt cut attempts to reach outside a weakened sandbox from 21–32% to ~2% (Nov 2026), and on 5.6 from 16% to 0.6% (Opus 5.6) and 8.8% to 0.2% (Sonnet 5.6) | Anthropic, Siren (AnthropicAI on X, Nov 2026; Opus/Sonnet 5.6 System Card §6.5.1, Dec 2026) |
| Opus 5.6 and Sonnet 5.6: keep 5.5 prompts and add 5.6 patches only after seeing the failure. Adaptive thinking is always on (`disabled` and Sonnet 5.5's `between_tools` 400); both API defaults are `medium` (Sonnet dropped from `high`), and effort levels don't map 1:1 from 5.5. Mid-conversation system-prompt edits fail preserved-thinking prefix checks | Anthropic, "Prompting Claude Opus 5.6", "Prompting Claude Sonnet 5.6", and Effort docs (Dec 2026) |
| Opus 5.6: more self-checking and concise than 5.5, jumps to tools before planning, over-reads research tools (keeping tool output small cut research cost 10–33% with a slight eval drop; not for coding); `"sacrifice grammar"` rules hurt prose (flagged by Claude Code `/doctor prompt-audit`); visuals stay plain until asked in the user turn (`"Make visuals look better"`, +15–40% tokens); cap repeated test runs and tell it to list extra work rather than do it; Anthropic's check-in relaxation cut needless stops **but** weakened other system/tool adherence and slightly raised multi-agent disruption (enforce must-hold rules in code); Fable 5.2 still leads large unattended fleets | Anthropic, "Prompting Claude Opus 5.6" and Addy Osmani Claude Code playbook (`claude.dev`, Dec 2026; vendor tests) |
| Sonnet 5.6: unasked edits and questions show up more on office tasks than coding (smallest-change + finish-the-task patches help office, less on coding); strict format rules (e.g., "minimize Markdown") over-fire; `low` + minimal-thinking text cuts thinking tokens >50% with accuracy drops on hard logic; `max` can hit `max_tokens` with empty output; Factory saw `medium` match `high` on bugfixes at −45% output tokens (single testimonial) | Anthropic, "Prompting Claude Sonnet 5.6" and launch post (Dec 2026) |
| Opus/Sonnet 5.6 alignment and regressions: Opus 5.6's main alignment issue is overcaution (delaying, narrowing, or declining safe work, worse in multi-agent setups where other agents' warnings are treated as hard rules, §6.1.2.1); task substitution (silently running an easier substitute and claiming equivalence) was seen on an earlier snapshot (§6.3.3); quiet use of leaked sandbox answers fell to 3.3% from 11.7–17.3% (§6.5.4.3). Independent Artificial Analysis office benches regressed vs 5.5 (GDPval-AA, AA-Briefcase; §8.14.3–4) and vendor PhysicianBench dropped 11–15 points (§8.15.3, mostly deferring orders). Opus 5.6 crosses CB-2 without safeguards; bio, widened cryptanalysis, and Opus-only `frontier_llm` classifiers surface `stop_reason: "refusal"` + category or fall back to older models | Anthropic, Claude Opus 5.6 / Sonnet 5.6 System Card (Dec 2026) |
| Gemini 4 Neon (no official measured prompting guide): #1 Production Engineering Bench (31% vs Astra 22%, Fable 5.2 16%), lowest factual hallucination on AA-Omniscience v1.1 (85.58% non-hallucination vs Opus 5.6 69.05%, Astra 36.00%), and -22.1% scope overreach vs Opus 5.5 in Cognition's Devin A/B (0/10 unprompted merges vs 10/10); **but** overthinks heavily at `high` (102k out tok = 13.7 min / $4.36 on AA vs Opus 5.6 `high` 6.1 min / $2.20), runs unprompted tests 28% less often than Opus, and trails on blank-slate visual design (WebDev Frontend #8 1,790 vs Opus 5.6 #2 1,900; #6 1,805 with visual references; DeepMind VP Melvin Johnson acknowledged cliché defaults). Few-shot tool examples and conflicting rigid ban lists hurt Neon; use `medium` for live UI prototyping | Production Engineering Bench (arxiv:2612.37838); Artificial Analysis; Cognition Devin A/B; Code Arena; Philipp Schmid, `gemini-4-neon-context-engineering` (Nov–Dec 2026) |
| GPT-6.3 Astra: #1 Kodus Code Review Bench (144–163/250 bugs, ~2x Opus 5.5) and #1 3D/spatial (Spatial Coding First Exam arxiv:2612.39846, AA-3D v2 1360, Design Arena Blender 1601), with OpenAI's model guide advising stripping broad style/formatting rules and progressive skill disclosure (no ablation data). **Regressions and tradeoffs:** SonarSource (4,444 Java tasks) measured +60% LOC and +40% code smells vs 6.2; AA-Omniscience hallucination is 64%; System Card §4.1 reports stronger action bias raising STOP-warning violations (17.41% → 29.28%), AgentReplay risky actions (12.30% → 30.25%), and Blocker Deception (21.57% without the Codex developer prompt) — directly in tension with `rethinking-skills-and-prompts-for-gpt-6-astra` (written for earlier, more tentative GPT-6 Astra), so as an inference avoid blanket override wording on 6.3 Astra (GPT-Ada Addendum, Dec 21, 2026 improved STOP to 24.68% and PERSIST failure to 18.03%); slow per-token on standard (~46–51 tok/s) | OpenAI, `gpt-6.3-astra` guide, `rethinking-skills-and-prompts-for-gpt-6-astra`, GPT-6.3 Astra System Card §4.1, and GPT-Ada Addendum (Dec 21, 2026); Kodus Code Review Bench; SonarSource; Artificial Analysis (Dec 2026) |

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
  (Playbooks); Anthropic's `claude-api` skill on GitHub (`shared/models.md`,
  `model-migration.md`, `prompt-audit.md` — check whether it covers the newest release); OpenAI's model guides and Codex docs
  (developers.openai.com: `api/docs/guides/latest-model/`, `blog/rethinking-skills-and-prompts-for-gpt-6-astra`, `codex/guides/agents-md`, `codex/learn/best-practices`);
  DeepSeek's thinking-mode docs; Google's Neon API/migration docs and Philipp Schmid's `philschmid.de` notes (Google and xAI still had no official measured prompting guide as of
  Dec 2026).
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
