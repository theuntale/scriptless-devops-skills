# Contributing

Thank you. This is a personal, best-effort project: no response time is promised.

## What fits
Skills that make an agent safer or more competent at DevOps, SRE, platform engineering or defensive security. See `docs/CATALOG.md` for the planned list and open an issue before writing a skill that is not in it.

## What does not fit
Scripts, installers, hooks, workflows, binaries, or anything that runs. Offensive security (exploits, malware, evasion, testing systems you do not own). Vendor marketing. Text copied from books, articles or other skill repos without a commercial-use licence.

## Quality bar (a skill must pass all)
1. **A stranger can follow it** with nothing else open.
2. **Read-only steps come first;** mutating steps are marked.
3. **Verify:** says what output proves it worked.
4. **Human gate** and stop conditions are explicit.
5. **Facts are dated and checkable:** `Checked: YYYY-MM`, official docs, `unverified` where not.
6. **No private names, no scripts, no source citations.**
7. **Short:** nothing the agent already knows; under 500 lines.

## Steps
1. Copy `docs/SKILL-TEMPLATE.md` to `plugins/<pack>/skills/<name>/SKILL.md`. The folder name equals `name` in the frontmatter (lowercase, hyphens).
2. Write it. Add the skill to the pack's row in `README.md` (only when it exists) and to the status in `docs/CATALOG.md`.
3. Run the review in `docs/AUTHORING.md` (blind judge, fresh-session test, terms and no-scripts check). Put the findings in the pull request.
4. Pull request title `docs(<skill>): ...`. Keep one skill per pull request.

Every `SKILL.md` keeps the `license` and `metadata.copyright` frontmatter lines from the template.

Contributions are submitted under Apache-2.0 (section 5 of the licence), the same as the repository. Every new Markdown file ends with the footer line used in the other files.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/scriptless-devops-skills</sub>
