# Authoring a skill

Start from [SKILL-TEMPLATE.md](SKILL-TEMPLATE.md). Rules that apply to every skill are in [CONTRIBUTING.md](../CONTRIBUTING.md) and `CLAUDE.md`.

## Writing guidance
- The description decides whether the skill loads. Say what it does, `Use when ...`, `Not for ...`. Name the neighbouring skill in "Not for" when there is one.
- Write the description in plain words: no MUST, ALWAYS or NEVER in capitals, which makes loading erratic. Give one default path and one fallback, not a menu.
- Write what an agent would otherwise get wrong or skip: gates, order, evidence, failure modes. Leave out what any capable agent already knows.
- Commands appear as short illustrative lines. Mark mutating ones, put them after the read-only check, never chain with `;`. If a task needs a real script, write the "Ask your AI" prompt with its required properties.
- Tool claims come from official docs, dated `Checked: YYYY-MM`. Cannot verify: write `unverified` or drop it.
- Examples use neutral names (`example-app`, `staging`, `team-a`, `example.com`).
- Security skills: own assets, with authorization; mitigation and detection, never exploitation.

## Review before merging
1. **Blind judge.** Give the `judge` agent only the SKILL.md and the rubric below. Do not give it the diff, your intent or your opinion. Fix what scores below 2.
2. **Fresh-session test.** In a new session with only this skill loaded, give a toy scenario and ask the agent to follow the skill. Note where it got stuck or guessed. Also give one unrelated prompt and check that the skill stays unloaded. Fix the skill.
3. **Terms and scripts check** (done by an AI reading, nothing shipped):
   - the file list shows no file other than `.md`, `LICENSE`, `CITATION.cff` and the two manifest kinds;
   - every Markdown file has the credit: footer line for non-skill files, `license` and `metadata.copyright` frontmatter for `SKILL.md`; no hidden marks; the author's name appears only in NOTICE.md, CITATION.cff and the README line; no email;
   - search the tree for personal names, email addresses, local paths, internal host or repo names, `curl` next to `sh`, "based on", "according to", and any book or author name;
   - every `Checked:` date is within six months, otherwise it goes on the refresh list;
   - name in frontmatter equals the folder name; manifests list only existing skills.

## Judge rubric (score 0-3 each)
1. A stranger can follow it with nothing else.
2. Read-only steps come before mutating ones.
3. A verify step proves success with evidence.
4. Stop conditions and the human gate are explicit.
5. Tool claims are dated and checkable in official docs.
6. No scripts, private names or source citations.
7. Short: nothing the agent already knows.

## Maintenance
Tool facts decay. A quarterly pass re-verifies one group of skills at a time against official documentation and updates `Checked:`.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/scriptless-devops-skills</sub>
