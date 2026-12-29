<div align="center">

<h1>Agent Workflow Kit</h1>

<p><strong>A workflow, a Markdown document store and backstops for repositories where Claude Code does the work.</strong></p>

<p>
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#markdown-as-the-document-store">Document store</a> ·
  <a href="#context-engineering">Context engineering</a> ·
  <a href="#skills">Skills</a> ·
  <a href="#configuration">Configuration</a> ·
  <a href="SETUP.md">Setup runbook</a> ·
  <a href="CHANGELOG.md">Release notes</a>
</p>

<p>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Flhk0721%2Fagent-workflow-kit%2Fmain%2FVERSION&search=%5Cd%2B%5C.%5Cd%2B%5C.%5Cd%2B&label=version&color=blue" alt="Version"></a>
  <img src="https://img.shields.io/badge/node-%E2%89%A520-339933?logo=nodedotjs&logoColor=white" alt="Node 20 or newer">
  <a href="https://docs.anthropic.com/en/docs/claude-code"><img src="https://img.shields.io/badge/built_for-Claude_Code-D97757" alt="Built for Claude Code"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License"></a>
</p>

</div>

> [!NOTE]
> **New in 0.2.13:** `readme-upkeep`, the ninth skill — it writes and updates a README
> and its release notes, with the layout checked against this week's most-starred
> repositories. Everything since 0.1 is in the [release notes](CHANGELOG.md).

Agent Workflow Kit gives a repository three things: a workflow that turns a request into
an issue, a branch and a document, and runs many of them at once on git; a document store
kept in Markdown and engineered so the agent's context stays small and true; and
backstops that fire when a step was skipped. This repo is the single source: each target
repo gets git-tracked copies through `install.mjs`, so a fix made here reaches every repo
on its next update instead of drifting per copy.

## How it works

The agent sorts every request at the first file change. A question is answered in
place. A request that will edit, create, move or delete a file is work, and work needs a
tracked issue and a management document open before the first edit; "small fix" is not
an exception (the Pre-Execution Gate in `AGENTS.md`). The issue is not there for
GitHub's sake: it is the unit the kit can start, record, review and clean up, and with
`issue_first: false` a note section plays the same part.

One GitHub issue starts a work item, and its number names the branch, the worktree and
the management document, so the three cannot disagree (Figure 1). Edits happen only in
that worktree, and the document is open before the first edit. Every work unit then ends
the same way: the agent shows the diff, the user approves, the agent writes the work-log
section and commits — one commit per unit, never batched. A pull request is opened only
when the user asks, and the last commit before the merge removes the pointer line from
`AGENTS.md`, because a protected branch cannot be edited afterwards. `issue-start` runs
the top row; `post-pr-cleanup` runs the last box. The dark edge marks the one step that
belongs to the user.

<p align="center">
  <img src="docs/figures/f01_work_unit.png" width="860" alt="Figure 1. One work unit, from issue to cleanup.">
  <br><sub>Figure 1. One work unit, from issue to cleanup.</sub>
</p>

### Git as the operating system

A Claude Code session is a process, and git is what lets several run at once without
touching each other. Each session lives in its own worktree on its own branch, both
named after one issue, and nothing checks out another branch inside it. One issue has
one live line of work: the `management-doc` check refuses a commit while a sibling
branch of the same issue is ahead, and a protected branch takes changes through pull
requests only.

The user is the scheduler and the only orchestrator: they open the issues, start a
session per issue in as many terminals as they like, approve each diff at the review
gate, ask for the pull request and merge it — the join, after which `post-pr-cleanup`
removes what provably landed. Sessions share no memory; they share the repository. What
one session did, another reads from what it committed — the management document first —
one `git fetch` away, on this machine or a teammate's. The one thing git cannot referee,
what several sessions on one machine must not do at the same time, is etiquette kept in
session memory: who holds the shared server, where the lock file is.

