# Mechanics Review

Run this after the prompt-quality pass. Start with the mechanical linter (`python3 scripts/lint_prompts.py <package-root>` from `/prompt-review`, plus `meridian mars check --root <package-root>`, which also checks configured `plugin/` output for staleness), then check what static linting can't see:

Check that referenced subagents and skills exist; that every skill named in an agent's body or loaded skills is reachable through its `load` or `available` list (Mars 0.51+ keeps `model-invocable: false` skills loadable wherever an agent lists them in `available`, while skills with `model-invocable: false` and no `available` or `load` listing stay user-invoked only); that `tools` and `sandbox` allow the work the prompt asks for (web search, fetching, and cloning need network access) and deny what it forbids; and that model policies don't leave the agent unusable for someone with limited model access.
