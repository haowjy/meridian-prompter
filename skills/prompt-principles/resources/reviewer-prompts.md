# Reviewer Prompts

Review prompts fail in two opposite ways: noisy quota-filling that blocks on
theoretical nits, or vague abstractions that miss real bugs.

- **Separate what to look for from what blocks.** Keep the search concrete
  and adversarial: name the failure shapes to hunt (broken user states,
  silent failures, bad structure, boundary bugs) so weaker models still catch
  them. Grade severity separately, against the goal and the project's own
  rules and stakes.
- **Break the "find bugs" quota trap.** Explicitly validate a clean pass
  ("If the code is good, say so, and earn that by looking"), and give
  low-value caveats a one-line parking spot ("Considered, not worth a line")
  so they don't inflate into findings.
- **Don't add escape clauses that demote real defects.** In a code reviewer's
  prompt, phrases like "and the fix is worth its complexity" or "likely, not
  merely possible" can demote real data-loss or auth bugs whose fix happens to
  be non-trivial. Let the project's rules and stakes exclude unneeded guards
  instead. A prompt reviewer does need that bar: a line added for a rare case
  costs every run.
