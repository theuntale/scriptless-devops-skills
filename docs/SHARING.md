# Sharing skills across projects, people and AI tools

Skills are plain folders with a `SKILL.md`. Several tools now read that format, so one set of skills can serve many projects and many agents. This page lists every practical way to keep skills in one place and share them, then what each tool supports. Nothing here needs a script from this repository: where a sync is useful, it is described in words so your own AI can write it for your stack and you can review it.

Tool facts are from official documentation, `Checked: 2026-12`. Anything I could not confirm is marked `unverified`. Tools change quickly: re-check the linked page before you rely on a path.

## Choose a way

| Way | Best when | Context cost | Updates | Pin and roll back |
|---|---|---|---|---|
| 1. Plugin marketplace | One tool family supports it (Claude Code, Codex plugins) and you want one central catalogue | Descriptions of every enabled plugin load in every project where it is enabled | Manual or automatic, per tool | Pin to a ref or commit; disable or uninstall to roll back |
| 2. Synced copies by pull request | Several repos, mixed tools, you want review of every change | Only what each repo copies | A bot or a person opens a PR per repo | Git history of each repo; revert the PR |
| 3. Git submodule or subtree | Few repos, you want an exact commit in each | Only what the repo exposes | You bump the pointer | The pointer is the pin; revert the commit |
| 4. User-level folder or symlinks | One person, many local projects | Loaded in every project on that machine | Pull the shared folder | `git checkout` in the shared folder |
| 5. Organisation or admin settings | A team that must have the same skills everywhere | As in way 1, for everyone | Policy-controlled | Admin changes the policy |
| 6. Index in `AGENTS.md` | Tools without skills support, or very large libraries | Near zero until a file is read | Edit the index | Git history |

Rule of thumb: one person, one tool family: way 1 or 4. Several repos or several tools: way 2. A company: way 5 on top of 1 or 2. Tool without skills support: way 6.

## The ways in detail

### 1. Plugin marketplace
A repository (or a URL) holds a catalogue file that lists plugin packs; the tool installs packs from it. Claude Code uses `/plugin marketplace add <owner>/<repo>` then `/plugin install <pack>@<marketplace>`; this repository is built that way. Codex documents plugins as the way to distribute skills; the exact packaging is in its docs.
- **Suits:** people who want one place to update and a namespace per plugin.
- **Cost:** a plugin enabled for an account or user loads its skill descriptions in every project, not only the ones that need it. Split plugins by theme (media, game, infra), enable only the themes a project uses, and keep descriptions short.
- **Updates:** off by default in Claude Code for third-party marketplaces; a user or admin turns auto-update on, or runs an update command. A new copy arrives only when the plugin version string changes, or on every commit if you leave the version out.
- **Pin:** a marketplace can be added at a branch or tag (`owner/repo#tag`), and a plugin entry can pin a `ref` or `sha`.
- **Security:** a marketplace and its plugins are code you run through your agent. Open the catalogue and the skills before adding it; pin a commit; never auto-update from a source you have not read.
- **Roll back:** pin the previous ref, or remove the marketplace (it uninstalls its plugins).
- **Pitfall:** the same skill installed as a plugin and as a copy in the repo loads twice. Remove the copy when you switch to the plugin.

### 2. Synced copies by pull request
A central repository is the source of truth. A scheduled job (or a person) copies the chosen skills into each project repository and opens a pull request there. Describe it to your AI like this: *read a list of skill names per project, copy those folders into the project's skills folder, delete skills no longer listed, open a PR, never push to the default branch, never overwrite local edits silently.*
- **Suits:** several repos, mixed tools, teams that review changes. Works with every tool, because the files are just in the repo.
- **Cost:** only the copied skills load.
- **Updates and pin:** each project is pinned by its own git history; the PR is the review gate.
- **Security:** the PR diff is your review of exactly what changes. Give the bot the narrowest token: write access to branches and PRs of those repos only.
- **Roll back:** revert the PR.
- **Pitfall:** treat copies as read-only (edit at the source) or a sync will overwrite local fixes.

### 3. Git submodule or subtree
Mount the central repository inside each project (a submodule keeps a pointer to a commit; a subtree copies the files with history).
- **Suits:** a handful of repos that need an exact, auditable version.
- **Cost:** only what you expose to the tool. The tool must be pointed at the skills folder inside the mount (or you symlink it into the folder the tool reads).
- **Updates and pin:** you move the pointer on purpose; the pointer is the pin.
- **Roll back:** revert the commit that moved the pointer.
- **Pitfall:** contributors forget to initialise submodules; CI needs a checkout that fetches them. Claude Code's marketplace clone fetches only submodules that hold plugin files.

### 4. User-level shared folder or symlinks
Keep one clone of the skills repository on your machine and expose it in the personal skills folder each tool reads (see the table below), by symlink or by pointing the tool at it. Codex documents symlink support in its skills folders; for other tools check the page.
- **Suits:** one person with many local projects.
- **Cost:** everything in the folder loads in every project, so keep it small.
- **Updates:** `git pull` in the shared clone; most tools pick up changes in the current or next session.
- **Roll back:** `git checkout` the previous commit in the clone.
- **Pitfall:** not available in cloud or CI sessions, which start from the repository only. Use way 1 or 2 there.