| Operating system | The kit |
| --- | --- |
| process, address space | a session in its own worktree: one branch, one directory, no `git checkout` inside |
| mutual exclusion | one live branch per issue (`management-doc`); protected branches take PRs only (`pre-push`) |
| scheduler | the user: opens issues, starts sessions, approves at the review gate, asks for the PR |
| spawn | `issue-start`: issue, branch, worktree, document and pointer in one script, from the remote base |
| join | the merge; `post-pr-cleanup` removes what provably landed |
| inter-process communication | commits: `Current State`, work logs, handoff notes, the registry, issue and PR threads |
| process table | Recent Active Context in `AGENTS.md`: at most five pointers, one per work item in flight |
| another host | a teammate's clone: the same kernel, hooks and rules through `onboarding`; a rule change arrives with the next `git fetch` |

### Markdown as the document store

What the agent knows comes from three stores with different lifetimes, and most of the
kit exists to keep each fact in the right one (Figure 2). Treat the repository's
Markdown as a document database: it has records, a key, indexes and a small hot set
that is loaded on every request.

- **Record.** One issue, one document, with a fixed shape from the template: relations,
  summary, goal, done criteria, `Current State`, work log. Everything about the work
  item is in that one file, and its assets sit in a folder named after it. There are no
  joins to make.
- **Key.** The branch name, the worktree directory and the document filename are the
  same string, `<issue>-<type>-<desc>`. One key names the work wherever it appears.
- **Indexes.** The Master Registry (`docs/issues/README.md`) has one row per record. The
  notes index (`notes/README.md`) has one line per note, and that line is the
  conclusion, not the topic, so the index reads as a list of findings. Hooks refuse a
  record that lands without its index line.
- **Hot set.** `AGENTS.md` ships in full on every request, before the agent has read a
  line of code, so it holds only what must be known first: the rules, a three-line
  Environment, and at most five pointers to active records — a path and one line each.
  State the current fact there and link the history. `context-budget` warns when the
  file grows, and `agents-freshness` flags a pointer whose branch is gone.
- **Cache outside the repo.** Session memory loads every session, but no git hook can
  reach it, so it links to notes and never restates them. `memory-freshness` checks its
  claims against git at session start.

The blue boxes in Figure 2 are the hooks that keep each store honest.

<p align="center">
  <img src="docs/figures/f02_context_store.png" width="860" alt="Figure 2. The three stores and the hook under each.">
  <br><sub>Figure 2. The three stores and the hook under each.</sub>
</p>

| Store | Loads | Holds | Never | Kept honest by |
| --- | --- | --- | --- | --- |
| `AGENTS.md` | every request | rules, the Environment slot, at most 5 pointers | live status, inventories, history | `context-budget`, `agents-freshness` |
| management docs, notes | on demand | facts, measurements, decisions and why, handoffs | rules the agent must know before it reads anything | `management-doc`, `registry-row`, `notes-index` |
| session memory | every session | preferences, corrections, links to notes | numbers, paths, anything a note already holds | `memory-freshness` |

### Context engineering

Prompt engineering works on one message, the words typed for one request. The kit works
one level up, on what the model is given before that message, in what shape, on every
request. The context of a request is assembled from the three stores by rules the
repository owns: the kernel and the repo slots of `AGENTS.md` are the standing prompt,
the pointer lines are the retrieval keys, the record opened before the first edit is the
working set, and the index lines are what can be scanned without opening a file.
Each part has a fixed shape — the template's sections, a path and one line per pointer,
a headline per index line, three lines of Environment — so changing a shape changes the
prompt of every later request at once, and a new session reads the same slots in the
same order as the last one.

That buys four things a single well-written prompt cannot. The context stays small: the
hot set is bounded and history sits behind links, so the baseline cost of a request does
not grow with the number of records. It stays true: a stale line in context is acted on
without being checked, so hooks check it instead — the pointer whose branch merged, the
memory claim git contradicts, the record without an index line. It outlives the session:
a compaction or a dropped session loses the conversation, not the record, and the next
session resumes from `Current State`. And the user's prompts shrink, because the facts a
request used to carry — which branch, what was decided, what is confirmed — are already
in the window or one pointer away.

### Backstops at four points

The rules say what to do; the hooks catch the moment a rule was skipped, and tripping
one means the order was already wrong — fix the order, not just the failure. Each hook
fires at one of four fixed points (Figure 3). The Claude Code hooks see a command before
the agent runs it, which makes `guard-destructive` the only layer that can stop
`rm -rf` or a force push; a git hook fires at commit time, long after. `compact` marks
the hook that runs after a context compaction, when Claude Code re-sends tools and
agents but not the skill listing.

