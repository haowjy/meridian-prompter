# Mechanics Review

Run this after the prompt-quality pass. Start with the mechanical linter (`python3 scripts/lint_prompts.py <package-root>` from `/prompt-review`, plus `meridian mars check --root <package-root>`). Two `mars check` failures aren't the author's to fix in the PR: stale `plugin/` output where the release rebuilds it, and dependencies an offline sandbox can't fetch (report local checks and ask the caller to rerun with network access). Then check what static linting can't see:

Check resolved agents rather than raw frontmatter alone, including downstream packages whose agents load a changed skill. `meridian mars agents show` prints the last sync, not edits on a branch: the author syncs a scratch project pointing at the branch (and at each dependent package) and passes its path; without one, trace `load` chains through the source files and say so. Verify that:

- referenced subagents and skills exist;
- every skill named in an agent's body or loaded skills is reachable through its direct or cascaded `load`/`available` lists, and no skill with both `model-invocable: false` and `user-invocable: false` has zero inbound references from any agent or invocable skill;
- when a skill's `subagents:` cascades into an agent with `tools.agent: deny` (and without `capabilities.spawn: false` or `subagents: []`), confirm whether granting spawn permission was intended or an accidental leak;
- no `load` or `available` list or cascade gives a narrow or blind worker lead-only, blind-breaking, or out-of-role skills;
- a step that says which agents to spawn names every granted agent that fits it (a reviewer granted but missing from the review step never runs);
- no spawned or blind worker omits `mode:` (unset, a root launch makes it `primary`, adding spawning guidance and lead-only skill triggers);
- no launcher or doc tells a user to type a `user-invocable: false` command, and `*-skill` descriptions kept model-loadable by a launcher are narrowed to that agent or skills-only launcher so leads don't run them inline instead of spawning;
- loops that need subagents stop, or say what they can't do, on skills-only hosts instead of faking a blind pass inline;
- `tools` and `sandbox` allow the work the prompt asks for (web search, fetching, and cloning need network access) and deny what it forbids;
- model policies don't leave the agent unusable for someone with limited model access.
