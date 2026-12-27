---
name: skill-name-in-lowercase-hyphens
description: "One sentence on what it does. Use when <triggers a model can match>. Not for <the nearest neighbours that have their own skill or are out of scope>."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Title

Checked: YYYY-MM. <Tools and versions this depends on, or "Tool-independent".>

## Purpose and boundaries
<Two or three lines: the outcome, and what is out of scope.>

## Inputs to ask for
<What the agent must know before starting: environment, target, constraints. Skip if none.>

## Steps
1. **<Read-only step first.>** <Exact thing to look at.>
2. ...
N. <Mutating step, marked, after a dry-run or plan, never chained with `;`.>

## Verify
<The output or signal that proves it worked. Quote-able evidence.>

## Failure modes
<Three to five ways this goes wrong in practice, one line each.>

## Human gate
<Exactly what needs the human's explicit yes. For defensive security skills: own assets, with authorization.>

## Ask your AI
"<A prompt the user can paste so that their AI writes the script, config or document, with required properties: dry-run, idempotent, no secrets in arguments, rollback. Ends with 'Do not run it.' when code is produced.>"

<!-- Optional: `Further reading` with links to official tool documentation only. -->

<!-- When you copy this template into a SKILL.md, delete the footer line below: SKILL.md files carry none. -->

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/scriptless-devops-skills</sub>