<p align="center">
  <img src="docs/figures/f03_hook_points.png" width="860" alt="Figure 3. Where each hook fires.">
  <br><sub>Figure 3. Where each hook fires.</sub>
</p>

## Is it for you?

- Claude Code edits, commits and opens pull requests in your repository, often under
  `bypassPermissions`, where the only confirmation left is one a hook forces.
- You want the agent's context engineered, not accumulated: a bounded `AGENTS.md`,
  facts in documents the agent reads on demand, indexes that stay complete.
- Several repos or teammates should follow the same rules, and a fix should reach all
  of them from one place.
- Several sessions run at once, in several terminals or on teammates' machines, and
  each must stay tied to its issue and its management document.
- Your team writes Korean reports or UI text and does not want them to read like
  translations. The Korean skills and their gate act only on Korean text.

## What it catches

| Without the kit | With the kit |
| --- | --- |
| An agent under `bypassPermissions` deletes a directory or force-pushes. A git hook would only notice at the next commit. | `guard-destructive` runs before the tool call and asks first: recursive deletes, force push, hard reset, `git clean`, `DROP`/`TRUNCATE`, publish commands. |
| `AGENTS.md` grows by appending, and a pointer to a branch merged months ago keeps steering the agent. | `context-budget` (pre-commit) and `agents-freshness` (session start) flag the size and the stale pointer. |
| Session memory still says a branch is "unpushed" long after it merged. | `memory-freshness` checks each such claim against git at session start and quotes the line. |
| After a context compaction, a skill that was never invoked disappears from the agent's view. | `skill-listing` hands the listing back after the compaction; `require-skill` blocks a Korean edit until the writing skill is loaded. |
| Two sessions commit to the same issue from two branches, and the work forks. | `management-doc` refuses the commit on the branch that fell behind and names the live one. |
| Merged branches and worktrees pile up, and a squash merge hides them from `git branch --merged`. | `post-pr-cleanup` classifies every worktree and branch and, after you confirm, removes only what provably landed. |
| A new management doc lands without its registry row; a new note never gets indexed. | `registry-row` and `notes-index` block the commit until the index line is in. |
| A Korean report is written in English and translated, and reads like machine output. | `ko-writing` writes from the facts in Korean, with a mechanical check and a cold reader per section. |
| The README says "seven skills" while eight are installed, and nobody can tell what changed in the last release. | `readme-upkeep` pulls each count from its source, keeps `CHANGELOG.md` per version and fails on a dead link or anchor. |

## Quick start

