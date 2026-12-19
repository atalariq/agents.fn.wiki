# agents.fn

Portable agent configuration: shared working rules, harness settings, skills, and the pinned package set the workflow uses. Pi is the primary harness; OpenCode, Codex, and Claude Code remain available.

## Start here

- [Install](Install): Nix and non-Nix installs, plus how each harness gets the skills.
- [Skills](Skills): all 39 skills by group, with when to use each.
- [Scenarios](Scenarios): everyday tasks, the skill chain that covers them, and a first prompt.

## Canonical docs in the repository

- [README](https://github.com/atalariq/agents.fn/blob/main/README.md): what this repository is and how to install it.
- [How to choose a path](https://github.com/atalariq/agents.fn/blob/main/docs/how-to.md): the workflow tables and the loop.
- [Scenarios](https://github.com/atalariq/agents.fn/blob/main/docs/scenarios.md): the source of the Scenarios wiki page.
- [Reference](https://github.com/atalariq/agents.fn/blob/main/docs/reference.md): skill groups, model routing, where things live.
- [Pi loadout](https://github.com/atalariq/agents.fn/blob/main/docs/pi-loadout.md): extensions, roles, and caching.
- [Contributing](https://github.com/atalariq/agents.fn/blob/main/CONTRIBUTING.md) and `AGENTS.md`: workflow and rules for changes.
- License: [MIT](https://github.com/atalariq/agents.fn/blob/main/LICENSE).

## The loop

Decide, plan, build, prove, deliver. A small clear change goes straight to `implement`, then `verify`, then `review-diff`. A branching request goes through `grilling` before `writing-plans`, and a confirmed decision goes to `writing-plans` only when a plan is requested.
