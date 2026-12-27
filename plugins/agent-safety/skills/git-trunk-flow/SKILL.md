---
name: git-trunk-flow
description: "Keep git history safe and small with trunk-based flow: short branches or direct commits, small Conventional Commits, rebase, protected main, no force-push without a yes, revert first when main breaks. Use when committing, pushing, branching, resolving a red main or setting up branch rules. Not for release strategy design (canary, blue-green)."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/scriptless-devops-skills"
---

# Git trunk flow

Checked: 2026-12. Applies to Git on any host. Branch-protection menus differ by host: check its documentation.

## Defaults
- One main branch that is always releasable. Work lands in small steps, daily at least.
- Short-lived branches (hours to a day) or direct commits to main where your checks run on every push. Long branches hide conflicts and risk.
- One logical change per commit; a commit that you cannot describe in one line is two commits.
- Conventional Commits: `type(scope): summary` with types such as feat, fix, docs, refactor, test, ci, chore; imperative, under about 72 characters; the body says why.
- Linear history: rebase your work onto the latest main before pushing; no merge commits for your own work.

## Before every push (read-only first)
0. Commit your work in small commits first. On a rebase conflict: stop, report the files, do not guess a resolution.
1. `git status` and `git diff --stat`: only the files you meant, no secrets, no build output, no large binaries.
2. Run the project's checks locally and read the result.
3. `git fetch`, then rebase on the remote main and re-run the checks if anything came in.
4. Push. Then look at the pipeline for that commit once; do not poll in a loop.

## Never without a human yes
Force-push of any kind (including `--force-with-lease`; the one exception is rebasing your own unshared branch, and say so first), history rewrite of pushed commits, deleting a remote branch you did not create, changing branch protection, tagging a release, `git reset --hard` on a tree with uncommitted work.

## Red main
You broke it: **revert first**, fix afterwards on a branch. A revert is one command and restores everyone. Someone else broke it: report, do not pile commits on top. Never skip, quarantine or delete a failing test to get green; never push an empty commit to re-trigger a pipeline.

## Secrets in history
If a secret was committed, revoke and rotate it first, then clean history only with the human's yes. Removing the commit does not un-leak it.

## Verify
`git log --oneline -5` shows small, well-named commits; the pipeline for the pushed commit is green; `git status` is clean.

## Failure modes
Committing everything with `git add -A` (use explicit paths); giant "wip" commits; rebasing a branch someone else uses; pushing before the checks ran.

## Ask your AI
"Show me `git status` and the diff stat, run the project checks, then propose commit messages in Conventional Commits. Do not push until I say so."
