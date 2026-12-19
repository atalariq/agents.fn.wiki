# Install

Two paths: the Nix flake, or the portable archive without Nix. Both are described in the [README](https://github.com/atalariq/agents.fn/blob/main/README.md).

## Nix

```sh
nix run github:atalariq/agents.fn#pi -- --version
nix run github:atalariq/agents.fn#opencode -- --version
nix run github:atalariq/agents.fn#aven -- --version
```

`nix run .#pi` starts Pi 1.10.0 with a standalone profile seeded from the packaged defaults. Auth, sessions, MCP auth, project trust, and plugin caches are runtime data and are never copied.

## Without Nix

```sh
./scripts/export-workflow.sh
mkdir -p ~/.pi/agent
tar -xzf dist/workflow.tar.gz -C "$HOME" --strip-components=1 workflow/pi
```

Review the defaults before copying; merge an existing settings file instead of overwriting it.

## Giving the skills to a harness

| Host | How it gets the skills |
| --- | --- |
| Pi, OpenCode, Codex, Cursor, and 70 more | `npx skills add atalariq/agents.fn` |
| Claude Code | `/plugin install atalariq-agent-skills --marketplace atalariq/agents.fn` |
| claude.ai, ChatGPT, Gemini Apps | upload one `dist/skills/<slug>.zip` per skill |

Build the single-skill archives with `python3 scripts/build-skill-bundles.py`; `dist/` stays out of Git. A single-skill ZIP only works where the skill does not rely on a sibling.

## Checks

```sh
python3 scripts/check-skills.py
./scripts/check-public.sh
just test
nix flake check --no-build --all-systems --quiet
```
