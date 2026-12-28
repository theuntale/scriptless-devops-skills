---
name: iac-terraform
description: "Change infrastructure with Terraform or OpenTofu safely: remote state with locking, reading a plan before apply, saved plans, drift checks, imports, modules, workspaces versus separate states. Use when writing, reviewing, planning or applying Terraform or OpenTofu. Not for cloud service design or for Kubernetes manifests."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Infrastructure as code with Terraform / OpenTofu

Checked: 2026-12. Terraform CLI docs (`force-unlock` command page: takes a LOCK_ID, `-force` skips the confirmation, does not modify infrastructure; `plan` command page: `-out`, `-detailed-exitcode`, `-refresh-only`, `-target`, `-lock-timeout`; refactoring page: `moved` blocks with `from` and `to` on separate lines); OpenTofu keeps the same workflow with the `tofu` command: check its docs for any difference in a version you use.

## Purpose and boundaries
Make every infrastructure change reviewable, repeatable and reversible. Out of scope: designing the cloud architecture, provider-specific resource tuning.

## Inputs to ask for
Which environment (staging or production), where state lives and who else can run it, tool and provider versions, how changes are approved, what is destroyed if this goes wrong.

## Steps
1. **Read first.** `terraform version`, `terraform init` (mutating-light: downloads providers and configures the backend; check the backend first), then `terraform validate` and `terraform fmt -check`. Confirm the backend and the workspace or state path: running against the wrong state is the most common disaster.
2. **State must be remote, locked and private.** Remote backend with locking, access limited, versioning on so you can recover. State holds secrets in cleartext: never commit it. Never use `-lock=false` unless you have proven nobody else is running; prefer `-lock-timeout` to wait. A stuck lock after a lost CI runner: before `terraform force-unlock LOCK_ID` confirm the lock's owner run is really gone, find out whether the interrupted provider operation finished, failed or still runs, then unlock and make a fresh plan (never reuse the old saved plan). Unlocking does not change infrastructure or repair state; it only removes the lock, and unlocking under a live writer allows two writers.
3. **Plan, save it, read it.** `terraform plan -out=tfplan` (changes no infrastructure, but writes a local file). The saved plan contains values including secrets: treat the file as sensitive, do not attach it to tickets. Read every line with `-/+` (replace) and `destroy` first: replacement of a database, volume, load balancer or DNS record is a data or outage risk. For automation, `-detailed-exitcode` returns 0 no changes, 1 error, 2 changes present.
4. **Check drift separately.** `terraform plan -refresh-only` shows differences between state and reality without proposing config changes. Decide per difference: update config to match, or let Terraform revert it.
5. **Import existing resources deliberately.** Write the resource block, then import it (`terraform import`, or an `import` block applied through a plan; mutating: it writes to state, so get a yes and back up the state first), then plan: the goal is a plan with no changes. An import that shows a planned change means the config does not match reality yet.
6. **Structure.** One state per environment and per blast radius (network, data, apps), not one giant state. Prefer separate states or directories over workspaces for production versus staging: a workspace switch is one forgotten command from the wrong environment. Modules: version-pinned, small interfaces, no provider configuration inside shared modules.
7. **Pin versions.** Required Terraform and provider versions in config; commit the dependency lock file.
8. **Mutating: apply only the saved plan.** `terraform apply tfplan` (mutating). Apply one reviewed plan, not a fresh plan generated at apply time, so what was reviewed is what runs.
9. **Never edit state by hand** except through `terraform state` subcommands, after a backup copy, and with the human's yes.

Stop if the backend or workspace is not the one the human named, or the plan cannot be read in full.

## Verify
`terraform plan` right after the apply reports no changes; the cloud console or CLI shows the expected resource; the state file version in the backend increased and the lock is released.

## Failure modes
- Stale saved plan applied after the state changed: Terraform rejects it; re-plan, do not force.
- A rename in config is read as destroy and create: use a `moved` block (kept in the code):
  ```hcl
  moved {
    from = aws_s3_bucket.old
    to   = aws_s3_bucket.new
  }
  ```
  or a state move (backup the state first), then plan again and expect zero destroys.
- Secrets in variables end up in state and plan output.
- Provider upgrade changes behaviour silently: read the plan after every version bump.
- `-target` used routinely hides dependency problems; use it only for recovery and say so.

## Human gate
On production and on any shared environment (staging included) a human reads and approves each saved plan before its apply: one yes covers one plan. Only in your own scratch environment may the agent apply without asking, and only a plan that creates or updates stateless resources. Anything that destroys or replaces data needs its own yes everywhere. Extra yes for: any destroy or replace of stateful resources, `terraform destroy`, state surgery, import into production, removing a lock, changing the backend.

## Ask your AI
"Summarise this plan output: list every create, update, replace and destroy, flag anything stateful or irreversible, and tell me what it would break if applied. Do not run apply or destroy; give me the commands to review, and mark each as read-only or mutating."
