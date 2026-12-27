# Model Fit

Prompts collect rules written to fix an older model's failures. A current model follows
them literally, so a fix for a failure it no longer has now costs tokens or bends its
behavior. Audit for fit with the models in the agent's `models` list: find each standing
rule that no longer fits those models, the project, or the other files loaded with the
prompt. Making the prompt shorter is a side effect; a clean prompt gets no changes.

Before an audit that follows a model change, find out what shifted with that model:
its vendor guide says which old instructions the vendor recommends removing, and
independent measurements and practitioner reports test that claim (`research.md` says
where to find each). For a prompt that targets Claude, Anthropic's `claude-api` skill, where the harness has
it, carries the vendor's audit checklist (`shared/prompt-audit.md`) and per-model
migration notes — check its `shared/models.md` first, since the skill can lag a new
model release.

## What to Hunt

- **Pressure language.** CAPS, `MUST`/`NEVER`/`CRITICAL` with no reason beside them,
  "be thorough, don't stop early". Current models over-apply it; unscoped "never" rules
  and warnings relayed from other agents also feed overcaution (delaying or silently
  narrowing safe work on Fable 5.2 and Opus 5.6). Hedges on real requirements ("try to",
  "if possible") read as permission to skip them.
- **Reasoning scaffolds.** "Think step by step", "think harder" or "don't overthink",
  `<scratchpad>` or `<brainstorm>` tags, a required reasoning section in the output, and
  thinking-off shims (`disabled`, Sonnet 5.5's `between_tools`, pre-tool narration
  written for no-thinking). Adaptive thinking is always on across Opus 5.x and Sonnet
  5.6 and controlled by effort; requests to write out reasoning are refused.
- **Verification rituals.** "Double-check your work", re-running a lookup after each
  action, running the full test suite after every edit, a reviewer on every tool call.
  Current models check their own work (Opus 5.6 already tends to over-check). A check of
  the finished result, and alignment review where the work narrows
  (`system-level.md`), replace a check after every action.
- **Comparison by default.** "Develop several approaches and pick the best" on work
  with no open choice. It multiplies reasoning without better results. Ask for
  alternatives where a decision is actually open.
- **Mandated delegation and fixed teams.** "Always hand X to the specialist" for work the
  caller could do, one model split into role-prompted reviewers. Offer the subagent
  instead. Independent review comes from a fresh session or from execution evidence, not
  from role labels.
- **Choreography.** Numbered steps for judgment work, which fix a method the model would
  choose better itself. Progress notes every N tool calls, word caps, and "hold everything
  for the final report" were written against models that rambled; current models
  under-report when they are present. Anti-style and strict format rules ("sacrifice
  grammar" on Opus 5.6, "minimize Markdown" on Sonnet 5.6) also backfire on current
  models.
- **Fossils.** Workarounds tied to a retired model, phrasing relative to an old prompt
  ("now", "no longer", "instead of"), a budget or countdown shown to the model that is
  too small for the task, and paths, commands or flags that no longer exist.
- **Contradictions across files.** Two loaded files ruling differently on one point, with
  nothing saying which is current.

## What Stays

- Context only the author knows: audience, environment facts, quality bar, reasons.
- Exact steps for fragile operations, and prohibitions against a failure that still
  happens on the target model.
- Tool and command contracts, and trigger wording in descriptions.
- A deliberate closing recap of the few key constraints.
- Text a new model needs. Fitting a prompt to a model sometimes means adding guidance for
  that model's own failure modes — add it only after seeing the failure (for example,
  capping repeated test runs, guarding against unasked edits or task substitution, or
  telling Opus 5.6 to verify other agents' warnings instead of obeying them), rather than
  pasting vendor sample blocks into every standing prompt.

Removal is a hypothesis: name what to watch on the next real run (`/prompt-principles`,
Verify proportionally).
