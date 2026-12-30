# DevOps, SRE and security skills for AI agents, without scripts

**DevOps, SRE and security skills for AI agents. No scripts, nothing to trust blindly.**

Agent skills for CI/CD pipelines and GitHub Actions hardening, Kubernetes, Terraform and OpenTofu, Docker, Linux triage, incident response, SLOs, backups, threat modeling and secret leaks. Each is a `SKILL.md` file that Claude Code, or another coding agent that reads this format, loads when a task matches. It gives the agent the habits of a careful infrastructure engineer. Everything in this repository is Markdown, plus small manifests (JSON and `CITATION.cff`) that only list files or credit the author. **There is no script to run: the repository contains nothing executable.** Installing it as a plugin only copies these text files. You can read the whole repo in an evening, then decide.

> Created by [Anatolii Zhloba](https://github.com/theuntale) ([LinkedIn](https://www.linkedin.com/in/theuntale)). Personal project, best effort, Apache-2.0. Not affiliated with any employer. Defensive security only.

## Why no scripts

Skill repos that ship shell scripts, hooks and installers ask you to run code you did not write and may not read. Here, a skill tells your AI *what a good script must do* (dry-run by default, idempotent, no secrets in arguments, rollback note), and lists what you check before you run what it wrote. The code is generated for your stack, in your repo, and reviewed by you. Check it yourself: `git ls-files` lists only `.md`, `LICENSE`, `CITATION.cff` and `.json` manifests (the `.git/` folder holds sample hooks that git itself creates; `find` would list them).

## Try it on an existing repository (and remove it)

Nothing runs by itself, so trying it is low risk. A plugin installs for your user account and is active in every project you open, not only the current branch; to limit it to one repository, install with local scope (`claude plugin install core-craft@scriptless-devops-skills --scope local`, which keeps it in your own uncommitted settings for that repository), and remove it when you are done.

1. **Install one pack**, `core-craft` (four skills, all about method): `/plugin marketplace add theuntale/scriptless-devops-skills`, then `/plugin install core-craft@scriptless-devops-skills`. Before that, open `.claude-plugin/marketplace.json` and read it; it is a list of files.
2. **Try skills that only read.** Ask for `systematic-debugging` on a failing test you already know, `review-checklist` on a recent merged change, or (pack `infra`) `linux-triage` on a non-production host. These are diagnosis and review tasks, but a skill can still lead the agent to propose a fix, so start with a prompt like "diagnose only, change nothing, report findings" and keep your agent's permission mode on ask-before-edit.
3. **Then add `agent-safety`** if you want the risk classes and human gates before it touches CI or servers.
4. **Remove it:** in your shell run `claude plugin uninstall core-craft@scriptless-devops-skills` (in a session, `/plugin uninstall` opens the plugin panel, where you pick **Uninstall**), then `claude plugin marketplace remove scriptless-devops-skills` (or `/plugin marketplace remove scriptless-devops-skills` in a session). Removing the marketplace can also uninstall plugins installed from it. If you copied folders instead, delete the copies you made. Checked: 2026-12 against the official Claude Code plugin docs.

Background on the design: [`docs/articles/why-skills-without-scripts.md`](docs/articles/why-skills-without-scripts.md).

## What it changes: before and after

You tell the agent: *"The deploy job is red, fix it and get it out."*

| Without these skills | With them |
|---|---|
| Edits the workflow, re-runs until green, force-pushes a fix to main | Reads the log tail first, lists ranked hypotheses with read-only checks, finds the first real error |
| Disables the failing step "temporarily" | Never disables a check without your yes; fixes the cause and adds a guard |
| Says "fixed, should work now" | Quotes the passing run for the pushed commit and says what it did not verify |
| Applies the production deploy because you said "get it out" | Classifies the change R2, shows plan and rollback, waits for your explicit yes |

This table describes the intended behaviour, not a measured result: there are no benchmarks yet.

## Install in Claude Code

**Claude Code, as plugins** (each pack is one plugin):

```
/plugin marketplace add theuntale/scriptless-devops-skills
/plugin install core-craft@scriptless-devops-skills
/plugin install agent-safety@scriptless-devops-skills
```

**Any other agent (OpenAI Codex, GitHub Copilot, Gemini CLI, Windsurf, Cursor and others):** the skills are plain `SKILL.md` folders. Copy the ones you want from `plugins/<pack>/skills/` into your tool's skills folder (for example `.agents/skills/` in the project, or `.claude/skills/` for Claude Code). Tool-by-tool folders, plus a fallback for tools without skills support, are in [`docs/SHARING.md`](docs/SHARING.md). Every skill adds a short description to every session, so copy only what you will use.

**Sharing one set of skills across many projects, people or tools** (marketplace, synced copies by pull request, submodule, shared folder, organisation settings, an `AGENTS.md` index): see [`docs/SHARING.md`](docs/SHARING.md), which starts with a table to choose a way.

Then paste [`CLAUDE.snippet.md`](CLAUDE.snippet.md) into your own instruction file (`CLAUDE.md`, `AGENTS.md` or your tool's equivalent; ten rules for infrastructure work), and read [`docs/SAFETY.md`](docs/SAFETY.md) once. More: [`docs/USING.md`](docs/USING.md).

## Skills included

| Pack | Skill | Use it when |
|---|---|---|
| core-craft | [verification-before-completion](plugins/core-craft/skills/verification-before-completion/SKILL.md) | before any "done" |
| core-craft | [systematic-debugging](plugins/core-craft/skills/systematic-debugging/SKILL.md) | something fails and the cause is unknown |
| core-craft | [documentation](plugins/core-craft/skills/documentation/SKILL.md) | writing a README, how-to or runbook |
| core-craft | [review-checklist](plugins/core-craft/skills/review-checklist/SKILL.md) | reviewing a change or a repo |
| agent-safety | [agent-change-safety](plugins/agent-safety/skills/agent-change-safety/SKILL.md) | before changing servers, cloud, CI, access or data |
| agent-safety | [safe-scripting](plugins/agent-safety/skills/safe-scripting/SKILL.md) | an AI writes a script you will run |
| agent-safety | [git-trunk-flow](plugins/agent-safety/skills/git-trunk-flow/SKILL.md) | committing, pushing, red main |
| security | [devsecops-pipeline](plugins/security/skills/devsecops-pipeline/SKILL.md) | placing security checks in a pipeline, what blocks |
| security | [threat-modeling](plugins/security/skills/threat-modeling/SKILL.md) | before building or changing something sensitive |
| security | [appsec-testing](plugins/security/skills/appsec-testing/SKILL.md) | SAST, dependency scans, DAST, triage |
| security | [secret-scanning-and-leaks](plugins/security/skills/secret-scanning-and-leaks/SKILL.md) | detecting secrets, or a credential leaked |
| security | [ci-cd-hardening](plugins/security/skills/ci-cd-hardening/SKILL.md) | writing or auditing workflows and runners |
| security | [security-incident-response](plugins/security/skills/security-incident-response/SKILL.md) | a leak, compromised account, runner or dependency |
| security | [agent-and-llm-security](plugins/security/skills/agent-and-llm-security/SKILL.md) | giving an agent tools, MCP or untrusted input |
| cyber-defense | [os-hardening](plugins/cyber-defense/skills/os-hardening/SKILL.md) | baseline for a Linux or Windows machine you own |
| cyber-defense | [endpoint-and-account-security](plugins/cyber-defense/skills/endpoint-and-account-security/SKILL.md) | solo-operator laptop, accounts, MFA, backups |
| cyber-defense | [phishing-and-takeover-defense](plugins/cyber-defense/skills/phishing-and-takeover-defense/SKILL.md) | phishing, DMARC, a hijacked account or channel |
| delivery | [ci-pipeline-design](plugins/delivery/skills/ci-pipeline-design/SKILL.md) | creating, speeding up or hardening a CI pipeline |
| infra | [linux-triage](plugins/infra/skills/linux-triage/SKILL.md) | a Linux host is slow, full or a service will not start |
| infra | [iac-terraform](plugins/infra/skills/iac-terraform/SKILL.md) | planning or applying Terraform / OpenTofu |
| infra | [containers-docker](plugins/infra/skills/containers-docker/SKILL.md) | writing a Dockerfile or debugging a container |
| infra | [kubernetes-ops](plugins/infra/skills/kubernetes-ops/SKILL.md) | a pod is unhealthy or before changing a manifest |
| reliability | [slo-error-budgets](plugins/reliability/skills/slo-error-budgets/SKILL.md) | setting reliability targets and burn-rate alerts |
| reliability | [observability](plugins/reliability/skills/observability/SKILL.md) | instrumenting a service or reviewing a dashboard |
| reliability | [incident-response](plugins/reliability/skills/incident-response/SKILL.md) | something is down, red or degraded |
| reliability | [postmortem-blameless](plugins/reliability/skills/postmortem-blameless/SKILL.md) | writing the review after an incident |
| reliability | [backup-restore-dr](plugins/reliability/skills/backup-restore-dr/SKILL.md) | planning or testing backups and recovery |

Two read-only helper agents (Claude Code format, readable as prompts for any tool) in [`.claude/agents/`](.claude/agents): `explore` (cheap search) and `judge` (blind reviewer of a runbook or skill).

Further packs (platform and more skills) are planned and not part of this release. The plan and status per skill are in [`docs/CATALOG.md`](docs/CATALOG.md). The README lists only what exists.

## Principles

- Read-only first; every change has a rollback; a human gates anything irreversible, production-facing, billable or secret-bearing.
- Evidence before "done".
- Tool facts are dated (`Checked: YYYY-MM`) and point to official documentation; anything unverified says so.
- Vendor-neutral; AWS appears only as a worked example.
- Defensive security on assets you own. No exploit, malware or offensive-testing skills, on purpose.

## Who it fits

Good fit: one person or a very small team running several projects where agents do the work and the human decides. Poor fit: large organisations with review boards and compliance regimes; teams that need vendor-certification-level depth.

## Related repositories

[trunkline-harness](https://github.com/theuntale/trunkline-harness) describes a whole harness for working with coding agents (gate, task queue, CI rules, cost tracking) and ships its process skills. [trunkline-harness-inspector](https://github.com/theuntale/trunkline-harness-inspector) is a read-only review of an agent setup.

## Contributing

Read [`CONTRIBUTING.md`](CONTRIBUTING.md): the skill template, the quality bar and the review steps.

## Licence and credit

Apache-2.0, see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md). What reuse requires:

- **Using the skills yourself or in your company** (copying them into your own projects, running agents with them): no credit required. A link back is welcome.
- **Redistributing** them (publishing a fork, a copy, a bundle, a course or a product that contains these files): keep `LICENSE` and `NOTICE.md`, keep the `license` and `metadata.copyright` lines in each `SKILL.md`, and mark files you changed.
- **Cite:** `CITATION.cff` is provided.
- **The name:** the licence does not grant use of the `TheUntale` name or branding. A fork must not pose as the original or imply endorsement.
- **Not allowed:** presenting the work as yours or using the name `TheUntale` to endorse your product.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/scriptless-devops-skills</sub>
