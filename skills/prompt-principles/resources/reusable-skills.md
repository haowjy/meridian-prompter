# Reusable and Cross-Repo Skills

Skills shipped in a package or plugin run across repositories with different
risk tolerances, org sizes, and `AGENTS.md` rules.

- **Yield to the project first.** Open with a clear rule that the repo's
  `AGENTS.md`, design docs, and the user's prompt override the skill's
  defaults. This matters most on `metadata.type: principle` skills, where
  Meridian prints "Override other guidance when loaded" above the skill.
- **Separate universal craft from codebase posture.** Aggressive refactoring
  and deletion fit a greenfield or single-owner repo and break a shared
  legacy monorepo. Put maturity postures behind progressive-disclosure
  resources used only when `AGENTS.md` is silent, and state explicitly that
  an opened posture wins where it differs from the body's defaults.
- **Trigger depth by what the code touches, not by posture.** A security or
  concurrency resource should fire whenever the code touches untrusted input
  or shared state — even in a fast-moving repo — while project rules and
  stakes decide severity inside it.
- **Avoid unconditional finding rules in resources.** Lines like "if not
  validated, that's a finding" override repo exemptions once opened. State
  what to check, and explicitly skip checks the project rules out.