### 5. Organisation or admin settings
- **Claude Code:** an admin delivers `extraKnownMarketplaces` and `enabledPlugins` through managed settings (server-managed, MDM or a managed file) and can restrict sources with `strictKnownMarketplaces`. A repository can also commit the same keys in `.claude/settings.json`; contributors still approve the folder and install. Team and Enterprise plans can also sync a marketplace from a private repository in organisation settings on claude.ai.
- **Codex:** an admin skills folder (`/etc/codex/skills`) is read on that machine.
- **Other tools:** GitHub Copilot, Gemini CLI, Cursor, Windsurf: organisation-level distribution of skills is `unverified` here; the official pages checked did not document it.
- **Roll back:** the admin changes the policy; users cannot override a force-enabled or blocked plugin in Claude Code.

### 6. Index in `AGENTS.md`
Put a short table in `AGENTS.md` (or your tool's rules file): skill name, one-line "use when", path. The agent reads the one file and opens a skill only when the task matches. This works in any tool that reads a project instruction file and can open files, with no skills feature at all.
- **Cost:** a few hundred tokens for the table; skill bodies load on demand.
- **Weakness:** loading depends on the agent following the index, not on the tool, so it is less reliable than native skills. Keep each line a trigger, not a summary.
- Which tools read `AGENTS.md`: see each tool's page; not re-verified for this document (`unverified`).

## Per tool

| Tool | Project folder | Personal folder | Distribution notes |
|---|---|---|---|
| Claude Code, claude.ai | `.claude/skills/<name>/SKILL.md` | `~/.claude/skills/` | Plugins and marketplaces; admin-managed skills folder; skills of plugins are namespaced `plugin:skill` |
| OpenAI Codex | `.agents/skills/` (current directory up to the repo root) | `~/.agents/skills/` | Admin folder `/etc/codex/skills`; plugins for distribution; symlinks followed; disable per skill in `~/.codex/config.toml` |
| GitHub Copilot (cloud agent, CLI, VS Code agent mode) | `.github/skills/`, `.claude/skills/` or `.agents/skills/` | `~/.copilot/skills/` or `~/.agents/skills/` | `gh skill` (preview) searches, installs, updates, publishes from GitHub repos |
| Gemini CLI | `.gemini/skills/` or `.agents/skills/` | `~/.gemini/skills/` or `~/.agents/skills/` | `gemini skills install <git-url-or-dir>` with a consent prompt; `/skills link`, `enable`, `disable`; extensions can bundle skills |
| Windsurf (Cascade, now documented with Devin Local) | `.devin/skills/`; also reads `.agents/skills/` and legacy `.windsurf/skills/` | `~/.config/devin/skills/`; also `~/.agents/skills/` | Plugins carry skills |
| Cursor | `unverified` | `unverified` | I could not confirm paths: the official skills pages redirected to another domain during this check. Open Cursor's own docs and confirm before use |

Details worth knowing:
- **One folder, many tools.** `.agents/skills/` is read by Codex, Copilot, Gemini CLI and Windsurf according to their docs, and Copilot also reads `.claude/skills/`. A project that wants one copy for all of them can put skills in `.agents/skills/` and, for Claude Code, link or sync them into `.claude/skills/`. Claude Code reads `.claude/skills/` only (the page checked lists no `.agents/skills/`).
- **Same name, two places.** Precedence differs: Claude Code enterprise over personal over project; Gemini CLI workspace over user, `.agents` over `.gemini`; Codex does not merge same-named skills and may list both. Avoid duplicate names.
- **Frontmatter.** All tools checked require `name` (lowercase, hyphens, same as the folder) and `description`. Extra fields differ by tool; this repository uses only `name`, `description`, `license` and `metadata`.
- **Context budget.** Claude Code truncates the combined description text per skill at 1,536 characters. Codex gives names and descriptions about 2% of the context window (8,000 characters if unknown) and, since CLI 0.176.0, omits descriptions from the initial list by default. Put the trigger first and keep it short.
- **Consent.** Gemini CLI asks before installing and again when a skill activates. Copilot warns against pre-approving `shell` in `allowed-tools` for skills you have not reviewed.

## When a tool has no skills support
1. Put the skill text where the agent can read it (a `skills/` folder in the repo).
2. Add the index from way 6 to the instruction file the tool reads.
3. Tell the agent in that file: "open the matching file before doing the task; if none matches, say so".
4. Check by giving a toy task and confirming the agent opened the file. If it did not, move the trigger lines to the top of the instruction file.

## Rules of thumb from practice
- **Split plugins by theme.** A plugin enabled for an account loads its descriptions in every project; a plugin with 20 skills costs tokens in a project that needs 2.
- **One source per skill.** A plugin plus a synced copy of the same skill loads twice. After moving to a marketplace, delete the copies.
- **Short descriptions.** The description is paid for in every session. Aim for two sentences: what it does, when to use it, what it is not for.
- **Review before update, pin to a commit.** Updating a skill changes what your agent does. Read the diff, or let a bot open a PR you read.
- **Keep a rollback.** Every way above has one: a revert, a previous ref, or a disable switch. Know which before you roll out.
- **One owner per skill.** Decide where a skill is edited; everywhere else it is read-only.

## Not confirmed in this check
- Cursor skills folders, organisation sharing and `AGENTS.md` support.
- Organisation-level skill distribution for Copilot, Gemini CLI and Windsurf.
- Whether each tool reads `AGENTS.md` as its project instruction file.
- Behaviour of `gh skill` beyond what its documentation page says (preview).

Sources: Claude Code docs (skills, plugin marketplaces, host and maintain a marketplace, manage plugins for your organization) on code.claude.com; OpenAI Codex skills documentation (developers.openai.com/codex/skills); GitHub Docs, "Adding agent skills for GitHub Copilot"; Gemini CLI docs, "Agent Skills" (geminicli.com); Windsurf / Devin Local customizations page (docs.devin.ai).

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/scriptless-devops-skills</sub>