You need git, Node 20 or newer, and
[Claude Code](https://docs.anthropic.com/en/docs/claude-code)
(`npm install -g @anthropic-ai/claude-code`, or the native installer on that page); the
agent installs Node for you if it is missing. `gh` is needed for the issue workflow.
Python 3 runs the scripts of `ko-writing`, `report-figures`, `experiment-gate` and
`readme-upkeep`, and `ui-evidence` drives a local Chrome.

### Install into your repo (owner, once per repo)

Clone the kit next to your repo and start Claude Code in your repo:

```sh
git clone https://github.com/lhk0721/agent-workflow-kit.git
cd <your-repo>
claude
```

Then tell the agent:

```text
Install the agent workflow kit from ../agent-workflow-kit
```

The agent follows [`SETUP.md`](SETUP.md): it checks Node, asks for your options
(profile, protected branches, team language, issue-first or not, worktree location,
base branch, notes directory, doc pairs, repo tools), runs the installer, verifies with
doctor, and commits after your approval.

A repo that already has richer rule files keeps them: an existing
`docs/agent-workflow/<file>.md` without the kit marker is left untouched and reported,
so you can compare it with the kit's copy at your own pace.

<details>
<summary><strong>Install without the agent</strong></summary>

From your repo root:

```sh
node ../agent-workflow-kit/install.mjs
node .githooks/checks/doctor.mjs
```

Write your answers into `agent-system.yaml`
([the options](SETUP.md#2-interview-the-user-before-writing-anything)) and commit. The
install commit lands on a protected branch by design, so it uses the one legitimate
escape hatch:

```sh
AGENT_KIT_SKIP=1 git commit -m "chore: install agent-workflow-kit v<version>"
```

</details>

### Join a repo that already has the kit (teammate)

```sh
git clone <team-repo-url>
cd <team-repo>
claude
```

Then tell the agent:

```text
run onboarding
```

The agent follows `docs/agent-workflow/onboarding.md`: it checks or installs Node and
`gh`, enables the hooks for your clone (`core.hooksPath` is per clone), asks which
language and style you want replies in, runs doctor, and walks you through the two
gates.

## What a repo gets

| Path | What it is |
| --- | --- |
| `CLAUDE.md`, `AGENTS.md` | The kernel: gates first, about 50 lines, plus repo-owned slots (Recent Active Context, Environment, Canon, Domain Rules, Repo Tools) |
| `docs/agent-workflow/` | The rulebook: git, documentation, verification, context maintenance, templates, onboarding, skills |
| `.githooks/` | Commit and push backstops in Node: eight checks over three hooks, plus your own `checks/repo-*.mjs` |
| `.claude/hooks/` | Claude Code hooks: two before a tool call, four at session start |
| `.claude/skills/` | Nine skills |
| `agent-system.yaml` | Repo settings ([Configuration](#configuration)) |
| `agent-system.lock.json` | Version pin, install manifest, and a hash per system-owned file so doctor can spot in-place edits |

### Git hooks

Enabled per clone through `core.hooksPath`.

| Hook | Check | Effect |
| --- | --- | --- |
| pre-commit | `management-doc` | Blocks direct commits on protected branches. On an issue branch, requires its own management doc, refuses another issue's doc, and blocks while another branch for the same issue is ahead |
| | `registry-row` | Blocks a new management doc without its Master Registry row |
| | `notes-index` | Blocks a new note under `notes_dir` that `<notes_dir>/README.md` does not link |
| | `doc-pairs` | Blocks, or warns per pair, when only one doc of a declared pair changes |
| | `context-budget` | Warns on `AGENTS.md` size and stale Recent Active Context pointers |
| | `encoding` | Warns on a `.ps1` without a UTF-8 BOM and on CRLF in `.sh`, `.dts`, `.service` and `.rules` files |
| | `repo-*.mjs` | Your repo's own checks; the kit never ships or touches them |
| commit-msg | `commit-msg` | Requires `<type>: <summary>`, plus `(#<issue>)` on issue branches |
| pre-push | `protected-push` | Blocks pushes to protected branches (except the `solo` profile), deleting them, and force pushes |

### Claude Code hooks

Registered in `.claude/settings.json`; the installer replaces only its own entries. Each
command starts at `${CLAUDE_PROJECT_DIR}`, so the hooks run from any directory the session
moves into, and the two config files are found from a subdirectory too.

| Event | Hook | Effect |
| --- | --- | --- |
| PreToolUse (Bash, PowerShell) | `guard-destructive` | Deny, ask and warn tiers for commands that are hard to undo. `ask` prompts even under `bypassPermissions`. Extend it with `.claude/guard.json` |
| PreToolUse (Write, Edit, …) | `require-skill` | Denies an edit that carries Korean text until the matching skill is loaded (`.claude/require-skill.json`) |
| SessionStart | `memory-freshness` | Checks "unpushed / uncommitted" claims in session memory against git |
| SessionStart | `agents-freshness` | Flags `AGENTS.md` pointers whose branch is gone, landed or stale, even when no commit touches the file |
| SessionStart | `repo-tools` | Announces a repo tool from `agent-system.yaml: tools` only while its artifact exists in this clone |
| SessionStart (after compaction) | `skill-listing` | Puts the skill listing back; Claude Code does not re-send it after a compaction |

## Skills

Installed to `.claude/skills/`; each loads itself when the task matches. A repo adds its
own skills beside them, and update never touches those. Details and config files:
[`rulebook/skills.md`](rulebook/skills.md).

| Skill | Use it when |
| --- | --- |
| [`issue-start`](skills/issue-start/SKILL.md) | Work is about to start that no open issue tracks. One script registers the issue with a title in the team's language and its sidebar filled in (Type, label, assignee, Priority, sub-issue link), creates the branch and worktree from the remote base, and seeds the management doc, registry row and `AGENTS.md` pointer. `issue-backfill.mjs` gives older issues the Type and label they were registered without. |
| [`post-pr-cleanup`](skills/post-pr-cleanup/SKILL.md) | A pull request merged. Classifies every worktree and branch and, after you confirm, removes only what provably landed. |
| [`session-handoff`](skills/session-handoff/SKILL.md) | A session may end with work in flight. Writes the note a fresh session needs: what runs where, what is confirmed, the next steps in order. |
| [`ui-evidence`](skills/ui-evidence/SKILL.md) | A UI change needs proof. Screenshots at desktop and 390px phone width over headless Chrome, with an overflow verdict and console errors, as a Markdown table for the PR. |
| [`experiment-gate`](skills/experiment-gate/SKILL.md) | A candidate (model, prompt, parameter) is compared with a baseline. Gate document first, paired bootstrap on the same items, a fixed win threshold. |
| [`report-figures`](skills/report-figures/SKILL.md) | Figures or tables go into a report or PDF. One claim per figure, gray charts with one accent, a figure sheet with copy buttons. |
| [`readme-upkeep`](skills/readme-upkeep/SKILL.md) | The README or release notes need writing or updating: a release, a new skill or hook, a stale table. Facts from the source of truth, layout from this week's most-starred repos, figures through `report-figures`, links and anchors checked by script, the page rendered and looked at. |
| [`ko-writing`](skills/ko-writing/SKILL.md) | Korean prose: reports, docs, READMEs, release notes. Written from the facts in Korean, never translated, then checked. A finished draft that is too long is cut by six removal rules, one chapter per branch, and read once more by a cold reader. |
| [`ko-ui-text`](skills/ko-ui-text/SKILL.md) | Korean screen strings: buttons, labels, errors, empty states. |

## Configuration

`agent-system.yaml` is repo-owned; update never touches it. A key you leave out falls
back to its default.

| Key | Default | What it sets |
| --- | --- | --- |
| `profile` | `shared` | `solo` (single remote) · `shared` (team, branch + PR) · `external` (forks) |
| `protected_branches` | `[main]` | Branches that never take direct commits or pushes |
| `team_language` | `en` | Language of commit, issue and PR titles and the README |
| `issue_types` | `feature`, `fix`, `docs`, `chore`, `refactor`, `perf` | The `<type>` in branch names |
| `umbrella_issues` | `per-member` | One umbrella issue per member's workstream, or `off` |
| `issue_first` | `true` | `false` drops GitHub issues ([below](#repos-without-issues)) |
| `branch_pattern` | none | Branch names when `issue_first: false`, e.g. `<member>/<desc>` |
| `issues_root` | `docs/issues` | Where management docs live |
| `worktree_root` | `sibling` | `sibling` = `../<repo>-<issue>` · `claude` = `.claude/worktrees/<issue>-<short>` |
| `base_branch` | `origin/HEAD` | The ref branches start from and PRs target |
| `notes_dir` | none | Working-notes tree; every new note must be linked from its `README.md` |
| `doc_pairs` | none | Docs that change together: `a <-> b` blocks, `a <-> b \| warn \| why` reminds |
| `tools` | none | Repo tools as `<tool doc> \| <artifact>`, announced only while the artifact exists |

Two more repo-owned files tune the Claude Code hooks: `.claude/guard.json` (extra deny,
ask and warn patterns, guarded paths, and `askTier`) and `.claude/require-skill.json`
(which skill an edit under which path needs).

### Repos without issues

Not every repo runs on GitHub issues — a solo research repo, a course project, a repo
whose tracker lives elsewhere. Set `issue_first: false` in `agent-system.yaml` and give
`branch_pattern` (e.g. `<member>/<desc>`): the hooks stop asking for an issue suffix and
a management document, branches follow the pattern, and the record of each work unit is
one section in a working note under `notes_dir`. Everything else — worktrees, the review
gate before every commit, protected branches, the push rule — stays on.

## Update / Uninstall

- **Update**: pull the kit, then from your repo root rerun
  `node ../agent-workflow-kit/install.mjs`. It overwrites system-owned files only; your
  config, slots and logs are never touched. Read the [release notes](CHANGELOG.md)
  first — **Upgrading** lists anything to do by hand. Review the diff, commit.
- **Uninstall**: `node ../agent-workflow-kit/uninstall.mjs` replays the install manifest:
  it removes system files and the `AGENTS.md` kernel block, unsets `core.hooksPath`, and
  keeps all repo-owned files. `core.hooksPath` is per clone — unset it in other clones
  too.

### Ownership (what update touches)

| Scope | Files | Update touches? |
| --- | --- | --- |
| System-owned | `CLAUDE.md` (only when it starts with the kit marker comment), AGENTS.md kernel block, `docs/agent-workflow/*.md` that carry the kit marker, `.githooks/*` except `checks/repo-*.mjs`, `.claude/hooks/*`, the nine kit skills under `.claude/skills/` | Yes — overwritten |
| Repo-owned | `agent-system.yaml`, AGENTS.md slots, `docs/issues/**` (or `issues_root`), `<notes_dir>/**`, `docs/agent-workflow/repo-*.md`, `docs/agent-workflow/tools/*`, any `docs/agent-workflow/*.md` without the kit marker (adopt mode), `.githooks/checks/repo-*.mjs`, `.claude/guard.json`, `.claude/require-skill.json`, other `.claude/skills/*`, `ko-writing.config.md`, `ui-text.config.md`, `ui-text.glossary.md` | Never |
| Personal | reply language & style in `~/.claude/CLAUDE.md`, session memory | Outside the system |

## What it is not

- **Not a GitHub tool.** Issues, branches and pull requests are the ledger; the subject
  is the LLM session — what it reads, what it may do, what it leaves behind. With
  `issue_first: false` the ledger is a note section and the rest stays on.
- **Not branch protection.** The server setting is the source of truth; `pre-push` is
  its local backstop. Set GitHub branch protection to match `protected_branches`.
- **Not a per-repo fork.** Target repos get git-tracked copies that update overwrites.
  Fix the kit, then update; doctor reports a system-owned file edited in place.
- **Not an agent runtime.** It runs inside Claude Code's own hooks and skills and adds
  no server, daemon or model.

## Documentation

The rulebook installs to `docs/agent-workflow/` in a target repo; here it lives under
`rulebook/`.

| Need | Start here |
| --- | --- |
| Install the kit (agent runbook) | [`SETUP.md`](SETUP.md) |
| Set up a new teammate | [`rulebook/onboarding.md`](rulebook/onboarding.md) |
| Branches, worktrees, commits, PRs, cleanup | [`rulebook/git-rules.md`](rulebook/git-rules.md) |
| Management docs and working notes | [`rulebook/documentation-rules.md`](rulebook/documentation-rules.md) |
| Verification, measurement, background runs | [`rulebook/verification-rules.md`](rulebook/verification-rules.md) |
| `AGENTS.md` budget and the hook layers | [`rulebook/context-maintenance.md`](rulebook/context-maintenance.md) |
| Skills and their config files | [`rulebook/skills.md`](rulebook/skills.md) |
| Templates | [`rulebook/templates.md`](rulebook/templates.md) |
| What changed in each version | [`CHANGELOG.md`](CHANGELOG.md) |

## Working on the kit

Run every test suite from the kit root:

```sh
for t in claude-hooks/*.test.mjs skills/*.test.mjs skills/*/scripts/*.test.mjs; do node "$t"; done
for t in skills/*/scripts/*_test.py; do python "$t"; done
```

On Windows, set `PYTHONUTF8=1` first; without it the `experiment-gate` CLI test fails on
a cp949 console.

The figures in this README come from one script. After changing it, regenerate them,
run the figure checker, and check the pages:

```sh
python scripts/make_readme_figures.py
python skills/report-figures/scripts/figcheck.py scripts/make_readme_figures.py
python skills/readme-upkeep/scripts/readme_check.py README.md CHANGELOG.md
```

A change that reaches target repos bumps [`VERSION`](VERSION) and adds its entry to
[`CHANGELOG.md`](CHANGELOG.md) in the same pull request.

## License

[MIT](LICENSE).

---

Maintained by [@lhk0721](https://github.com/lhk0721).
