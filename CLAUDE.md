# CLAUDE.md: working on this repository

Docs-only repository of agent skills for DevOps, SRE, platform and defensive security. Read `README.md`, `CONTRIBUTING.md` and `docs/AUTHORING.md` first.

## Hard rules
- Markdown only, plus `LICENSE`, `NOTICE.md`, `CITATION.cff` and the two plugin-manifest kinds (`.claude-plugin/marketplace.json`, `plugins/*/.claude-plugin/plugin.json`), which only list files. Never add scripts, workflows, hooks, binaries, installers, `curl | sh`, or any JSON/YAML that executes or downloads. If a skill needs code, write a prompt that asks the reader's AI to produce it, with stated safety properties.
- No private names: no project, repo, host, person, email, path or channel of any maintainer. Use `example-app`, `staging`, `team-a`.
- No book, article, talk or author names; no "based on" or "learned from" lines. Tools, standards and official docs are fine. Third-party text only with a commercial-use licence, recorded in `NOTICE.md`; the default is zero.
- Every tool-specific claim carries `Checked: YYYY-MM` and is verified in official documentation; unverified claims are removed or marked `unverified`.
- `SKILL.md` under 500 lines; long detail in `references/*.md` (Markdown). The description says what it does, "Use when ..." and "Not for ...".
- Mutating commands are marked, come after the read-only check, and are never chained with `;`.
- Every `SKILL.md` frontmatter has `license: Apache-2.0` and `metadata.copyright` with the repo link (copy from `docs/SKILL-TEMPLATE.md`). Per-file and per-skill lines say `TheUntale`, short and uniform. The author's real name appears only in `NOTICE.md`, `CITATION.cff` and one "Created by" line in `README.md`. No email address anywhere; commit author and committer stay noreply.
- Every Markdown file except `SKILL.md` ends with the footer line `<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/scriptless-devops-skills</sub>`. Credit is always visible; never add hidden marks, watermarks or invisible characters.
- Defensive only: no exploit code, malware, evasion, or steps for attacking systems the user does not own. Assessment steps say "own assets, with authorization".
- A skill listed in `README.md` or a plugin manifest must exist. Update `docs/CATALOG.md` status in the same change.

## Flow
One skill per change. Draft from `docs/SKILL-TEMPLATE.md`, then: (1) blind `judge` pass against the rubric in `docs/AUTHORING.md`; (2) fresh-session test on a toy scenario; (3) the private-terms and no-scripts review listed in `docs/AUTHORING.md`, done by reading. Commit as `docs(<skill>): ...`.

Git: commit straight to `main`, small commits, rebase, never force-push. Author and committer must be a noreply address; check `git log -1 --format='%ae %ce'` before every push. Do not merge pull requests through the GitHub web interface (it uses the account's personal email); push noreply commits instead.

## Agents
`explore` (Haiku, read-only) and `judge` (Sonnet, blind, one call per thread). Writing is done in the main session on Sonnet. Subagents never commit or push. No new agent without the maintainer's approval.

## Language
Skills and docs in English. Reply to the maintainer in their language.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/scriptless-devops-skills</sub>
