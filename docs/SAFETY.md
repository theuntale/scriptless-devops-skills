# Safety: what the agent must not do without you

Ask first and wait for an explicit yes: production or shared infrastructure changes; deleting or overwriting data; creating, reading or rotating secrets; spending money or raising quotas; publishing anything public; changing access rules; disabling a check or alert; force-pushing or rewriting history; installing software on your machine; running a downloaded script.

Safe without asking: reading files, configs and logs; running plan/diff/dry-run modes; writing drafts in the working tree; running the project's own checks; opening a branch.

Risk classes the agent should label every change with: **R0** read-only; **R1** reversible in the working tree or a branch; **R2** reversible with effort (config in a shared system, deploy with rollback); **R3** irreversible or external (data loss, money, public, secrets). R2 needs a plan and a rollback in the message, and your yes on any shared or production system (your own scratch environment excepted); R3 needs your yes first, every time.

Docs-only promise of this repo: nothing here runs. When a skill says "ask your AI", read the generated script with the safe-scripting checklist before running it, on a scratch copy first.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/scriptless-devops-skills</sub>
