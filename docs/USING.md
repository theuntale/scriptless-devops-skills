# Using these skills in your project

## Claude Code, plugins
```
/plugin marketplace add theuntale/scriptless-devops-skills
/plugin install <pack>@scriptless-devops-skills
```
Packs: `core-craft`, `agent-safety`, `delivery`, `infra`, `reliability`, `security`, `cyber-defense`. A plugin loads all skills of its pack. The manifests are data: open `.claude-plugin/marketplace.json` and read it before you add the marketplace.

### Pin a version
Releases are git tags. To stay on one release, add the marketplace at its tag: `/plugin marketplace add theuntale/scriptless-devops-skills#v1.0.1`. Each plugin carries its release in `plugin.json` (`version`); a new copy reaches you only when that string changes, and you update with `/plugin marketplace update scriptless-devops-skills` or `claude plugin update <pack>@scriptless-devops-skills`. Checked: 2026-12 against the official Claude Code docs, "Host and maintain a marketplace". See [CHANGELOG.md](../CHANGELOG.md).

## Sharing across projects and tools
See [SHARING.md](SHARING.md): a table of ways (marketplace, synced copies, submodule, shared folder, organisation settings, `AGENTS.md` index) and the skills folders of Claude Code, Codex, Copilot, Gemini CLI and Windsurf.

## Any agent, copy
1. Copy the skill folders you want from `plugins/<pack>/skills/` into your project's skills folder (`.claude/skills/` for Claude Code, `.agents/skills/` for several others, see [SHARING.md](SHARING.md)). Start with `agent-change-safety`, `safe-scripting` and `verification-before-completion`.
2. Paste `CLAUDE.snippet.md` into your `CLAUDE.md`.
3. Optional: copy `.claude/agents/explore.md` (cheap read-only search) and `judge.md` (blind reviewer; use it once per task at acceptance).
4. Commit the copies. Update by re-copying. Skills carry `Checked: YYYY-MM`; treat anything older than six months as a hint and verify against official docs.

## Cost
At session start an agent loads only each skill's name and description; the body loads when the skill is used. Many skills still add up, so install the packs you need.

## Safety
Nothing here runs by itself. When a skill says "Ask your AI", read what it produces with the `safe-scripting` checklist before you run it, on a scratch copy first. Read [SAFETY.md](SAFETY.md) once.

## Terms

- **R0-R3**: risk class of a change: read-only; reversible locally; reversible with effort; irreversible or external. See `agent-change-safety`.
- **SAST / SCA / DAST**: testing the source code / the dependencies / the running application.
- **SBOM**: list of the components inside a build. **OIDC**: short-lived sign-in tokens used instead of stored keys.
- **SLI / SLO**: a measured reliability signal / its target. **RPO / RTO**: how much data / how much time you can afford to lose.
- **MCP**: Model Context Protocol, the way an agent connects to external tools.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/scriptless-devops-skills</sub>
