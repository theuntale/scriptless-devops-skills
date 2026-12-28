# Skills without scripts: safer habits for AI agents on infrastructure

An AI coding agent already knows what `terraform apply` does. On infrastructure work it more often fails by skipping the habits of a careful engineer: look first, say what will change, stop where a human should decide, and prove the result before saying "done".

`scriptless-devops-skills` is a set of 27 skills built around those habits. A skill is a `SKILL.md` file, a short instruction page that a coding agent loads when a task matches. This note explains the design and what is in the repository. It makes no performance claims: the repository contains instructions, not benchmarks.

## The problem with skill collections that ship code

Many skill collections include shell scripts, hooks and installers. To use them you run code you did not write, often with access to your credentials, your servers and your CI (automatic test runs). A skill is meant to make an agent safer, and asking for blind trust works against that.

This repository takes the opposite position. Everything is Markdown (plain text pages), plus small JSON manifests and a `CITATION.cff` file that only list files or credit the author. The repository holds nothing to execute, and installing a plugin only copies these text files. When a skill needs code, it tells the agent what a good script must do (dry-run by default, safe to run twice, no secrets in arguments, a rollback note) and tells you what to check before you run what the agent wrote. The code is generated for your stack, in your repository, and reviewed by you. You can verify the claim yourself: `git ls-files` lists only Markdown, `LICENSE` and manifests.

## Three ideas the skills repeat

**1. Read first, then plan.** A change starts with read-only inspection and a plan that fits on one screen: what changes, where, how far a mistake could spread, how to undo it, how it will be checked. The skill `agent-change-safety` sorts every change into a risk class from R0 (read-only) to R3 (irreversible or external) and says what each class requires. When unsure between two classes, take the higher.

**2. A human decides where it matters.** Production or shared infrastructure, deleting data, secrets, money, public publishing, access rules, disabling a check, force-push (overwriting shared history): the agent proposes, shows the plan and waits for an explicit yes. A yes covers that plan, not the next one.

**3. Proof before "done".** The skill `verification-before-completion` asks the agent to run the check that proves the claim and quote the output before it says work is fixed, passing or deployed, and to say plainly what it did not verify.

## What is inside

Seven packs, each installable as one plugin:

| Pack | Skills |
|---|---|
| core-craft | verification-before-completion, systematic-debugging, documentation, review-checklist |
| agent-safety | agent-change-safety, safe-scripting, git-trunk-flow |
| delivery | ci-pipeline-design |
| infra | linux-triage, iac-terraform, containers-docker, kubernetes-ops |
| reliability | slo-error-budgets, observability, incident-response, postmortem-blameless, backup-restore-dr |
| security | devsecops-pipeline, threat-modeling, appsec-testing, secret-scanning-and-leaks, ci-cd-hardening, security-incident-response, agent-and-llm-security |
| cyber-defense | os-hardening, endpoint-and-account-security, phishing-and-takeover-defense |

Security content is defensive and for assets you own. There are no exploit, malware or offensive-testing skills, on purpose.

Tool-specific claims carry a `Checked: YYYY-MM` date and point to official documentation. Anything not verified says `unverified`. Treat a date older than six months as a hint, not a fact.

## An example of the difference

You tell the agent: "The deploy job is red, fix it and get it out."

An agent without these habits may edit the workflow, re-run it until it turns green, and push the fix to the main branch without running the checks. With the skills loaded, the intended behaviour is different:
- read the log tail,
- list likely causes in order, each with a read-only check,
- fix the cause instead of disabling the failing step,
- classify the production deploy as R2,
- show the plan and the rollback, and wait for your yes.

This is the behaviour the instructions ask for. How closely a given model follows them depends on the model and the task, so test on your own work.

## Try it safely

1. Install one pack, for example `core-craft`, with local scope in a repository you know (`claude plugin install core-craft@scriptless-devops-skills --scope local`); without it the plugin is active in every project of your user account.
2. Ask the agent to use skills that only read: `systematic-debugging` on a known failing test, `review-checklist` on a recent merged change, `linux-triage` on a non-production host.
3. Read what it did. Remove the pack if it does not help.

Step by step instructions, including removal, are in the [README](../../README.md).

## Limits

- The skills are instructions. A model can ignore them, and nothing here enforces them. Real enforcement (branch protection, permissions, approvals) belongs in your platform.
- Each installed skill adds a short description to every session. Install only the packs you use.
- Best fit: one person or a small team where agents do the work and a human decides. Poor fit: large organisations with review boards and compliance regimes.
- Personal project, best effort, Apache-2.0, not affiliated with any employer.

Repository: https://github.com/theuntale/scriptless-devops-skills

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/scriptless-devops-skills</sub>
