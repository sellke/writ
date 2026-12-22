# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.0.10] - 2026-12-22

**Once you agree to a spec, Writ builds it. Before, it stopped and waited for another command.** ([PR #101](https://github.com/sellke/writ/pull/101))

### Fixed
- **Agreeing to a spec starts the build.** `/writ-spec` now commits the agreed-on spec and goes straight into the build in the same turn. In a test on 2026-12-17, 1.0.9 got the spec agreed to and then ended with nothing built.

### Changed
- When Writ shows you a draft spec, it tells you that agreeing starts the build. To stop after the spec, say so, such as "just the spec" or "don't build yet".

Checked with one before-and-after trial on a small project: the old skill stopped after the spec, the new one built it and reported on each criterion.

## [1.0.9] - 2026-12-17

**Writ now costs less on clear bugs and small changes, holds anything you did not ask for until you say keep, and asks its questions in one place.** ([PR #100](https://github.com/sellke/writ/pull/100))

A five-task test against bare Opus 5.5 found Writ cost about 4 times as much, needed 18 replies against 2, and on one task shipped six changes nobody asked for. It got more right on vague and stateful tasks. These changes keep that and cut the rest. They have not yet been tested in a trial run.

### Changed
- **Clear bugs take a light path.** `/writ` reproduces the bug, fixes it, and shows the check failing before and passing after. No separate verifier. If it cannot reproduce the bug, it asks you for the steps. A fix that would touch stored data moves to a spec.
- **Small changes get one verifier.** A fix after its verdict is checked by rerunning the verifier's reproduction, and the report says so. If that fix would be large, Writ stops and says the change needed a spec.
- **Nothing beyond the ask merges without your yes.** Anything you would meet that you did not ask for, such as a refusal, a limit, or a changed value, is left out when the contract works without it, and otherwise listed to keep or drop. The verifier lists these too. Anything you do not say keep to comes out before merge.
- **One sign-off at each end.** Questions found mid-build wait for one numbered list in the final report, which one reply can answer. A reply to a draft spec that answers its questions counts as agreement. `writ-ship` asks only about what is still open.

## [1.0.8] - 2026-12-03

**Writ now writes "agree to the plan", "agree on the scope", and "the agreed-on spec". This reverses 1.0.6, which went the wrong way.** ([PR #96](https://github.com/sellke/writ/pull/96))

### Changed
- **Wording in every skill.** Skills, help text, and the README use "agree" with a preposition. The tagline reads "Agree on what to build" again, so marketplace listings show it after you update.
- **The writing rule is flipped.** Every skill reads it first, so text Writ writes for you follows it too. `writ-plan` no longer asks you to "agree it".
- Nothing about how the skills work changed.

### Internal
- `check.py` now fails on "agree" with a direct object, on a bare "agreed" before a noun, and on "is agreed" with no preposition. It reads the same files as before. `AGENTS.md` states the new rule.

## [1.0.7] - 2026-12-03

**Writ asks less of you and spends less proving small changes, and it no longer merges work you have not looked at.** ([PR #94](https://github.com/sellke/writ/pull/94))

### Changed
- **Proof sized to the contract.** A verifier now blocks only when an acceptance criterion breaks, something that worked before breaks, or ordinary use can lose data, leak a secret, or open a door. Other edge cases are listed under Not covered instead of sent back for a fix. A fix you would notice counts as a change to the contract, and behaviour nobody asked for is listed under Waiting on you. A build starts at most 3 verifiers in total. On the trial request this cut the cost from $4.12 with 5 verifiers to $1.22 to $1.50 with 1 or 2.
- **Specs start as a full draft.** `writ-spec` writes the whole contract first and asks at most 3 questions alongside it, each with a recommendation. Lines in the Problem, Outcome, Measure, and Scope that go beyond what you asked for end with `(assumed)`, so you can see what to check. One reply can agree it. Before, it asked one question at a time.
- **Fewer, batched questions everywhere.** The shared rule every skill reads now says to ask the fewest questions, all at once.
- **Taste before merge.** When a criterion is marked `Needs a person`, "ship it" opens the pull request, tells you what to look at, and waits. Your answer is recorded in the spec's Decisions, then it merges. When nothing needs you, it goes the whole way without asking.

### Fixed
- The verifier no longer reads the builder's own notes, and after breaking a test on purpose it checks the files are back as it found them.

### Internal
- `check.py` applies the "agree" wording rule to `jev.py`, the plugin manifests, the marketplace files, and `AGENTS.md`.

## [1.0.6] - 2026-12-02

**Writ now writes "agree the spec" and "the agreed spec" everywhere, never "agree on", "agree to", or "agreed-on".** ([PR #92](https://github.com/sellke/writ/pull/92))

### Changed
- **Wording in every skill.** Skills, help text, and the README give "agree" a direct object. The tagline now reads "Agree what to build", so marketplace listings show the new wording after you update.
- **A new writing rule.** Every skill reads it first, so text Writ writes for you follows it too.
- Nothing about how the skills work changed.

### Internal
- `check.py` fails when a skill or the README uses "agree" with "on", "to", or "with". `AGENTS.md` states the rule for anyone editing skills.

## [1.0.5] - 2026-12-01

**The README now explains how to install Writ from claude.ai and the Claude desktop app.** ([PR #90](https://github.com/sellke/writ/pull/90))

### Fixed
- **Installing from the Claude app.** People who added Writ under Customize → Connectors got "Couldn't register with writ's sign-in service", because Claude tried to sign in to Writ as if it were a server. The README now gives the right steps: Customize → Plugins → Add → Add marketplace → `sellke/writ`. It also says how to remove the connector, including that on Team and Enterprise plans an Owner does it in Organization settings → Connectors.
- Nothing in the installed skills changed. If you already have Writ, updating changes nothing you use.

### Internal
- The repository's committed Claude Code settings now hold only the rules everyone shares. ([PR #89](https://github.com/sellke/writ/pull/89))

## [1.0.4] - 2026-11-25

**Writ retitles its session as the work moves on, so the title always names the step the session is on now.** ([PR #87](https://github.com/sellke/writ/pull/87))

### Changed
- **The session title follows the work.** Where your environment lets Writ title its session, it retitles it `<name> · <job>` whenever the work moves to another step or another piece of work, for example from `invoice-export · prototype` to `invoice-export · build`. In 1.0.3 the title was set once, when the work started, and could go out of date.

### Internal
- **Releases publish themselves.** When a version change reaches main, the release workflow tags it and publishes the GitHub release from this changelog. On a pull request into main, its check says whether merging will publish anything. ([PR #86](https://github.com/sellke/writ/pull/86), [PR #87](https://github.com/sellke/writ/pull/87))

## [1.0.3] - 2026-11-25

**Every helper and session Writ starts for a piece of work now carries that work's name plus its job, so you can see in Claude Code which ones belong together and what each is for.** ([PR #84](https://github.com/sellke/writ/pull/84))

### Changed
- **Helpers are labeled `<name> · <job>`,** such as `invoice-export · build`, `invoice-export · verify #2`, or `invoice-export · draft B`. The name is the spec, prototype, or research record's name without the date, so it is the same every time. A small change with no record gets a short name of its own.
- **Writ titles or tags its own session the same way** when the work starts, where your environment allows it. In a Claude Code cloud session, your session list then reads by piece of work.
- **`/writ` with no request** names the sessions and helpers working on each spec by those labels, where your environment shows them.
- Nothing to change in existing projects. Sessions started before this release keep their titles.

### Internal
- Chosen with `writ-prototype` over a crew list file in each spec folder and one session per job. The record is in `.writ/prototypes/2026-11-25-line-of-sight/choice.md`.

## [1.0.2] - 2026-11-22

**Calling `/writ-ship` now takes your work all the way: pull request, merge, and release, without asking again.** ([PR #82](https://github.com/sellke/writ/pull/82))

### Changed
- **`/writ-ship` or "ship it" is your word for the whole path.** Writ opens the pull request, merges it once it is proved and its checks pass, and releases. The version and release notes it chose are in its final report, not in a question. If you used `/writ-ship` expecting it to stop at the pull request, say "open the PR" instead.
- **A narrower request stays narrow.** "Open the PR" stops at a pull request that is ready to merge, "merge" stops after the merge, and "release" covers only the release.
- **It still stops** for a question only you can settle, such as a choice about the agreed scope, or for a step it cannot complete, and says which.
- **Writ's rules no longer ask twice.** Merging and releasing are still yours to decide. Once you have asked for one, Writ takes that as your answer.
- The README and the build report describe `/writ-ship` the same way.

## [1.0.1] - 2026-11-22

**Writ's wording reads naturally to American readers: "agree on what to build," not "agree what to build."** ([PR #80](https://github.com/sellke/writ/pull/80))

### Changed
- **"Agree" and "sign off" take their usual small words.** The skills now say "an agreed-on spec," "agree to it," "agree on the edits," and "signs off on" where they said "an agreed spec," "agree it," "agree the edits," and "signs off." The assistant repeats a skill's wording, so you will hear the new phrasing in conversation too.
- **The tagline is "Agree on what to build. Let the model build it. See proof it works."** in the README and in the Claude Code, Cursor, and Codex plugin listings.
- A spec's `Status: Agreed` label and the roadmap state "spec agreed" are unchanged. Existing specs and roadmaps need no edits.

### Internal
- The help text in `writ-jev`'s `jev.py` uses the same wording.

## [1.0.0] - 2026-11-10

**Writ 1.0: rebuilt for the product manager. Ten plain-language skills, one rule for who decides, an independent verifier, and a one-file spec replace the 0.x commands, agents, adapters, and scripts.** ([ADR-034](.writ/decision-records/adr-034-product-manager-audience.md), [ADR-035](.writ/decision-records/adr-035-people-decide-what-model-decides-how.md), [ADR-036](.writ/decision-records/adr-036-plain-language-skills.md), [ADR-037](.writ/decision-records/adr-037-jev-second-reader.md), [surface audit](.writ/research/2026-11-09-writ-1.0-surface-audit.md))

### Breaking Changes
- **Every 0.x command is gone.** Writ is now the skills `writ`, `writ-plan`, `writ-research`, `writ-prototype`, `writ-spec`, `writ-build`, `writ-verify`, `writ-ship`, `writ-issue`, and `writ-retro`, plus the optional `writ-jev`.

  | 0.x | 1.0 |
  |---|---|
  | `/writ`, `/status`, `/initialize` | `/writ` |
  | `/plan-product` (and `--reconcile`), `/verify-spec --product` | `/writ-plan` |
  | `/research`, `/why`, `/create-adr` | `/writ-research` |
  | `/prototype`, `/writ-design` | `/writ-prototype` |
  | `/create-spec`, `/edit-spec`, `/assess-spec` | `/writ-spec` |
  | `/implement-story`, `/implement-spec`, `/implement-phase`, `/refactor` | `/writ-build` |
  | `/review`, `/create-uat-plan`, `/verify-spec`, `/security-audit` | `/writ-verify` |
  | `/ship`, `/release` | `/writ-ship` |
  | `/create-issue` | `/writ-issue` |
  | `/retro`, `/refresh-command` | `/writ-retro` |
  | `/update-writ`, `/reinstall-writ`, `/uninstall-writ` | re-run `scripts/install.sh` (`--uninstall` to remove) |
  | `/knowledge`, `/create-goal`, `/revert`, `/migrate`, `/new-command`, `/new-skill` | removed |

- **Upgrading from 0.x.** The 1.0 installer stops when it finds a 0.x install and prints the command that removes it. Everything under `.writ/` is kept. Specs written with 0.x still build: `/writ-build` reads the old `spec.md` as the contract.
- **A spec is one file.** `spec.md` holds the problem, the outcome and its measure, scope, acceptance criteria (`A1`, `A2`, ...), decisions, and proof. Story files, `spec-lite.md`, sub-specs, drift logs, recommendation logs, UAT plans, and the state files under `.writ/state/` are no longer written.
- **No gates, agents, or pipeline scripts.** The model plans and builds its own way. One independent verifier checks each acceptance criterion against the running product and writes the proof. The nine agent definitions, the 19 pipeline skills, and all 37 shipped scripts are removed.
- **Who is asked what.** People are asked about direction, the contract, taste, and acts that cannot be taken back (merge, release, publishing, deleting data). The computed doubt check, the decision log, the supervisor agent, and autonomous merge are removed. Merge and release happen on your word.
- **Jev has a different job.** It no longer decides when to ask you. As the optional `writ-jev`, it reads the contract before you agree it and the proof before you read it, and flags lines for a second look.
- **Packaging.** Writ ships as Agent Skills from `plugins/writ/`, for Claude Code, Cursor, and Codex. Adapters, the generated platform trees, the OpenClaw guide, `system-instructions.md`, and the blocks merged into `CLAUDE.md`, `AGENTS.md`, and Cursor rules are gone. The reference docs under `.writ/docs/`, `.writ/context.md`, `mission-lite.md`, and the knowledge ledger are no longer written.

### Added
- `/writ-verify` can be run on its own: "does this work?" on any branch.
- `scripts/install.sh` installs, updates, and uninstalls in one script, into `.agents/skills/` (Cursor and Codex) or `.claude/skills/`, per project or with `--global`.
- A Codex plugin manifest and marketplace file, beside the Claude Code and Cursor ones.

### Internal
- `scripts/check.py` replaces `eval.sh` and its 71 checks. It fails on a skill whose name and folder disagree, a reference that does not resolve, a platform tool name in a skill, a manifest version that differs from `VERSION`, and a skill the README leaves out.
- Product docs: the mission is rewritten; the roadmap is Now / Next / Later; Phases 1 to 17 are in `.writ/product/roadmap-history.md`. Twenty decision records are marked superseded.
- Built by direct edits on branch `writ-1.0` at the maintainer's direction. Everything removed is at tag `v0.49.0`.
- Run before release in Claude Code, the Codex command line, Cursor's agent command line, and the ChatGPT desktop app. In each, a sample change was built from an agreed contract and a separate helper wrote the proof. What was and was not checked is in the [roadmap](.writ/product/roadmap.md).

## [0.49.0] - 2026-11-09

**Repro-first bug fixing is removed: on a substitute trial of three bug-fix stories, it caught nothing the shipped fixes had missed.** ([gate-upgrade-removal-measurement](.writ/specs/archive/2026-10-25-gate-upgrade-removal-measurement/spec.md), [PR #77](https://github.com/sellke/writ/pull/77))

### Breaking Changes
- **Repro First is removed** ([trial report](.writ/specs/archive/2026-10-25-gate-upgrade-removal-measurement/trial-report-repro-first.md), [ADR-030 § Review](.writ/decision-records/adr-030-contract-verifier-boundary-front-door.md)).
  - A bug fix no longer commits its failing repro separately before the fix. `tdd-cycle` still says to reproduce the bug with a failing test first.
  - `scripts/repro-order.py` is deleted. `/implement-story` and `/prototype` no longer run it, and `story-gate.py` post-review no longer has a `gate1_repro_order` check.
  - A leftover `- **Repro First:** off` line in `.writ/config.md` is now ignored. You can delete it.

### Changed
- **The Phase 15 removal measurement is complete.** Gate 0 Divergence, the Safety Fact, and Reviewer Filters were kept by the first trial. Repro First, which no baseline story exercised, was measured on a substitute baseline of three yuss bug-fix stories and removed.
  - The evidence is thin: three stories, and a design that counts a catch only when a shipped fix still fails its own repro.
  - The roadmap, `mission.md`, `mission-lite.md`, and ADR-030 record the result.

### Internal
- The gate-upgrade trial harness gained `init --upgrades` to scope a trial to chosen upgrades. It was then deleted with its unit tests and fixtures. The trial files, sheets, prompts, and baselines remain as the record.
- `KNOWN_OVER_BUDGET["commands/implement-story.md"]` re-pinned from 13553 to 13201.
- `test_story_gate.py` excludes prose-only gates from the default-gate table check.
- `gate-upgrade-removal-measurement` is archived. The labels for the substitute run were delegated to the assistant; there were zero findings, so no label was judged (DEV-018).
- `pyproject.toml`'s version had drifted to 0.47.1 and now tracks the release again.

## [0.48.0] - 2026-11-09

**Writ now deletes a merged branch at the step that merged it.** ([delete-merged-branches](.writ/specs/archive/2026-11-09-delete-merged-branches/spec.md), [PR #76](https://github.com/sellke/writ/pull/76))

### Added
- **`/ship` deletes the landed local branch (Step 6b).** After the audit-note step, `/ship` deletes the local feature branch only when that loses no commit. It uses `git branch -d` when `git branch --merged origin/<default>` lists the branch. It uses `git branch -D` only when the PR is `MERGED` and the local tip equals the PR's `headRefOid`, which covers squash and rebase merges. Otherwise it keeps the branch and prints why: `🧹 kept <branch> — <reason>`. It runs even when `writ.auditNotes=false`, never under `--dry-run`, and never deletes a remote head. Opt out with `git config writ.deleteMergedBranches false`.
- **`scripts/ship-branch-cleanup.py`.** The helper behind Step 6b runs ten ordered checks: opt-out, default branch, branch checked out elsewhere, fetch, merge proof, PR proof, dirty tree, switch with `pull --ff-only --no-rebase`, then delete. It prints one `ship-branch-cleanup-v1` line, exits 0 on every outcome, and never calls `gh`.
- **`/implement-phase` deletes merged lane branches.** `phase-state.py integrate` runs `git branch -d` on the lane after a verified `--no-ff` merge. It records `laneBranchDeleted`, plus `laneBranchKeptReason` when git refuses. Failed, malformed, and conflicting lanes, quarantine branches, and closed specs keep their branches.

### Changed
- **A plain `/ship` re-run on a merged PR finishes the land instead of re-shipping.** Before Step 2's merge, `/ship` reads `gh pr view --json state,headRefOid,mergeCommit`. On `MERGED` it runs Steps 6 and 6b, with `mergeCommit.oid` as the landed SHA, and stops. Every other result continues as before. `--watch` 7.1 reads the same fields.

### Fixed
- **Plugin manifests track `VERSION` again.** The v0.47.2 release bumped `VERSION` without regenerating `plugins/writ/.claude-plugin/plugin.json` and `cursor/plugin/.cursor-plugin/plugin.json`. `gen-platform-trees.py --check` failed, and CI on `main` was red until PR #76.

### Internal
- `commands/ship.md` and `commands/implement-phase.md` stay byte-neutral, offset in-file; `KNOWN_OVER_BUDGET` is unchanged.
- `.writ/docs/phase-execution-state-format.md` documents the lane fields; `.writ/docs/agent-cli-contract.md` registers the helper.
- New eval check `lane-branch-deleted-after-merge`. `scripts/tests/test_ship_step6b_head_repro.py` pins the Gate 3 finding that `--watch` 7.1 read no `headRefOid`.
- The first `/implement-spec` run in this repo with registered `writ-*` agents: `writ-coder`, `writ-reviewer`, and `writ-supervisor` ran by name. Story 2 took three review iterations.
- `delete-merged-branches` is archived.

## [0.47.2] - 2026-11-09

**Every Writ spawn on Claude Code now has a stated fallback, and the orchestrator never codes a story itself.** ([writ-agents-registered](.writ/specs/archive/2026-11-08-writ-agents-registered/spec.md), [PR #74](https://github.com/sellke/writ/pull/74))

### Fixed
- **Spawn fallback on Claude Code.** When a session lists no `writ-*` agent type, `adapters/claude-code.md` § Agent Paths now says to spawn a general-purpose agent whose prompt begins "Read and follow `agents/<file>.md`", with the same inputs, and to name the agent type that ran in the report.
- **No inline coding at Gate 1.** `/implement-story` Gate 1 routes a missing coding-agent type to that fallback, and to the BLOCKED escalation when nothing can be spawned. The orchestrator never codes a story itself.
- **Supervisor escalates code with no coding spawn.** `supervisor-agent` returns ESCALATE when the commit range holds code but the report shows no coding-agent spawn.

### Internal
- In the Writ source repo, `.claude/agents` now points at `../claude-code/agents`, so Claude Code registers the nine `writ-*` agents here. It pointed at `agents/`, whose files have no frontmatter, so no agent registered. Installs were not affected. `.writ/docs/self-dogfooding.md` records the new target.
- `eval.sh --check=claude-agents` now fails when `.claude/agents` is dangling or exposes a file without a frontmatter `name:`. The check runs only in the Writ source repo.
- `commands/implement-story.md` was trimmed to keep its pinned byte overage; `KNOWN_OVER_BUDGET` moved down (13557 → 13553).
- Archived `repro-first-bug-fixing`, `review-route-rigor` ([PR #73](https://github.com/sellke/writ/pull/73)), and `writ-agents-registered`.

## [0.47.1] - 2026-11-08

**Archiving a finished spec no longer breaks the specs that depend on it.** ([archived-dependencies-resolve](.writ/specs/archive/2026-11-06-archived-dependencies-resolve/spec.md), [PR #72](https://github.com/sellke/writ/pull/72))

### Fixed
- **`spec-deps.py validate` resolves archived dependencies.** A dependency whose folder sits under `.writ/specs/archive/` is satisfied: it is listed under a new `archived_dependencies` key and is never parsed or ordered. An id found in neither `.writ/specs/` nor the archive still blocks with `missing_reference`, and the message now names both paths. Every other blocker keeps its code and exit. `/implement-phase` Step 2.1 and `/verify-spec` Check 4d no longer stop on a correct `Dependencies:` header after `/release` archives a dependency.

### Internal
- `.writ/docs/spec-lifecycle.md` records `spec-deps.py validate` as the one deliberate reader of `.writ/specs/archive/`.
- `commands/implement-phase.md` and `commands/verify-spec.md` were trimmed to stay under their pinned byte overage; `KNOWN_OVER_BUDGET` moved down for both.
- `2026-10-25-gate-upgrade-removal-measurement` lists `2026-10-25-design-divergence` as a dependency again.
- PR #72 is the first real-PR `/ship --watch` run: two passes, `pr-ready.py` passed with the ledger VERIFIED for the head, and the merge asked because Jev is uncalibrated (`fallback_merge`).
- New spec `2026-11-08-writ-agents-registered` (not started): register the `writ-*` agents in this repo and state the spawn fallback.

## [0.47.0] - 2026-11-08

**`/ship --watch` can take a PR to merge.** This release carries Phase 16 (Verified Landing): a read-only PR-readiness check, a verification ledger keyed to the PR head, and a watch mode that merges when both pass and the doubt check passes. ([pr-ready-and-ledger](.writ/specs/2026-11-06-pr-ready-and-ledger/spec.md), [ship-watch-and-merge](.writ/specs/2026-11-06-ship-watch-and-merge/spec.md), [PR #71](https://github.com/sellke/writ/pull/71))

### Added
- **`scripts/pr-ready.py`.** Judges a saved `gh` snapshot of one PR and reports typed blockers: conflicts, unresolved threads, failing checks, and merge gates, each with its own exit code. It is read-only, makes no network call, and never polls. `--json` gives machine output, and a PR whose head has no VERIFIED ledger row is not ready.
- **`scripts/verify-ledger.py`.** `record` stores which PR heads passed the project's test and eval commands. `check` answers whether a head is VERIFIED, matching by exact SHA or by `git patch-id --verbatim` within the same PR. A new head with a different patch reads `NOT VERIFIED`; a mutation test proves it.
- **`/ship --watch`.** After the PR opens, each pass takes one action on the first blocker, in a fixed order (conflicts, then review threads, then CI), bounded at 24 passes. Review comment bodies never reach a command line. A CI failure in the diff gets a fix; one outside it gets a base merge when the branch is stale, then one rerun per check and head, then a question. The merge uses `gh pr merge --match-head-commit`.
- **Merge rule in `jev-judge.py doubt`.** A `site: merge` record re-runs `pr-ready.py check --json` for the same PR and head and passes only with a VERIFIED ledger row. ADR-033 is amended: a merge may act under this rule; release, tag, and publish still always ask.

### Changed
- **`/ship` opens the PR without asking.** Every question before the PR opens goes through the Doubt Rule, and `/ship --test` records the ledger row itself when every saved command exits 0.
- **`story-context.py` resolves `Business Rule N` hints.** A story's context hint naming a business rule now pulls that rule from the spec. This was a v0.45.0 known issue. ([PR #70](https://github.com/sellke/writ/pull/70))

### Known Issues
- Jev is uncalibrated, so the doubt check never passes a merge: every `--watch` merge still asks. The autonomous path is built but unexercised.
- `/ship --watch` has not yet run on a real Writ PR.
- `commands/ship.md` grew from 28,907 to 34,070 bytes against a net-zero aim.
- This repo registers no `writ-*` agent types, so Phase 16's lanes wrote code without a coding subagent (Gate 1 waived; [issue](.writ/issues/bugs/2026-11-06-no-coder-agent-type-in-writ-repo.md)). Every story still passed an independent Gate 3 review.

### Internal
- 16 complete specs moved to `.writ/specs/archive/`, with links repointed and tests resolving a spec in either location.
- The three lean-* improvement issues are closed with `## Resolution` sections.

## [0.46.0] - 2026-11-07

**The story and phase pipelines run fewer prescribed steps.** This release carries the lean story pipeline and lean implement-phase specs. ([lean-story-pipeline](.writ/specs/archive/2026-11-06-lean-story-pipeline/spec.md), [lean-implement-phase](.writ/specs/archive/2026-11-06-lean-implement-phase/spec.md))

### Added
- **`scripts/story-gate.py`.** `run --phase pre-review|post-review` runs the default path's checker scripts in a fixed order and writes one record per story and phase to `.writ/state/story-gate-<stem>-<phase>.json`, keyed to the head SHA it checked. `tally` reports how often each gate changed a verdict. ([Story 3](.writ/specs/archive/2026-11-06-lean-story-pipeline/user-stories/story-3-story-gate-runner.md))
- **Gate declarations.** Each gate in `implement-story.md` states what it catches, the evidence that it has caught something, and when to remove it. `verdict-provenance.py check` fails a gate missing any of the three. ([Story 1](.writ/specs/archive/2026-11-06-lean-story-pipeline/user-stories/story-1-gate-evidence.md))
- **`/implement-phase --uat`.** UAT plans are generated only when asked for. Without the flag, the report lists a `/create-uat-plan {spec}` line per merged spec. ([Story 1](.writ/specs/archive/2026-11-06-lean-implement-phase/user-stories/story-1-uat-on-request.md))
- **Lane result file.** Each `/implement-phase` lane writes its `phase-spec-result-v1` result to `.writ/state/lane-result-<phase>-<spec>.json`, from a shipped brief template (`commands/_lane-brief.md`). A missing or invalid file gets one lane resume, then counts as a transient failure. ([Story 3](.writ/specs/archive/2026-11-06-lean-implement-phase/user-stories/story-3-lane-result-file.md))
- **Lean-pipeline trial report.** One archived spec ran through the old and new default pipelines. The new one finished 2 of 2 stories and fixed the planted data-loss defect; the old one stopped on both. Escaped Major+ defects: 0 in each. Sample of one; verdict `lean-pipeline: keep`. ([report](.writ/specs/archive/2026-11-06-lean-story-pipeline/trial-report.md))

### Changed
- **Gates 0 (architecture check), 4.5 (behavior) and 5 (docs) run only under `--full-pipeline`.** None had a recorded catch. Their scripts, tests and agents remain. ([Story 2](.writ/specs/archive/2026-11-06-lean-story-pipeline/user-stories/story-2-demote-unproven-gates.md))
- **Agents run targeted tests only.** The coding, evaluator and review agents run the story's tests. The full suite runs once per spec at `/implement-spec` Step 4.1, or via `/ship --test` for a standalone story. ([Story 4](.writ/specs/archive/2026-11-06-lean-story-pipeline/user-stories/story-4-targeted-test-ownership.md))
- **The supervisor reads the story-gate record.** It re-runs a story whose record is missing, unreadable, dirty, or older than the story's last code commit. ([Story 5](.writ/specs/archive/2026-11-06-lean-story-pipeline/user-stories/story-5-supervisor-reads-record.md))
- **`/implement-spec` drops Step 2.3** and no longer regenerates `context.md` after every story.
- **`/implement-phase` no longer emits a Goal Card.** `/create-goal` is the only emitter. ([Story 2](.writ/specs/archive/2026-11-06-lean-implement-phase/user-stories/story-2-health-and-goal-emit.md))
- **Phase health counts only the sources a run produced.** `phase-state.py health` reads an omitted `--eval`, `--verification` or `--drift` as `not_requested`, not as a missing source. ([Story 2](.writ/specs/archive/2026-11-06-lean-implement-phase/user-stories/story-2-health-and-goal-emit.md))
- **`commands/implement-phase.md` is 236 lines, down from 366.** Step 3.3 is an event → subcommand → effect table, and the rationale moved to `.writ/docs/phase-execution-state-format.md`. Most of the line cut is blank lines: 48 non-blank lines and about 25% of the bytes went. ([Story 4](.writ/specs/archive/2026-11-06-lean-implement-phase/user-stories/story-4-prose-compression.md))

### Known Issues
- A standalone `/implement-story` followed by plain `/ship` never runs the full suite. Use `/ship --test`.
- `story-gate.py tally` can double count when post-review and Gate 3.5 run out of order (lean-story-pipeline DEV-012).
- The authenticity check records `skip` where `unverifiable` fits (lean-story-pipeline DEV-016).

### Internal
- `test-integrity.py` credits Python tests that read an existing project file and stops crediting temp-dir path chains.
- `gen-platform-trees.py` treats every underscore command file as a partial. `eval-leanness.py` counts only invocable commands toward `MAX_COMMANDS`.
- ADR-029 records why `story-gate.py` is one command's fixed step, not a dispatcher.
- `lean-implement-phase` is archived.

## [0.45.0] - 2026-11-06

**Generated story tasks stop prescribing implementation.** This release carries the lean story tasks spec. ([spec](.writ/specs/archive/2026-11-06-lean-story-tasks/spec.md))

### Added
- **`oversized_task` finding.** `ac-trace.py check` reports each task over 50 words in a `Not Started` story. It is informational and never changes the exit code. ([Story 1](.writ/specs/archive/2026-11-06-lean-story-tasks/user-stories/story-1-oversized-task-finding.md))
- **Lean-tasks trial report.** One archived spec was implemented twice, from its original stories and from regenerated ones. The regenerated stories used 28% fewer words, needed one fewer review iteration, and did not carry the prescription that led to a data-loss bug. Sample of one; verdict `lean-tasks: keep`. ([report](.writ/specs/archive/2026-11-06-lean-story-tasks/trial-report.md))

### Changed
- **Story tasks name files and contracts, not internals.** The story generator tells tasks to name every file they create or change and any external contract they fix, to leave function names, signatures, and step order to the coding agent, to stay at or under 50 words, and to put gotchas in Notes. `/create-spec` Step 2.6a regenerates a story that has an `oversized_task`. ([Story 2](.writ/specs/archive/2026-11-06-lean-story-tasks/user-stories/story-2-lean-task-rules.md))
- **No generic Definition of Done.** New stories no longer carry the five boilerplate checkboxes. `/verify-spec` Check 1d no longer requires the section, and Check 3b checks it only when a story has one, so existing stories are checked as before. ([Story 3](.writ/specs/archive/2026-11-06-lean-story-tasks/user-stories/story-3-drop-generic-dod.md))
- **Business rules are stated once.** The contract template numbers its Business Rules. The expanded section, technical spec, and story hints cite `Business Rule N` instead of restating the rule. ([Story 4](.writ/specs/archive/2026-11-06-lean-story-tasks/user-stories/story-4-rules-stated-once.md))
- `commands/create-spec.md` is 48 bytes smaller; `commands/verify-spec.md` is unchanged.

### Known Issues
- `story-context.py` does not resolve `Business Rule N` hints yet. Specs whose stories cite rules by bold name lose that context if `/edit-spec` regenerates their stories.

### Internal
- Byte-ledger tests no longer pin a later file size; a later change to `create-spec.md` or `verify-spec.md` needs only a new dated ledger entry.
- Phase 16 specs (`pr-ready-and-ledger`, `ship-watch-and-merge`), the `archived-dependencies-resolve` spec, and two issues are recorded. None is implemented in this release.

## [0.44.0] - 2026-11-06

**One front door, plugin installs, review that blocks only on evidence, and commands that ask only on doubt.** This release carries Phase 14 (Front Door and Distribution), Phase 15 (Code-Level Rigor), Phase 17 (Doubt-Gated Autonomy), and a Phase 13 follow-up fix.

### Breaking Changes
- **The review panel is removed** ([ADR-032](.writ/decision-records/adr-032-evidence-gated-review.md)). `--panel` stops with a pointer to ADR-032, and a leftover `Review Panel` line in `.writ/config.md` prints `review-panel: removed (ADR-032)`. Delete that line. ([spec](.writ/specs/archive/2026-11-04-evidence-gated-review/spec.md))

### Added
- **`/writ`, the front door.** It restates a request as Goal, Problem, and Done check, routes it to the one command whose ceremony fits, and mirrors that command's phases on the todo list. ([spec](.writ/specs/archive/2026-10-22-front-door/spec.md))
- **Plugin installs** for Claude Code and Cursor. `install.sh` still works. ([spec](.writ/specs/archive/2026-10-22-plugin-distribution/spec.md))
- **`/why`** answers why something in the project is the way it is. It reads Writ's ledger first (ADRs, drift logs, specs, What Was Built records, git notes), then git history, then connected MCP servers, and gives every claim a confidence tier. `/writ` routes why-questions to it. ([spec](.writ/specs/archive/2026-10-25-why-command/spec.md))
- **Gate 2.5 safety fact.** On the review route, `/implement-story` names the one fact the change is safe because of and the evidence rung that fact reached, at least `tested`. ([spec](.writ/specs/archive/2026-10-25-review-route-rigor/spec.md))
- **Repro-first bug fixing.** `tdd-cycle` gains a bug path that commits a failing repro before the fix, and `repro-order.py` checks that order, again after integration. ([spec](.writ/specs/archive/2026-10-25-repro-first-bug-fixing/spec.md))
- **Evidence-gated findings.** `skills/evidence-gated-findings` defines four evidence kinds, and `review-override.py evidence` runs a reviewer's repro in the working tree and blocks only on a confirmed failure. A confirmed `test` repro is committed as a regression test. ([spec](.writ/specs/archive/2026-11-04-evidence-gated-review/spec.md))
- **Doubt-gated decisions** ([ADR-033](.writ/decision-records/adr-033-doubt-gated-autonomy.md)). `jev-judge.py doubt` decides whether a question needs a person: rules first (merge and release always ask; so does an act that is not git-revertable, has no recommendation, or has conflicting or no evidence), then Jev's confidence that the recommendation is right, then the decision's kind (`direction` and `design` ask, others act). Every call is logged to `.writ/state/doubt-log.jsonl`. `doubt-label` and `doubt-calibrate` turn answered questions into a threshold; until one is calibrated, Jev only shadows. On Writ's own 98 answers none is written yet.
- **Supervisor agent.** `/implement-spec` and `/implement-phase` accept a story or lane report only after `supervisor-agent` re-derives its claims and returns `ACCEPT`, `RERUN`, or `ESCALATE`.
- **`/retro` fix ladder.** Fixes are ordered architecture, types, lint, test, docs, and a new check must fail on a real past mistake. `retro-check` validates the findings and the rule-to-enforcer table. ([spec](.writ/specs/archive/2026-10-25-retro-fix-ladder/spec.md))
- A prompting guide, `.writ/docs/prompting-guide.md`. ([spec](.writ/specs/archive/2026-10-22-prompting-guide/spec.md))

### Changed
- **Commands ask on doubt, not on principle** ([ADR-033](.writ/decision-records/adr-033-doubt-gated-autonomy.md)). One rule in `_preamble.md` and `system-instructions.md` replaces the gate-class table: decide, act, record, and ask a person only on doubt. `/writ` confirms its route only on doubt. `--recommend` on `/create-spec` and `/implement-phase` is accepted and does nothing.
- **Gate 3 and `/review` block only on executed evidence.** An agent FAIL with no confirmed evidence becomes PASS, and its findings become advisory. `/review` reports unconfirmed Critical and High findings as `Medium (unconfirmed)` and asks before running any repro. `- **Evidence Gate:** off` in `.writ/config.md` restores agent-verdict blocking.
- Reviewer lead-judgment filters ship behind the `reviewer-filters` switch.
- `/create-uat-plan` sends scenarios a passing test already covers to Covered by Tests, including error maps, shadow paths, and edge cases.
- `/create-spec` prints the full contract before the lock prompt, and discovery asks one question at a time unless the choices are independent and bounded. ([PR #62](https://github.com/sellke/writ/pull/62))
- The generated Claude Code `CLAUDE.md` block drops the command table and agent list: 8,615 to 2,333 characters.

### Fixed
- Codex installs carry the Prime Directive.
- `/prototype` no longer strands its fix in a worktree.
- Uninstall removes unmodified shipped scripts and docs and the `refs/notes/writ` refspecs, and `install.sh` no longer adds the `refs/notes/writ` push refspec.
- `/new-skill` works in projects that installed Writ.
- `repro-order.py` detects an unreadable `.writ/` on Python 3.14.
- Checkers: `ac-trace` no longer counts coverage disclaimers as test citations; `app-verify` splits Safety pattern lists before unwrapping backticks; `drift-format` fails Auto-amended entries that leave `spec-lite.md` unchanged and counts Large drift only for the story being checked; `spec-analyze` flags stories that plan a red window; `test-integrity` treats Python HTTP and browser drivers as end-to-end.

### Internal
- **ADR-032** (evidence-gated review) and **ADR-033** (doubt-gated autonomy). ADR-033 supersedes ADR-022's gate-class table and ADR-013's flag-scoped autonomy.
- `scripts/gen-platform-trees.py` renders the Cursor rule, the Claude Code block, the Codex `AGENTS.md` template, and both plugin trees from one source; `--check` fails on stale trees and on platform terms an adapter does not map. ([spec](.writ/specs/archive/2026-10-22-generated-platform-trees/spec.md))
- Adapter rows for how each platform renders `/prototype` drafts. ([spec](.writ/specs/archive/2026-10-22-rendering-delegation-rows/spec.md))
- New checks: `exit-criteria` `implement-spec.c4` (one Gate 3 verdict per story), the eval `size-pins` check, and a dev-only `zsh-guard` hook.
- Trials and measurements:
  - The `design-divergence` skill lost its blind trial (2 of 6 briefs; 4 needed) and was removed before release.
  - The gate-upgrade removal trial kept Safety Fact and Reviewer Filters; Repro First is held for a baseline of bug-fix stories.
  - The supervisor, replayed blind on a Phase 15 lane that `exit-criteria.py` passed, returned `ESCALATE`.
  - Doubt calibration on 98 past answers: the false-act bound straddles the 10% cap (7.8% and 10.4%), so no threshold is written.
- Records: Phase 13 UAT (173 of 176 pass), an agent run of Phase 12's UAT (82 of 89 pass), the Phase 14 acceptance pass (nine defects, all fixed), the Phase 15 retro, UAT plans for the Phase 14 and 15 specs, and reconciled product docs.

## [0.43.0] - 2026-10-21

**Updates keep your files, Claude Code installs carry the Prime Directive, and `/design` is now `/writ-design`.** This is Phase 13, Subtract and Repair. It fixes every defect a full comparison of Writ against pstack turned up, and removes what no longer earned its place.

### Breaking Changes
- **`/design` is renamed `/writ-design`.** Claude Code now ships its own `/design`. Writ's command keeps its modes and flags under the new name, and the two stay separate commands; neither delegates to the other.
  - Updating installs `commands/writ-design.md`.
  - An unmodified `design.md` is removed (`🗑  Removed: commands/design.md`).
  - A modified copy is kept, with a warning on every run, until you delete it. Move your edits into `writ-design.md` first.
  - Two cases leave an old `design.md` in place without a message, so delete it by hand: the manifest never tracked it, or the install predates this release and its recorded version is not in upstream history.
  - Notes or custom commands of your own that say `/design` need the new name. ([spec](.writ/specs/archive/2026-10-20-platform-neutral-names/spec.md))

### Fixed
- **Updates no longer delete files you wrote.** Install and update now record baselines only for files Writ ships. Before this, the first update could delete a project's own files, such as `.writ/docs/tech-stack.md` from `/initialize`, a script under `scripts/`, or a command you added.
- **Updates no longer overwrite files you customized.** A customized file keeps its previous baseline, so a later upstream change is preserved instead of silently replacing your edits.
- **A modified file Writ no longer ships is kept**, with a warning on every update. It used to be deleted on the second run.
- **Older installs are repaired on their first update.** A manifest written by an older version has its baselines re-derived from the version it records.
- The Codex `.codex/config.toml` baseline survives update. Stale Codex skills are removed from `.agents/skills/`, where they actually live.
- **Claude Code installs carry the Prime Directive.** `system-instructions.md` installs to `.claude/`, and the Writ block in `CLAUDE.md` imports it. ([spec](.writ/specs/archive/2026-10-20-claude-code-parity/spec.md))
- **Your `CLAUDE.md` stays yours.** `uninstall.sh --platform claude` removes only the Writ block and keeps every other byte; it used to delete the whole file. `/reinstall-writ` and the adapter's manual install step merge between markers instead of overwriting.
- `adapters/claude-code.md` no longer documents `/implement-story --all`, agent teams, or a nonexistent `SubagentCompleted` hook.
- `/prototype` no longer names a Cursor-only tool. It names a `canvas-preview` capability, and each adapter maps it and says what happens when the platform has no renderer.

### Changed
- The Claude Code `CLAUDE.md` block is generated from the command registry, so it always lists every command.
- Claude Code agents are generated from the canonical `agents/`, so they carry the same scope rules, iteration caps, and verdicts as the other platforms. ([spec](.writ/specs/archive/2026-10-20-claude-agent-generator/spec.md))
- `/create-spec` is shorter: 54,264 bytes down to 38,562. Coaching was removed and every rule was kept; the spec's cut log maps each cut.
- Shipped commands no longer link Writ's own ADRs, archived specs, or research, which do not exist in your project.
- `/ship`'s description says what it does: it opens a PR.

### Removed
- The five `*.lean.md` command variants and the `WRIT_HARNESS_LEAN` flag. They came from an experiment with a null result. Update removes unmodified copies. ([spec](.writ/specs/archive/2026-10-20-harness-cuts/spec.md))
- `recommend-state.py` and `recommended-delivery-state-format.md` no longer ship. The dormant staging design stays in the Writ repository. Update removes unmodified copies.
- The `(no-op until ADR-025 Story 1)` lines. ADR-030 retires friction signals; `/retro`'s transcript review covers their purpose.

### Internal
- **ADR-030** sets the new posture: Writ owns the contract, the verifier, and the boundary, reached through one front door.
  - Mission and roadmap are refreshed, Phases 13–16 committed, Phase 13 implemented pending UAT.
  - Research: the pstack comparison and the `/prototype` exploration study.
- CI runs `pytest` on Python 3.9 and the bash tests beside `eval.sh`. ([spec](.writ/specs/archive/2026-10-20-ci-and-update-integrity/spec.md))
- New eval checks:
  - `shipped-refs`
  - `command-structure`, which converts prose pins. Command-file literal pins in `eval.sh` fell from 207 to 144. ([spec](.writ/specs/archive/2026-10-20-shipped-command-hygiene/spec.md))
  - `claude-md`
  - the generated-agents check
- Five UAT plans (176 scenarios), the Phase 13 leanness audit, two knowledge lessons, and issues for findings outside Phase 13's scope.

## [0.42.0] - 2026-10-20

**Shipped scripts follow one agent contract.** Every script an installed project receives prints either one JSON document or a `pass` / `fail` / `unverifiable` line, and a test fails when a script breaks that contract. `/prototype` now explores a few drafts before it builds.

### Added
- **Agent CLI contract.** `.writ/docs/agent-cli-contract.md` classifies every shipped script, and `scripts/tests/test_agent_cli_contract.py` checks the classification, `--help`, bad flags, and the output shape. ADR-029 records the two shapes, usage errors, and bounded waits. ([Story 1](.writ/specs/2026-10-12-agent-cli-contract/user-stories/story-1-contract-doc-and-adr-amendment.md), [Story 3](.writ/specs/2026-10-12-agent-cli-contract/user-stories/story-3-contract-test.md))
- **`/prototype` opens with divergence.** An unsettled idea gets a few code-portable drafts, a recorded choice, and then the chosen direction. A run that ends at a chosen direction with no code is complete. No spec artifact is written. ([commands/prototype.md](commands/prototype.md))
- **`/create-spec --from-prototype` reads the exploration record.** The chosen draft becomes the Deliverable, rejected drafts land in Directions Considered, and Story 1 is marked Complete only when code was written. ([commands/create-spec.md](commands/create-spec.md))

### Changed
- **Data tools default to JSON.** `revert-resolve`, `knowledge-consolidate`, and `change-surface` print JSON unless you pass `--pretty`. `--json` still works and changes nothing. `boundary-map crossings` prints JSON. ([Story 4](.writ/specs/2026-10-12-agent-cli-contract/user-stories/story-4-conformance-fixes.md))
- **Check tools print the verdict first.** `goal-emit`, `verdict-provenance`, `review-panel`, `gen-codex-agent-tomls`, `app-verify`, `lint-skill`, `gen-skill`, and `check-agent-parity` print `pass`, `fail`, or `unverifiable` on line 1 and a summary last. A check that ran exits 0, including `unverifiable`; `fail` exits 1; usage errors exit 2. ([Story 4](.writ/specs/2026-10-12-agent-cli-contract/user-stories/story-4-conformance-fixes.md), [Story 5](.writ/specs/2026-10-12-agent-cli-contract/user-stories/story-5-shell-and-app-verify-conformance.md))
- **`update.sh` removes scripts that stop shipping.** `scripts/` manifest paths resolve at the project root. A locally modified stale script is kept, warned about, and remembered so the next update warns again. ([Story 2](.writ/specs/2026-10-12-agent-cli-contract/user-stories/story-2-stop-shipping-dev-scripts.md))

### Removed
- **Six dev-only scripts no longer install.** `pipeline-baseline`, `measure-invocation`, `harness-cost`, `lean-decision`, `prune-ledger`, and `spawn-cap` stay in the source tree for `eval.sh` and leave installed projects. ([Story 2](.writ/specs/2026-10-12-agent-cli-contract/user-stories/story-2-stop-shipping-dev-scripts.md))

### Internal
- `roadmap-sync` and `goal-emit` write through a temp file and rename.
- `test-integrity` bounds its parent-folder walk.
- Accepted medium drift on the agent CLI contract: the check shape covers write modes, `update.sh` stale handling goes beyond the filter arm, and `unverifiable` exits 0.

## [0.41.0] - 2026-10-12

**`/retro` reviews transcripts.** `/retro` now reads the agent transcripts from a run and proposes fixes to the agent's environment instead of reporting git metrics. The unused `gbrain-interop` skill is removed.

### Changed
- **`/retro` is a transcript review.** It reads Claude Code, Cursor, and Codex transcripts for a story, spec, phase, session, or `--since` window. It finds where the agent struggled, ranks findings by severity, and cites each to a transcript path. It proposes changes to steering files, rules, skills, and docs, never to source or tests, and routes command and agent changes to `/refresh-command`. Results go to `.writ/retros/YYYY-MM-DD-<scope>.md`, which the next run reads to catch repeat findings and fixes that did not hold. ([commands/retro.md](commands/retro.md))
- **ADR-025 amended.** `/retro` may report inferred findings when each one cites a transcript path and an observable signal. Signal emission keeps its closed six-kind vocabulary. ([ADR-025](.writ/decision-records/adr-025-friction-signals.md))

### Removed
- **Git-metrics `/retro`.** The `--period`, `--compare`, and `--all-branches` flags, sessions, streaks, Ship of the Week, the tweetable summary, and `.writ/retros/trends.json` are gone. Old JSON snapshots in `.writ/retros/` are no longer read.
- **`gbrain-interop` skill.** It had no consumers. The adapters now link [`.writ/docs/gbrain-recipe.md`](.writ/docs/gbrain-recipe.md) for the optional external-index layer. A provider-neutral replacement is tracked in [`2026-10-03-generalize-second-brain-retrieval`](.writ/issues/improvements/2026-10-03-generalize-second-brain-retrieval.md).

### Internal
- **ADR-029:** Writ exposes agent-facing scripts as a CLI contract over per-workflow tools, not as a Writ CLI product. ([ADR-029](.writ/decision-records/adr-029-agent-cli-contract.md))
- The `memory-interop` eval check asserts the adapters link the GBrain recipe instead of the removed skill.
- Five completed specs archived; product docs re-checked after v0.40.0.
- New issues: transcript retro, merging customized commands on update, generalized second-brain retrieval.

## [0.40.0] - 2026-10-02

**Behavioral verification (Phase 12).** Writ can now prove that a story's feature works by running the project's own checks against the running app, and it saves the evidence. On risky stories, an opt-in cross-family review panel adds reviewers from other vendors, and a finding raised by two or more vendors blocks the story. Product-doc verification is reframed as a post-implementation check whose findings feed realignment.

### Added
- **App verification recipe.** A per-project `.writ/docs/app-verification.md` says how to launch the app, which checks drive each feature, and what is off limits. `scripts/app-verify.py validate` rejects recipes with pasted secrets, credentialed URLs, or malformed feature IDs. ([Story 1](.writ/specs/archive/2026-10-01-behavioral-verification/user-stories/story-1-recipe-format-and-validator.md))
- **`app-verify.py touched` and `run`.** These pick the features a story touched, launch the app, run each check, save evidence, and clean up, even on interrupt. A stdlib fixture app exercises the full loop. ([Story 3](.writ/specs/archive/2026-10-01-behavioral-verification/user-stories/story-3-run-script-and-fixture.md))
- **`/create-uat-plan` drafts the recipe** and binds each UAT scenario to a feature ID. ([Story 2](.writ/specs/archive/2026-10-01-behavioral-verification/user-stories/story-2-uat-plan-recipe-and-binding.md))
- **Evidence check in `exit-criteria.py`.** The c2 criterion now requires the cited evidence to exist. `check-uat` validates UAT bindings, and `eval.sh` gains an `app-verify` check. ([Story 5](.writ/specs/archive/2026-10-01-behavioral-verification/user-stories/story-5-evidence-exit-criteria.md))
- **Cross-family review panel (opt-in).** Set a `Review Panel:` line in `.writ/config.md` and Gate 3 adds one to three other-vendor reviewers on stories Gate 2.5 routes as risky, or on any story run with `--panel`. `scripts/review-panel.py tally` matches findings across vendors: two or more vendors block the story, and a single vendor's finding is a note. ([Story 1](.writ/specs/archive/2026-10-01-cross-family-review-panel/user-stories/story-1-panel-config-and-status.md), [Story 2](.writ/specs/archive/2026-10-01-cross-family-review-panel/user-stories/story-2-tally-and-tagged-output.md), [Story 3](.writ/specs/archive/2026-10-01-cross-family-review-panel/user-stories/story-3-gate-3-wiring.md))
- **Panel trial harness, and the verdict: keep.** A retrospective trial on four Phase 11 baseline stories found 6 valid findings, out of 8 raised only by the panel, that the evaluator alone missed. ([Story 4](.writ/specs/archive/2026-10-01-cross-family-review-panel/user-stories/story-4-trial-harness.md), [Story 5](.writ/specs/archive/2026-10-01-cross-family-review-panel/user-stories/story-5-run-trial-and-act.md), [trial report](.writ/specs/archive/2026-10-01-cross-family-review-panel/trial-report.md))

### Changed
- **Gate 4.5 is now behavioral verification.** `/implement-story` runs `app-verify.py` instead of a visual mockup comparison. Mockup comparison by `visual-qa-agent` becomes advisory under `--full-pipeline`, and the default path still spawns two agents. ([Story 4](.writ/specs/archive/2026-10-01-behavioral-verification/user-stories/story-4-gate-4-5-behavioral-verification.md))
- **Product checks feed realignment.** Every mention of `/verify-spec --product` and `/plan-product --reconcile` now gives one direction: verification surfaces drift after implementation, and reconcile realigns the baseline, then hands back to `/create-spec`. ([Story 1](.writ/specs/archive/2026-10-01-product-check-direction/user-stories/story-1-reframe-the-boundary.md))
- **`/implement-phase` and `/release` suggest `/verify-spec --product`** in one completion line, at the two points where product docs fall behind. ([Story 2](.writ/specs/archive/2026-10-01-product-check-direction/user-stories/story-2-suggest-where-drift-appears.md))

### Fixed
- `trial-prepare` reads the legacy Contract Summary heading.
- Panel key counts pluralize as "keys", not "keies".
- `exit-criteria.py` c3 accepts a reasoned typecheck skip.

### Internal
- Writ's own repo opts into the review panel. UAT plans were added for both Phase 12 specs, the roadmap was updated, and `CLAUDE.md` was trimmed. A fake Stripe-shaped test fixture was replaced so that GitHub push protection accepts the history.

## [0.39.0] - 2026-09-26

**Drift and architecture guards** — the default story path now catches architectural drift mechanically instead of relying on the evaluator to notice it. A story whose changes cross its boundary map is reviewed by the full review agent, drift is judged against the locked contract, and Gate 2 runs a project's architecture ruleset when one exists. Codex agent files can no longer drift silently from their sources, and an issue is closed by adding a `## Resolution` line.

### Added
- **Boundary crossings route Gate 3 to the review agent.** `boundary-map.py crossings` compares a story's changed files with the map saved at Gate 0.5. A crossing, or a helper that can't decide, swaps the evaluator for `review-agent`, and the report carries a `gate3-route:` line. The default path still spawns two agents. ([Story 1](.writ/specs/archive/2026-09-26-drift-arch-guards/user-stories/story-1-boundary-crossings.md), [Story 2](.writ/specs/archive/2026-09-26-drift-arch-guards/user-stories/story-2-gate3-risk-route.md))
- **Drift roll-up at spec end.** `drift-format.py summary --since` counts Small, Medium and Large entries, and `/implement-spec` reports the line. ([Story 4](.writ/specs/archive/2026-09-26-drift-arch-guards/user-stories/story-4-drift-rollup.md))
- **Architecture lint in Gate 2.** `scripts/arch-lint.py detect` finds dependency-cruiser, import-linter, eslint-plugin-boundaries and ArchUnit rulesets without running anything or touching the network. Gate 2 runs the two standalone checkers through its existing lint failure path; a missing or uninstalled ruleset never fails the gate. ([Story 3](.writ/specs/archive/2026-09-26-arch-lint-and-follow-ups/user-stories/story-3-ruleset-detection-gate2.md))
- **Architecture-lint guide and ADR hook.** `.writ/docs/architecture-lint.md` ships one minimal, tested ruleset per tool, and `/create-adr` asks for an Enforcement note naming the rule that encodes a layering decision. ([Story 4](.writ/specs/archive/2026-09-26-arch-lint-and-follow-ups/user-stories/story-4-guidance-and-adr-hook.md))
- **Codex TOML freshness check.** `gen-codex-agent-tomls.py --check` reports stale, missing, orphan and unmapped agent files, and `eval.sh` runs it as `codex-tomls`. ([Story 1](.writ/specs/archive/2026-09-26-arch-lint-and-follow-ups/user-stories/story-1-codex-toml-freshness.md))

### Changed
- **Drift severity is anchored to the locked contract.** Architecture-class deviations (new dependencies across boundaries, layering changes) are Large and pause the run. ([Story 3](.writ/specs/archive/2026-09-26-drift-arch-guards/user-stories/story-3-contract-anchored-drift.md))
- **Closed issues stop counting as open.** A line exactly `## Resolution` closes an issue: `/status` skips it in triage and both Open Issues counts leave it out. `/create-issue` explains how to close one. ([Story 2](.writ/specs/archive/2026-09-26-arch-lint-and-follow-ups/user-stories/story-2-issue-closure.md))

### Fixed
- **`gen-codex-agent-tomls.py` no longer crashes on `evaluator-agent`** and validates every agent before writing any file. Six Codex TOMLs that had drifted from `agents/*.md` were regenerated.
- **ac-trace attributes test AC tags to the spec named above them**, so tags from another spec neither dangle nor count as coverage. This surfaced 12 untested criteria in archived specs, now tracked as an issue.

### Internal
- README refreshed for v0.37–v0.38 and for the new review route; Phase 11 verification fixes and spec archival; eval fixtures repointed to archived specs.

## [0.38.0] - 2026-09-26

**Jev judgment pilot** — adds an optional provider for TypeSafe's Jev, a model that returns typed yes/no answers with probabilities. You can reach it through TypeSafe directly or through the Vercel AI Gateway. Jev pre-judges acceptance criteria before `/create-spec` runs its own LLM analysis pass. It also logs a shadow per-criterion judgment beside the Gate 3 evaluator, to build evidence for making the evaluator spawn conditional later. The provider is off by default; with it off, nothing changes.

### Added
- **ADR-027 and `jev-judge.py status`**
  - The provider turns on only with both a `.writ/config.md` `Judgment Provider` line and that backend's key (`TYPESAFE_API_KEY`, or `AI_GATEWAY_API_KEY`). A key alone sends nothing.
  - Keys are never printed.
  - The ADR sets the promotion rule: at least 30 stories, 0 false passes, and at least 95% agreement before any spec may skip the evaluator. ([Story 1: ADR-027 and Opt-in Resolution](.writ/specs/archive/2026-09-25-jev-judgment-pilot/user-stories/story-1-adr-and-opt-in.md))
- **Stdlib Jev client**
  - The gateway backend routes only to `typesafe-ai`.
  - Every failure reports a named `unverifiable` reason, and server output is sanitized.
  - A replay transport keeps tests and `eval.sh` off the network.
  - Adds the `probe` subcommand and the `eval.sh` `jev-judge` check. ([Story 2: Client Transport and eval Check](.writ/specs/archive/2026-09-25-jev-judgment-pilot/user-stories/story-2-client-transport.md))
- **`jev-judge.py spec-findings`**
  - Checks every story in a spec for contradiction, gap, and ambiguity in one request.
  - `/create-spec` Step 2.6c and `/verify-spec` 3g run the orchestrator pass only over stories Jev was unsure about. Results stay notes. ([Story 3: Spec-Findings Producer and Step 2.6c Cascade](.writ/specs/archive/2026-09-25-jev-judgment-pilot/user-stories/story-3-spec-findings-cascade.md))
- **`jev-judge.py calibrate`**
  - Scores 24 labeled fixtures from live recordings, fitting on a 12-story dev split and holding out 12 for test.
  - Test split: 0 false findings on clean stories and 0 silent misses. But 11 of 12 stories still go back to the orchestrator, so this saves little work yet. ([Story 4: Calibration Fixtures and Thresholds](.writ/specs/archive/2026-09-25-jev-judgment-pilot/user-stories/story-4-calibration.md))
- **Gate 3 shadow (`ac-shadow`, `shadow-report`)**
  - Logs Jev's per-criterion judgment beside the evaluator's tagged verdicts, and checks the promotion rule.
  - Secret-path diff blocks are excluded; any secret path the parser cannot separate blocks the request entirely. The evaluator still spawns on every story. ([Story 5: Gate 3 Shadow Judgment and Agreement Report](.writ/specs/archive/2026-09-25-jev-judgment-pilot/user-stories/story-5-gate3-shadow.md))
- **One-time setup prompt**
  - `jev-judge.py setup --provider {typesafe,vercel-gateway,none}` writes the config line and names the variable to export.
  - An interactive `/create-spec` asks once when the line is missing. The prompt never asks for the key. ([Story 6: Provider Setup Prompt](.writ/specs/archive/2026-09-25-jev-judgment-pilot/user-stories/story-6-setup-prompt.md))

### Changed
- Evaluator checklists (`agents/evaluator-agent.md` and `claude-code/agents/writ-evaluator.md`) now end every acceptance-criterion line with its `[AC-N.M]` tag.
- `install.sh`, `update.sh`, and `unlink.sh` ship `scripts/jev-thresholds.json`, the only JSON file under `scripts/` they ship.

### Internal
- Command-size ratchets raised for `create-spec`, `verify-spec`, and `implement-story`, with disclosed comments. The lean siblings are unchanged.
- Filed `.writ/issues/bugs/2026-09-26-ac-trace-scans-fixture-ac-tokens.md`.
- Archived `2026-09-25-jev-judgment-pilot` after PR #53.

## [0.37.0] - 2026-09-25

**Flagged harness cuts** — Lean preamble and command siblings load only when `WRIT_HARNESS_LEAN=1`. An Opus 5.5 baseline recorded null, so the default load path is unchanged and install/update do not ship the lean files. Price-weighted cost is reported beside driver `cost_usd`.

### Added
- **`WRIT_HARNESS_LEAN`** — selects `*.lean.md` siblings for the preamble and `create-spec`, `verify-spec`, `implement-phase`, and `implement-story`. Flag off, command bytes match the previous floor. ([Story 1: Flag substrate](.writ/specs/archive/2026-09-24-flagged-harness-cuts/user-stories/story-1-flag-substrate.md))
- **Lean preamble** — drops Plan Mode and `--recommend` restatements. User Challenge, the production boundary, and stakes triage stay. ([Story 2: Lean preamble](.writ/specs/archive/2026-09-24-flagged-harness-cuts/user-stories/story-2-lean-preamble.md))
- **Spill to file** — over-budget story context writes under `.writ/state/` and returns path, size, and a short tail. Flag off keeps truncate-and-warn. ([Story 3: Spill to file](.writ/specs/archive/2026-09-24-flagged-harness-cuts/user-stories/story-3-spill-to-file.md))
- **Lean command bodies** for `create-spec`, `verify-spec`, `implement-phase`, and `implement-story`. Gates, exit criteria, and the production boundary stay. ([Story 4: Lean command bodies](.writ/specs/archive/2026-09-24-flagged-harness-cuts/user-stories/story-4-lean-commands.md))
- **Keep-or-revert** — `lean-decision.py` records keep, null, or quality miss. This run recorded null on a reduced sample (one story × 2 per arm). The default did not flip. ([Story 5: Keep or revert](.writ/specs/archive/2026-09-24-flagged-harness-cuts/user-stories/story-5-keep-or-revert.md))
- **Price-weighted harness cost** — `scripts/harness-cost.py` reports the published formula beside driver `cost_usd`.

### Fixed
- Default-path `measure-invocation` tests clear an inherited `WRIT_HARNESS_LEAN`.
- README Commands table no longer lists a backticked `/goal` that is not a command.

### Internal
- Archived `2026-09-24-flagged-harness-cuts` after PR #52.

## [0.36.0] - 2026-09-09

**Contract and Verifier** — Phase 11. The shared instruction base is under 10 KB, eight `/implement-story` gates re-derive their verdict from a script, and the default story path is two Task spawns: a coding agent and a fresh-context evaluator. The six-agent SDLC is `--full-pipeline`. Goal Cards emit paste-ready `GOAL.md` / `VERIFY.md` for Claude Code `/goal`. Spec analysis flags contradictory or missing criteria as notes at lock and verify.

### Added
- **`evaluator-agent`** — read-only fresh-context rubric over acceptance criteria and recorded test results. Claude Code `writ-evaluator` and Codex `evaluator-agent.toml` peers. ([Story 1: Evaluator Agent](.writ/specs/2026-09-09-phase11-stage4b-pipeline-demote/user-stories/story-1-evaluator-agent.md))
- **`--full-pipeline`** on `/implement-story` — the previous six-agent path. Two consecutive evaluator FAILs escalate the rest of that story without asking. ([Story 2: Default Path and Flags](.writ/specs/2026-09-09-phase11-stage4b-pipeline-demote/user-stories/story-2-default-path-and-flags.md))
- **`scripts/spawn-cap.py`** — static scan that the default command file names at most two spawn stems. Wired into `eval.sh`. ([Story 3: Eval, Adapters, and Spawn-Cap Proof](.writ/specs/2026-09-09-phase11-stage4b-pipeline-demote/user-stories/story-3-eval-adapters-proof.md))
- **`scripts/spec-analyze.py`** — contradictory, missing, or ambiguous acceptance criteria after stories exist; advisory at `/create-spec` Step 2.6c and `/verify-spec` 3g. ([Stage 3](.writ/specs/2026-09-08-phase11-stage3-spec-analysis/spec.md))
- **`scripts/goal-emit.py`** — a `loop: yes` Goal Card writes `GOAL.md` / `VERIFY.md` plus a printed `/goal` invoke line identical to the Claude Code adapter. `/create-goal` and `/implement-phase` hook it. Neither registers the hook. ([Stage 4a](.writ/specs/2026-09-09-phase11-stage4-goal-emit/spec.md))
- **Gate scripts** — `review-override.py`, `arch-check.py`, `docs-check.py`, `boundary-map.py`, `change-surface.py`, `drift-format.py`. `verdict-provenance.py` becomes a finding the moment a third `prose-only` gate appears. ([Stage 2b](.writ/specs/2026-09-08-phase11-stage2b-mechanize-the-gates/spec.md))
- **Pipeline baseline harness** — isolated replay, Anthropic-validated token counts, committed Fable 5.1 eight-run JSON, `eval.sh` `pipeline-baseline`. ([Stage 1](.writ/specs/2026-09-05-phase11-repair-and-baseline/spec.md))
- **ADR-026** and `scripts/prune-ledger.py` — constraint-test pruning policy; append-only ledger of every removed base line. ([Stage 2a](.writ/specs/2026-09-07-phase11-stage2-prune-the-base/spec.md))

### Changed
- **Default `/implement-story`** is coding + evaluator. Architecture-check, review, testing, visual QA, and documentation agents run on `--full-pipeline` only. `--quick` is coding only; `--review-only` is evaluator only.
- **Shared base** (`system-instructions.md` + `commands/_preamble.md`) cut to 9,704 bytes. Behavior-request tutorial removed; four docs sections moved to `.writ/docs/`. A Fable 5.1 baseline re-run held 8/8; the cut was kept.
- **`/create-goal`** emits platform files after a `loop: yes` save. It still never registers a `/goal` hook.
- **README** documents the two-agent default, evaluator, emit, and spec-analyze.

### Fixed
- **`ac-trace.py`** no longer treats helper-file fixture tokens or another spec's `AC-N.*` test citations as dangling references on a spec that has no story N. A task in the spec under check that cites a missing ID still fails.

### Internal
- `eval.sh` checks: `pruned-base`, `verdict-provenance`, `spec-analyze`, `goal-emit`, `spawn-cap`, plus Stage 2b gate-script checks.
- `commands/implement-phase.md` trimmed so recorded command-byte overage stays 10200.
- Six Phase 11 spec packages under `.writ/specs/2026-09-0{5,7,8,9}-phase11-*/`.

## [0.35.0] - 2026-09-04

**Plain Prose** — Writ's instructional surfaces now lead with plain, direct language. A new Prime Directive `### Prose` section sets the voice; `system-instructions.md` and `cursor/writ.mdc` are byte-identical again; and a candidate `plain-prose` skill documents how to detect and rewrite mannered prose without dropping rules.

### Added
- **`/create-goal`** — interviews for a recurring task and writes a Goal Card at `.writ/issues/goals/` with machine-checkable DONE WHEN criteria, stages, and stop caps — or records a `loop: no` verdict with a single-prompt alternative.
- **`plain-prose` skill** (candidate) — detects mannered prose in commands, agents, skills, and adapters and rewrites it to plain instructional text while preserving every rule, literal, and structure.

### Changed
- **Plain-prose sweep** across identity files, all commands, agents, skills, adapters, and catalog surfaces (~70 files) — shorter sentences, less throat-clearing, same contracts.
- **Prime Directive `### Prose`** — never use mannered prose; lead with the answer; optimize for clarity and accuracy.
- **Detail-oriented personality** — "comprehensive when the task requires it, concise by default" replaces the old always-document-everything framing.
- **`cursor/writ.mdc`** — removed the Self-Dogfooding appendix so the Cursor rule matches `system-instructions.md` exactly; dogfooding guidance remains in `.writ/docs/self-dogfooding.md`.

## [0.34.1] - 2026-09-04

**Patch:** `/release`'s conditional-test gate could not read its own input on zsh.

### Fixed
- **`/release` Step 1.3c fed `gh`'s JSON to `jq` with `echo`.** zsh's builtin `echo` expands backslash escapes, so the ~100 `\n` sequences inside the merged PR's commit bodies became real newlines — unescaped control characters inside JSON strings — and `jq` failed to parse on *every* run. bash's `echo` leaves them alone, so the bug was invisible on one shell and total on another. Neither `gh` (whose output is valid JSON) nor `jq` was at fault. All four extraction sites now use `printf '%s'`, and the note beside them records why so it doesn't get simplified back.

  The gate failed safe — an empty `LAST_MERGED_SHA` falls through to "run full suite", exactly as documented — so the only symptom was a redundant test run and two parse errors on stderr, never a wrong release. Same variables feed the post-merge archival hook, which on zsh could therefore never fire.

### Internal
- `test_governor_enforcement.py` `KNOWN_OVER_BUDGET` for `commands/release.md` re-pinned 8042 → 8444 with dated disclosure. No budget recovery (ADR-023 triage).

## [0.34.0] - 2026-09-04

**Model Delegation** — Writ now delegates by role, not by depth. Every agent declares a `model_tier` of `anchor` (the model you chose for the session) or `floor` (the cheapest same-family configuration at or below it), derived by two questions; commands read your **origin** once at entry and stamp it on audit lines; the anchor is a ceiling nothing spawns above; and a floor result that fails its check is re-run once at anchor before anyone is interrupted. Every command also declares what thinking level it expects you to have chosen. Decided in [ADR-024](.writ/decision-records/adr-024-model-delegation.md); [ADR-025](.writ/decision-records/adr-025-friction-signals.md) (friction signals) accepted for the next spec. Spec: `2026-09-03-model-delegation`.

### Added
- **`model_tier: anchor | floor`** on all seven agents, replacing the hardcoded `"fast"` model. `anchor` is the platform's `inherit`; `floor` resolves per adapter — Cursor: the lowest same-family slug the harness lists (verified live from a Fable 5.1 origin: `"fast"` is accepted but silently self-reports the anchor); Claude Code: `haiku`; Codex: effort-only (`model_reasoning_effort = "low"`); OpenClaw: unverified and says so. (Stories 1–3)
- **Origin capture and the anchor ceiling.** Commands that spawn agents read `<model>/<effort>@<platform>` at entry — never ask — and stamp it on ADR-017 audit records and every `escalated`/`degraded` line. No spawn resolves above the origin; escalation returns to the anchor, never past it. (Story 1)
- **Escalate once.** `/create-spec` Step 2.6a validates every generated story (`ac-trace.py check`, folder-scoped, plus count bounds) and regenerates a structurally invalid one exactly once at anchor; `/implement-story` Gate 0 confirms a floor ABORT at anchor before presenting it. The pair counts as one iteration. Both sites emit `escalated(agent=…, site=…, origin=…)` — a documented no-op until ADR-025 Story 1 wires `signal.py`. Six `require_literal` pins under `eval.sh --check=model-escalation`. (Story 4)
- **`entry_level: high | standard | any`** in every command's frontmatter (14 / 12 / 5). A session running below what a command expects gets one advisory line, once, and continues. `lint-skill.sh` now lints command files for the value grammar only; `eval.sh --check=entry-level` notes a missing field. (Story 5)
- `.writ/docs/model-tiers.md` — the user-facing explainer for the tier convention.
- **Python floor declared.** `pyproject.toml` states `requires-python >= 3.9` and `uv run pytest` is the one-command test runner; `.writ/config.md` pins `Version File: VERSION` and `Test Runner`; `CLAUDE.md`/`AGENTS.md` replace the stale "there is no test command" sentence.

### Changed
- `.writ/manifest.yaml` carries `model_tier` only; `gen-skill.sh` renders a `Tier` column in `SKILL.md`; `/new-command` scaffolds `entry_level`; `/new-skill` and the agent template carry the tier comment.
- Codex agent TOMLs are regenerated from `model_tier` (`scripts/gen-codex-agent-tomls.py`).
- `lint-skill.sh` accepts the retired `orchestration`/`capability` tier aliases with a warning until 0.35.0, then rejects them.

### Fixed
- `scripts/ac-trace.py` no longer crashes the citation scan on a symlink loop under Python < 3.13, where `Path.resolve()` raises `RuntimeError` rather than `OSError`.

### Internal
- `test_governor_enforcement.py` `KNOWN_OVER_BUDGET` re-pinned with dated disclosure for the six over-budget commands; no budget recovery, per ADR-023 triage.
- `eval-leanness.py` declares `pyproject.toml` and `uv.lock` out of scope (dev tooling, never installed).
- `2026-09-03-model-delegation` and `2026-08-14-script-backed-quality-gates` archived under `.writ/specs/archive/`.
- Known limitation recorded (DEV-009): on Cursor, the `entry_level` notice's positive path is not currently observable — every listed slug self-assesses at or above `high`. The check bites on Claude Code and Codex today.

## [0.33.0] - 2026-08-15

**Script-Backed Quality Gates** — four quality guarantees Writ previously stated as instructions to a language model (coverage ≥80%, tests that actually import the code they claim to test, an app that still builds, and a project whose own gates are switched on) become read-only scripts whose verdicts override the agent's self-report. Each was validated against a real application codebase before shipping, reproducing by machine four defects a year of manual use had surfaced by hand. Plus a fix to the git-notes audit channel, which was silently destroying audit notes on every fetch.

### Added

- **Quality-signal classification** (`.writ/docs/quality-signal-classification.md`) — the finding vocabulary the checkers implement against: 13 finding codes across two severities, the verdict rules, the parse-failure rule, a stack support matrix, and the baseline format. Bound into `scripts/eval.sh` by literal rather than parsed at runtime, so the checkers keep working in a degraded project.
- **`scripts/quality-config-audit.py`** — read-only audit of a project's build, typecheck, lint and coverage configuration, detecting the switched-off-gate patterns (`ignoreBuildErrors`, `ignoreDuringBuilds`, tests excluded from typecheck, coverage scope gaps). Recording a parse failure without downgrading the findings that file would have decided is structurally inexpressible, so a parser that gives up cannot produce a clean report.
- **`scripts/test-integrity.py`** — two subcommands. `authenticity` uses whole-file module-specifier extraction to find test files that resolve zero imports into project source, catching the multi-line-import blind spot by construction. `coverage` re-derives per-file line coverage from lcov, Jest `coverage-summary.json`, Istanbul `coverage-final.json`, and Cobertura XML; it has no parameter for the agent's claimed coverage at all, so the self-report is unrepresentable rather than merely ignored.
- **`scripts/build-smoke.py`** — the one checker that executes rather than reads. Classifies environment failures before source failures and resolves mixed output to environment, because a false `fail` on a developer without a database costs the whole check and, by association, the other three.
- **`/initialize` quality baseline** — brownfield Gap Analysis now folds audit findings into Technical debt, writes `.writ/quality-baseline.md`, and sets the coverage floor at `floor(measured)` rather than an aspirational 80%, carrying the same explicit confirmation the `.writ/config.md` write already does.
- **`/status` quality health line** — one omit-if-empty line reusing the existing `Healthy`/`Warning`/`Attention` vocabulary, plus two next-action rows. Only the pure file-read checker runs here; the two that execute tooling are kept out by `forbid_literal` guards, so `/status`'s "no build, test or git-mutating command ran" exit criterion cannot be quietly breached.

### Changed

- **`/implement-story` Gate 2 and Gate 4 are now verified rather than trusted.** Gate 2 gains a build smoke step routed through the existing shared BLOCKED escalation; Gate 4 runs both `test-integrity.py` subcommands after the testing agent returns and treats the checker's verdict as authoritative, reporting the claim and the measurement side by side. No new gate number was introduced — both checks are the missing halves of stages that already existed.
- **`agents/testing-agent.md`** — the `Coverage threshold met: [YES/NO]` field remains, but is now recorded as verified rather than trusted.

### Fixed

- **Audit notes were silently destroyed on every fetch.** The git-notes audit channel configured `+refs/notes/writ:refs/notes/writ`, but Writ writes notes to that same ref locally and the `+` forces the update — so any `git fetch` overwrote local notes with the remote's, discarding every note added since the last push, with no rejection line and no non-zero exit. The fetch now lands on `refs/notes/origin-writ`, a ref local operations never write, and `/ship` and `/release` merge it in with `cat_sort_uniq` before attaching. `install.sh` migrates repos carrying the old refspec, in both the enabled and opted-out paths.
- **Audit notes were never pushed.** Neither `/ship` §6.4 nor `/release` §4.4 pushed `refs/notes/writ`, so every note the channel produced was local-only unless pushed by hand — which is why the clobbering went unnoticed. Both now push the ref, non-blocking on failure.
- **`skills/tdd-cycle/SKILL.md`** said Gate 2 spawns the coding agent; it is Gate 1.

### Internal

- 243 new unit tests across the three checker suites, all written before their implementations, plus `scripts/tests/test_quality_gate_wiring.py` verifying the gate prose by content rather than line number. 63 new eval scenarios across three `eval-*.py` asserters, and five new `refs/notes/writ` bindings including one asserting the clobbering refspec is *absent* from `install.sh`.
- Roadmap rows recorded for `2026-08-14-script-backed-quality-gates` and `2026-08-13-acceptance-criteria-traceability-ids`, the latter a gap left over from v0.32.0.

## [0.32.0] - 2026-08-13

**Per-Criterion AC Traceability + CLAUDE.md Install/Update Safety** — acceptance criteria now carry stable per-criterion IDs with an orphan/coverage checker wired into `/verify-spec`, and `install.sh`/`update.sh` no longer silently destroy a pre-existing hand-written `CLAUDE.md`. Plus a batch of smaller fixes and housekeeping accumulated since v0.31.0.

### Added

- **Per-criterion acceptance-criteria traceability IDs** (`.writ/docs/acceptance-criteria-ids.md`) — a trailing `` `[AC-N.M]` `` tag grammar, assigned at story-generation time by `agents/user-story-generator.md`, so every criterion and the task(s) that satisfy it are individually addressable.
- **`scripts/ac-trace.py`** — a read-only checker detecting orphaned, untested, duplicate, and dangling-reference criteria across a spec folder (96% covered by its own test suite), now wired into `/verify-spec` as a blocking check and into `/edit-spec` as a stability guard against ID renumbering churn on edits.
- **Marker-bounded `CLAUDE.md` merge** (`scripts/install.sh`, `scripts/update.sh`) — `CLAUDE.md` gets the same `<!-- writ:start/end -->` block treatment `AGENTS.md` already had: a pre-existing hand-written file is appended-below rather than overwritten, tracked via a new `CLAUDE.md.writ-block` manifest key shared by both scripts.
- **`scripts/roadmap-sync.py`** — `/release` now auto-records inter-phase infrastructure specs into `roadmap.md` instead of leaving them undocumented once shipped.

### Changed

- **README.md** — Skills/Key-Features sections kept current; the Claude Code install description now accurately describes the merge/preserve `CLAUDE.md` behavior instead of implying an overwrite.
- **`.writ/product/mission.md` / `roadmap.md`** — reconciled after v0.31.0's closure.

### Fixed

- **`install.sh` no longer overwrites a hand-written `CLAUDE.md` on first install**, and **`update.sh`** migrated its own whole-file-hash comparison to the same inner-block model so the ongoing update path doesn't regress once markers are in play — including a verified-clean upgrade path for installations that predate this fix.
- Stale doc references repointed after the `2026-08-12-machine-evaluable-exit-criteria` spec's archival.
- `resolve-spec-reference.py` now matches commit messages against the date-stripped slug too.
- Governor test suite updated to acknowledge three real command-budget overage regressions rather than mask them.

### Internal

- `2026-08-12-machine-evaluable-exit-criteria` manually archived via PR #43; `.writ/context.md` regenerated to match.

## [0.31.0] - 2026-08-13

**Machine-Evaluable Exit Criteria + Implement-Loop Recalibration** — `/implement-phase`, `/implement-spec`, and `/implement-story` gain a read-only stop-time checker that turns their `exit_criteria` frontmatter into verdicts (`met`/`unmet`/`unknown`/`impossible`) instead of self-reported completion. A full 6-story run of that spec then surfaced real orchestration friction, fixed in the same release: an ambiguous spawn-mechanism note, two completion-bookkeeping gaps, and two undocumented sub-agent-integration failure modes.

### Added

- **`scripts/exit-criteria.py`** — a read-only checker classifying each of the 10 `exit_criteria` across the three implement commands into evaluable-now, needs-run-record, or structurally-unobservable, with the full classification recorded in `.writ/docs/exit-criteria-classification.md`. Additive run-record fields (`exitCriteria[]`, `terminalStatus`, `haltReported`) land in `scripts/phase-state.py`, wired into `scripts/eval.sh` (18 fixture scenarios) and the adapters' `/goal` Stop hook.
- **`skills/subagent-result-completeness`** — how to tell a spawned gate agent's complete verdict (the exact shape each of Gate 0/1/3/4/4.5 requires) apart from a mid-task stop, and the resume-and-ask-again recovery step. Directly evidenced: nearly every spawned agent in the run that produced this spec stopped mid-synthesis at least once.
- **`skills/subagent-worktree-integration`** — how to reconcile a spawned agent's isolated git worktree with the orchestrator's own checkout (recognize → scoped diff → copy → re-verify → cleanup), including the stale-worktree-behind-main failure mode. Every gate agent in that same run — including nominally read-only ones — ran in its own isolated worktree with no documented reconciliation procedure.

### Changed

- **`commands/implement-phase.md` / `commands/implement-spec.md`** — completion reports now carry the checker's verdict and per-criterion evidence; `implement-spec.md`'s own `✅ Specification Complete` banner is gated on a `met` verdict rather than the run's self-report.
- **`commands/implement-spec.md`** — Step 3.2 states explicitly what "spawn ... concurrently" means on a harness that loads `/implement-story` inline rather than backgrounding it; Step 3.3's execution-state write is now a required disk write, not an optional log line; the completion step syncs `spec.md`'s own `> **Status:**` header on a `met` verdict, closing a gap `/verify-spec` had to catch by hand.
- **`commands/implement-story.md`** — two new cross-cutting blockquote notes under the Step 3 pipeline intro point at the skills above, applying to every gate that spawns a sub-agent (Gate 0, 1, 3, 4, 4.5).
- **README.md** — the Skills table was six releases stale (listed 6, 16 exist); now lists all 16, and the "six skills are live today" claim is corrected.

### Why

Both specs came from the same real run: `2026-08-12-machine-evaluable-exit-criteria` built the checker across 6 stories, and running that spec end-to-end — architecture-check, coding, and review agents spawned roughly 18 times — is what surfaced the orchestration gaps `2026-08-12-recalibrate-implement-loop` fixes. Neither is speculative hardening; both are named, evidenced friction from one execution, not a generic "commands could be better" pass.

## [0.30.3] - 2026-08-12

**Product Docs Reconciled to the Phase 10 Closure** — `/plan-product --reconcile` caught the framing layers of `mission.md`/`roadmap.md` still describing Phase 10 as "planned, in flight" after it closed, plus two stale-truth defects the pass surfaced. One `/release` fix ships to installed projects; the rest is this repo's product layer catching up to its own closure record.

### Fixed

- **`/release` Step 3.1 now maintains `.writ/manifest.yaml` `metadata.version`** alongside the other version files, guarded to the indented key (the top-level `version:` is the manifest schema version and never moves). The value had drifted 15 minor versions before Phase 10's one-time fix, then drifted again to `0.29.0` against `v0.30.2` within a day — because the fix was a value, not a maintainer. Hand-corrected to current in the same commit that gives it an owner; this release is the step's first live run.
- **The roadmap closure's "Scenario 20 not yet run" claim was false by a few commits.** The manual criterion — one real `/implement-story` run with progressive disclosure active — ran and passed later the same day (`uat/disclosure-harness-probe`, story-1 of the dirty-tree-guard spec): all eight applicable skill reads fired lazily at their own steps, so the −35.9% floor reduction is real, not paper. The closure and the success criterion now cite the pass and name what stays open — the `--quick` path and the missing-skill degradation probe (Scenario 20 steps 5 and 7).

### Changed

- **`mission.md`** — the falsified "thin is a target, Phase 10 closes the gap" blockquote rewritten to the closure's findings (the 516KB alarm was a measurement artifact; worst real invocation ~19.4k tokens, 7.2× smaller; efficiency governed by ADR-023's stakes-proportional diligence with deliberately no mechanical constraint); the Key Features Phase 10 block moved from plan to outcome; Next Horizon states plainly that **no phase is currently committed**; the parking-lot blockquote aligned with the roadmap's authoritative list; Phases 8–9 labeled with their release versions.
- **`roadmap.md`** — header status and Phase 10 heading aligned to the closure section in the same file; four closure-status sentences claiming "pending `/release`" corrected (Phases 6–9 shipped in v0.19.0/v0.20.0/v0.23.0 — stale through eleven tagged releases); the Phase 9 release caveat marked resolved; Leanness Guardian annotated with its v0.24.0 full-surface successor (ADR-019); five inter-phase infrastructure specs recorded in the condensed history so no Complete spec lacks a roadmap home; two revision-log rows record the pass.
- **Derivatives regenerated** — `mission-lite.md` and `.writ/context.md` now reflect the revised authoritative docs (no active spec; all 55 specs archived).

### Why

The reconcile posture exists for exactly this: the closure record and ADR-023 were honest the day they were written, but nothing re-read the summaries that frame them. `/verify-spec --product` confirms the layer is now consistent (P1 parity clean, P2 all ADR references resolve, P3 derivatives fresh); `eval.sh` reports 0 findings with a warning set identical to the pre-change baseline.

## [0.30.2] - 2026-08-12

**Stakes-Proportional Diligence** — Writ stops optimizing bytes, and adopts no number in their place. [ADR-023](.writ/decision-records/adr-023-stakes-proportional-diligence.md) supersedes ADR-021: diligence is decided per decision, by stakes, because no universal exchange rate between a decision and its cost exists.

### Added

- **A stakes triage in `commands/_preamble.md`**, beside ADR-022's gate-class table — the only change that reaches installed projects. Before spending diligence on any decision: *does the answer change what happens?* (if no, it is not a decision — drop it) and *how bad if it's wrong?* (reversible → decide, act, record; irreversible or wide → full rigor). The triage must cost less than the decision it governs; if answering it needs investigation, that *is* the answer. **Safety gates are never capped by count** — rarity is not irrelevance.

### Changed

- **The byte budget is demoted from design constraint to reported drift signal.** ADR-021's per-command cap (24,960) and 400-line tripwire still compute and still name every violator with its overage; only their authority is removed. `eval-leanness.py`'s cap had shipped non-blocking for a *circumstantial* reason — "blocking once a future decision converts the remaining commands." That decision came and went the other way, so the demotion is now recorded as permanent, with a guard: never flipped to blocking without a recorded derivation linking the threshold to measured harm.
- **ADR-021 is `Superseded`**, with reciprocal cross-references and an explicit note on what survives — every measurement, the extraction technique, the `required_skills:` eager-pre-load correction, and the five archived spec contracts as design records.
- **The roadmap's two Phase 10 byte/line success criteria are struck as void**, not deleted, with a postscript stating the goal is *withdrawn, not merely unmet*.

### Why

The goal is economy of *steps and ruminations to reach exit criteria*, especially as autonomy grows. Bytes measure file size. Where the two diverge, bytes point the wrong way: extraction cut `implement-story`'s floor 35.9% **while adding eight decision points, five of which fire unconditionally and buy nothing**. No byte instrument can see that trade — it counts what is loaded, never what must be decided.

Replacing bytes with a step or decision-count threshold was attempted and abandoned. Inlining the five dead reads would raise the floor 17,376 B on every run to save 4,750 on the worst run — about 3,475 bytes of permanent floor per decision removed. Pricing that needs an exchange rate that is not merely unmeasured but **not a stable quantity**: a decision's cost is a function of its stakes. There is no denominator making a load-a-skill decision commensurable with a merge-to-main decision.

Writ therefore has **no mechanically enforced efficiency constraint** as of this release. That is a deliberate cost, not an oversight — an unenforceable true rule was judged better than an enforceable wrong one. Reviewed 2026-11-11 alongside ADR-021 and the `required_skills:` trigger.

## [0.30.1] - 2026-08-12

**The same bug, one layer up.** v0.30.0 shipped a fix for a vocabulary that was declared and referenced nowhere. Two questions about that release — *why wasn't the completed spec archived?* and *why are never-executed specs in the archive?* — found the identical defect in `spec-status.py`, the file v0.30.0's spec had explicitly scoped out as "already correct."

### Fixed

- **The spec status vocabulary was decorative.** `spec-status.py` matched `Closed` as a **bare prefix**, so any subtype passed silently — which is how `Closed — Not Implemented` accumulated across five specs while `.writ/docs/spec-lifecycle.md` still instructed authors not to introduce a fourth prefix. Nothing compared the doc to the detector because nothing could. `CANONICAL_STATUS_HEADS` is now declared in code, `spec-status.py validate` reports any non-canonical head, and the new `spec-vocabulary` eval check asserts doc/script agreement. **Detection stays tolerant** — an off-vocabulary value is still complete-family, so enforcement never silently reclassifies an existing spec or strands it out of the archive.
- **`/release`'s post-merge archival hook was structurally blind to Writ's own commit convention.** It fed the resolver `messageHeadline` only, while Writ commits carry the spec path in the *body* (`Story N of .writ/specs/<id>`) — so it could match only when a branch name happened to contain the spec id. It had fired **exactly once** (`5a9a2d2`, PR #33) against 40+ archived specs; every other spec was swept by hand. The hook now feeds headline **and** body, verified on the case that exposed it.

### Added

- **`spec-status.py validate`** — reports every spec whose status head is off-vocabulary, scanning `archive/` as well, since an archived spec's status is the permanent record of *how* it ended and archived specs are most of the corpus. Never mutates; separates a missing header (a documented, intentional state) from actual drift.
- **`Closed — Not Implemented` as a canonical fourth value.** It carries what `Abandoned` does not: the decision was made *on evidence gathered after the spec was written* — a measured pilot, a changed premise, a subsuming spec — rather than the work lapsing.
- **`spec-vocabulary` eval check** with a **mutation proof**: an off-vocabulary value is injected into a disposable fixture and must be reported. A validator nothing has ever seen fail is decorative in exactly the way this release exists to fix, so a clean `ok: true` was not accepted as evidence on its own.

### Changed

- **Both layers now use the same words.** The phase-layer enum `closed_unimplemented` is renamed **`closed_not_implemented`** to match the spec-layer prose, which is the incumbent across five specs. Live surfaces only — the v0.30.0 changelog entry, the refresh log, the archived spec, and the source issue are historical records of what shipped and are left intact. `phase-execution-v2` stays at schema version 2; read-tolerance means a state file carrying the old value still reports.
- `.writ/docs/spec-lifecycle.md` documents the enforcement mechanism and the spec ↔ phase layer mapping, and no longer forbids the prefix five specs already used.

## [0.30.0] - 2026-08-12

**Closure by Decision** — Writ could record that work was *completed*, but not that it was deliberately *never built*. Both layers that needed the distinction got it: the spec archive ledger now carries terminal status, and `phase-execution-v2` gains a `closed_unimplemented` state written by a new `close-spec` reducer subcommand. The gap was found by `/refresh-command`, which rejected it as out of its own scope and filed it instead — the loop closing on itself. `/status` no longer reports a finished phase as five specs of work in flight.

### Added

- **`closed_unimplemented` and `close-spec`** — a terminal status for a spec a maintainer decided against, distinct from `failed`/`quarantined` (nothing failed) and `skipped_blocked` (nothing blocked it). `close-spec --reason` is mandatory because the phase report is obliged to print it; the reason is validated before the state file is read and before any git call, so a refused closure leaves the file byte-identical. Mid-run closure frees the lane worktree but **retains** the lane branch under `writ/phase/…` — `writ/quarantine/…` asserts a failure that did not happen.
- **`phase-closure` eval check** — `scripts/eval-phase-closure.py`, 39 disposable-repository scenarios plus 10 static contract assertions. Its bypass detector walks the AST rather than grepping: a line-based check found 5 of 8 status-mutation sites and missed every `record.update({"status": …})` form.
- **Terminal status on the archive ledger line** — a closed spec's ledger entry records *how* it ended, not just that it did. All 13 Phase 10 specs swept, roadmap glyphs normalized.
- **`safe-refactor-loop`'s checkpoint is now executable.** It previously said "note the current clean git state so a revert is one step" — an assumption, not an instruction. It now captures the commit as the revert target and asserts a clean tree at the top of *every* iteration. Step 4's red branch reverts to that target including files the change created; without it a reverted module split leaves untracked files behind and the next checkpoint stops on the loop's own leftovers.

### Changed

- **`SPEC_STATUSES` is load-bearing rather than documentary.** It was declared and referenced nowhere — no validation, no membership test — so adding a value to it would have changed zero behaviour. Every spec-status write now routes through one `_set_status` guard, and `cmd_progress` seeds its counts from the same set so the two cannot drift again. Validation is on **write** only: a status written by a newer reducer must still report, never crash, or the schema's forward-compatibility promise breaks.
- **`blockedBy` now means "upstream reached a terminal status without delivering"** — a quarantine *or* a closure — because closure cascades through `skipped_blocked`. Left implicit this would mislead, so `progress` reports the cause per blocked spec and both the schema doc and `/status` require naming it. The cascade skips dependents already in a terminal status; quarantine cascades unconditionally, but closure must not, or closing a spec would flip an `integrated` dependent and discard its merge commit.
- **`/implement-phase` exit criterion 1 admits `closed_unimplemented`,** and its completion report carries a **mandatory** "Closed by decision" section. A phase may report `COMPLETE` with closed specs only because that section names what was dropped and why; omitting it would make the verdict a false claim of delivered scope.
- **`/implement-phase` refreshed with three amendments evidenced by two live runs** — phase branches must not be named `writ/phase/{id}` (every `create-lane` fails on a git ref D/F conflict against the lane namespace); a lane brief seeds context and never new scope (one run's out-of-scope brief edit silently invalidated a UAT plan already generated for an earlier spec); and a truncated subagent report is indistinguishable from a completed one unless checked — four of five reports were dropped in a single run.

### Fixed

- **`challenge_required` was written by the reducer but absent from both the status vocabulary and the progress counts.** It had been uncounted since the status was introduced; enforcement would have started rejecting a write the reducer already performed.
- **The live Phase 10b state reported five closed specs as `pending`.** `progress` now reports `pending: 0, closed_unimplemented: 5, integrated: 2`, each closure carrying the measured evidence that closed it, with `reconcile` consistent and no `Attention` attributable to the closures.

## [0.29.0] - 2026-08-12

**Component Contract, Bounded Loops & a Governor That Bites** — every command and agent now declares the problem it addresses, the outcome it produces, and machine-checkable exit criteria; every loop declares a bound calibrated against a recorded run; and the contract checks are enforced as blocking findings rather than advisory warnings. Phase 10's token half was measured, found to be largely an artefact of the wrong metric, and stopped after one conversion — the evidence is recorded rather than the goal restated.

### Added

- **Component contract (ADR-020)** — `problem:` / `outcome:` / `exit_criteria:` in all 31 commands' frontmatter and all 7 agents' config blocks; `## Completion` in all 31 commands (was 13). 94 criteria, authored against a swap test and a restatement test rather than templated. `.writ/docs/component-contract.md` documents the schema; `/new-command` now mandates it.
- **Loop bounds** — `loop.max_iterations` + `on_exhaustion` on the five loop-bearing commands (was 0 of 5), each citing the run it was calibrated against *with its evidence quality stated in-file*. `scripts/eval-loop-bounds.py` enforces correctness across 38 scenarios and cross-reads `phase-state.py`'s `attempts < 2` guard, so a declaration cannot drift from the code it transcribes.
- **Autonomy gate classes (ADR-022)** — five-row gate-class table plus a two-condition reversibility precondition in `commands/_preamble.md`.
- **`scripts/measure-invocation.py`** — per-invocation load measurement. Reports floor (base + command + eagerly declared skills) and ceiling (plus inline-read skills) separately, flags hoisted reads, and labels tokens an estimate rather than a measurement. Writ ships no tokenizer, so the ratio is recorded and overridable rather than asserted.
- **Governor enforcement** — four contract checks flipped to blocking `structural`, proven by mutation. An absolute per-invocation byte budget ships measured and non-blocking, naming every over-budget command. `MAX_SKILLS` re-derived 12 → 45. `contract_compliance`, `required_skills_declarations` and `inline_skill_reads` now reach the eval report.
- **Eight extracted skills** from `commands/implement-story.md`, loaded by inline `Read` at the point of need.
- **`/refactor` dirty-tree guard** — `Step 1.1b` HALTs before any mutation, mirroring `/revert`'s discipline, with a `--dry-run` exemption and a `git ls-files --error-unmatch` rule so an untracked `--dead-code` target is reported rather than deleted.

### Changed

- **`commands/implement-story.md` 52,709 → 24,837 bytes** (989 → 340 lines) with zero behavioural drift, verified across a 281-row inventory with 75 literals machine-checked.
- **`check_length`'s command limit 2000 → 400, and non-binding.** Bytes-per-line varies 2.6x across commands, so a line cap selects the wrong files — it misses `implement-phase`, the densest file in the repo.
- **The command byte budget is pinned by decision, not derived.** As a live derivation it had a perverse incentive: growing `system-instructions.md` — the most expensive surface, paid on every invocation — would have *raised* every command's allowance. `BASE_BYTE_CAP` now governs the base directly and tighter.

### Fixed

- **The leanness `justification` field silenced a whole surface at any magnitude, forever.** Read once per surface outside the metric loop, it skipped both `lines` and `chars` on every future run, while the warning's own remediation told you to write one and then run the command that erases it. Justifications are now per-metric and bound to a recorded ceiling.
- **ADR-020's premise was false.** `new-command.md` never mandated `## Completion`; it was an emergent convention in 13 files. Amended — the contract was *missing*, not unenforced.
- **`required_skills:` adoption reversed.** Its 2026-08-03 review resolved *revisit → adopt* on one named future consumer, which then evaluated the mechanism and did not adopt it: the field is an eager pre-load, so extraction under it moves bytes into the floor every invocation pays. Corrected in `system-instructions.md`, all three adapters and `.writ/docs/skills.md`; review trigger restored to 2026-11-11.
- Stale root-contract claims retired — the false *"commands have no frontmatter (verified 0/31 files)"* (32/32 carry it), `model_tier` negative ordinal offsets deprecated, `.writ/manifest.yaml` reconciled to 0.28.0, `.writ/product/decisions.md` deprecated with its "Override Priority: Highest" precedence claim removed.

### Measured, and not what was assumed

- **The token alarm was largely a measurement artefact.** `commands/` measured 560,772 chars — a directory no invocation loads. The worst *real* invocation is 77,669 bytes (~19.4k tokens), 7.2x smaller, and 24,960 of it is a shared base no restructuring reduces.
- **Progressive disclosure costs ~1,017 bytes of overhead per extracted skill.** The pilot removed 27,872 bytes from a command and added 36,005 as 8 skills. Floor fell 35.9%; the worst path rose 9.7%. **Five sibling specs were closed unimplemented on this evidence**, contracts kept intact as the design record.
- **Loading is genuinely lazy** — verified by a live `/implement-story` run. Eight applicable skills read at their own step; the inapplicable one never opened. The caveat stands: laziness is a convention the command states, not a mechanism that enforces it.
- **`per_surface.commands.chars` did not drop.** Phase 10's headline token criterion is unmet, and Phase 10 closes `PARTIALLY COMPLETE`.

## [0.28.0] - 2026-08-10

**Full Install Fanout & Post-Merge Archival** — installed projects now receive the complete Writ runtime surface (all command-invoked scripts and upstream reference docs) on install and update, not just `recommend-state.py`. `/release` can also auto-archive a spec immediately after its PR merges, when the resolver finds an unambiguous match.

### Added

- **Full runtime fanout on install/update** — `install.sh`, `update.sh`, `unlink.sh`, and `/update-writ` three-way overlay all shippable runtime scripts (`story-context.py`, `spec-deps.py`, `phase-state.py`, `lint-skill.sh`, `gen-skill.sh`, and 10 others) plus upstream `.writ/docs/*.md` reference docs; lifecycle installers, eval tooling, and internal modules are excluded ([PR #34](https://github.com/sellke/writ/pull/34))
- **Post-merge archival hook** — `/release` Step 1.3c resolves the merged PR's spec via `scripts/resolve-spec-reference.py` and calls `scripts/archive-sweep.py archive-one` when unambiguous; silent no-op on miss or ambiguity ([spec: 2026-08-04-post-merge-archival-hook](.writ/specs/archive/2026-08-04-post-merge-archival-hook/spec.md))
- **`scripts/resolve-spec-reference.py`** — shared branch+commit resolver for `/ship` Spec Reference and `/release` archival hook ([Story 1](.writ/specs/archive/2026-08-04-post-merge-archival-hook/user-stories/story-1-shared-spec-reference-resolution.md))
- **`archive-sweep.py archive-one`** — single-spec archive entry point with complete-family, collision, and ledger checks ([Story 2](.writ/specs/archive/2026-08-04-post-merge-archival-hook/user-stories/story-2-single-spec-archive-entry-point.md))

### Changed

- Lifecycle scripts use shared `overlay_scan_flat_dir` with `is_shippable_script` exclusion filter instead of hardcoded `recommend-state.py` + one doc paths

### Internal

- Archived completed specs: `2026-08-04-post-merge-archival-hook`, `2026-08-04-spec-lifecycle-archival`
- Eval coverage for post-merge archival hook, spec-reference resolver, and archive-one CLI boundary

## [0.27.0] - 2026-08-04

**Status-Alone Archive Eligibility** — amends the archive lifecycle shipped in 0.26.0: eligibility no longer requires a knowledge-evidence citation alongside a complete-family status. In practice the two-signal bar left 36 of 39 completed specs stranded in the active directory, defeating the point of the archival feature. Knowledge evidence is still recorded per-spec in the ledger, but as enrichment, not a gate.

### Changed

- **Archive eligibility is status-alone** — `scripts/archive-sweep.py` now archives any complete-family spec (`Complete`, `Completed ✅`, `Closed — Abandoned`, `Closed — Cancelled`) regardless of knowledge-evidence citations; the ledger records `"no knowledge evidence yet"` instead of skipping the spec ([Story 2 amendment](.writ/specs/2026-08-04-spec-lifecycle-archival/user-stories/story-2-archive-sweep-mechanism.md)).

### Fixed

- Three eval checks (`autonomy-governance`, `recommended-spec-implementation`, `supersession-writeback`) hardcoded active paths for governance-critical specs and reported 14 false-positive findings once the wider re-sweep archived those specs. Added `resolve_spec_path()` to `scripts/eval.sh` so checks that assert content inside a specific spec look in both `.writ/specs/` and `.writ/specs/archive/`.

### Internal

- Re-ran the archive sweep under the amended rule: 36 additional complete-family specs moved to `.writ/specs/archive/<name>/` via `git mv`, `LEDGER.md` gained 36 entries ([Story 6 second run](.writ/specs/2026-08-04-spec-lifecycle-archival/user-stories/story-6-dogfood-sweep.md)).
- Documents `scripts/publish-writ-runtime.sh` in `commands/release.md` — swaps in a minimal `scripts/writ-runtime-readme.md` for `npm publish` only, since npm always bundles the root `README.md` regardless of the `files` array.
- Removed 13 stale issue files under `.writ/issues/` resolved by prior work.

## [0.26.0] - 2026-08-04

**Spec Lifecycle & Archival** — fixes a spec-status detection bug that silently misclassified 27 of 39 real specs (bold `**Status:**` headers never matched the old literal `grep -q "Status: Complete"`), then builds an evidence-gated archive lifecycle on top of the fix: specs that are both Complete and cited by `.writ/knowledge/` evidence move to `.writ/specs/archive/<name>/` via `git mv`, excluded from every existing command's scan by glob depth alone — no command-suite changes required. Dogfooded against this repo's own 40-spec corpus.

### Added

- **Format-tolerant spec-status detection** — `scripts/spec-status.py` recognizes bold and unbold `Status:` headers and all complete-family values (`Complete`, `Completed ✅`, `Closed — Abandoned`), with a conservative not-complete default for missing headers ([Story 1](.writ/specs/2026-08-04-spec-lifecycle-archival/user-stories/story-1-status-detection-fix.md)).
- **Evidence-gated archive sweep** — new `/status --archive` flag (`scripts/archive-sweep.py`) moves specs that are both Complete and cited by `.writ/knowledge/` `related_artifacts` to `.writ/specs/archive/<name>/`, with a committed `LEDGER.md` audit trail and idempotent re-runs ([Story 2](.writ/specs/2026-08-04-spec-lifecycle-archival/user-stories/story-2-archive-sweep-mechanism.md)).
- **Spec lifecycle documentation** — `.writ/docs/spec-lifecycle.md` records the status vocabulary, archive convention, and the single-level-glob-depth invariant that makes archival "free" for the rest of the command suite ([Story 3](.writ/specs/2026-08-04-spec-lifecycle-archival/user-stories/story-3-lifecycle-documentation.md)).
- **`.cursorindexingignore` scaffolding** — `install.sh` seeds `.writ/specs/archive/**` exclusion at the project root, install-once, across all platforms ([Story 4](.writ/specs/2026-08-04-spec-lifecycle-archival/user-stories/story-4-cursorindexingignore-scaffolding.md)).
- **Supersession banner convention** — `Amends:`/`Extends:` declarations now write back a `Superseded by:` reverse pointer via `scripts/supersession-writeback.py`, wired into `/create-spec` and `/edit-spec` ([Story 5](.writ/specs/2026-08-04-spec-lifecycle-archival/user-stories/story-5-supersession-banner-convention.md)).

### Fixed

- `implement-spec.md`'s spec-selection listing didn't require `spec.md` presence, which could have surfaced the newly-real `archive/` folder as a bogus selectable spec — caught during the real dogfood run against this repo's own corpus ([Story 6](.writ/specs/2026-08-04-spec-lifecycle-archival/user-stories/story-6-dogfood-sweep.md)).
- `spec.md`'s own status header was stuck at "Not Started" despite all 6 stories being complete — caught by a post-implementation `/verify-spec` pass.

### Internal

- Dogfooded the archive sweep against this repo's real 40-spec corpus: 3 specs archived (`2026-03-27-context-engine`, `2026-04-24-phase4-production-grade-substrate`, `2026-07-18-artifact-integrity-handshake`).
- README documents the context assembler, cuts posturing taglines.

## [0.25.0] - 2026-08-04

**Deterministic Story Substrate** — moves Writ's two highest-consequence agent-interpreted pipeline steps to program: the story-dependency graph is now validated by a blocking pre-execution gate before `/implement-spec` computes parallel worktree batches, and context-hint resolution collapses from three drifting implementations (docs prose, orchestrator prose, a measurement-only function) into one deterministic, budget-enforced assembler.

### Added

- **Story graph validator** — `scripts/story-deps.py` blocks `/implement-spec` before batch computation on any of five invalid-graph classes (cycle, self-reference, missing/duplicate reference, malformed header), naming the affected story and exact diagnostic; `recommend-state.py`'s duplicate DFS implementation retired in favor of the shared module ([Story 1](.writ/specs/2026-08-03-deterministic-story-substrate/user-stories/story-1-story-graph-validator.md)).
- **Deterministic context assembler** — `scripts/story-context.py` resolves `## Context for Agents` hints (bracketed and extended reference forms) into a structured JSON payload with per-category byte counts; every failure mode degrades toward `spec-lite.md` rather than raising ([Story 2](.writ/specs/2026-08-03-deterministic-story-substrate/user-stories/story-2-context-assembler.md)).
- **Empirically derived `fetched_context` budget** — 21,000 bytes, set at 2x the measured max across all 170 stories in the corpus (compensating for a known heading-mismatch undercount); over-budget content truncates by relevance, warns, never blocks ([Story 3](.writ/specs/2026-08-03-deterministic-story-substrate/user-stories/story-3-derived-context-budget.md)).
- **Command discoverability** — every command in `commands/` now carries `name`/`description` YAML frontmatter, matching the convention skills already use.

### Changed

- `/implement-story` Step 2's ~50-line prose context-hint parser is replaced by a single assembler invocation; `.writ/docs/context-hint-format.md` now points at the script as the executable contract instead of restating the algorithm ([Story 4](.writ/specs/2026-08-03-deterministic-story-substrate/user-stories/story-4-prose-consolidation.md)).
- `tdd-cycle` skill promoted `candidate` → `proven` (3 cited consumers, crossing ADR-014's threshold); lifecycle evidence refreshed on 4 other candidate skills.
- `CLAUDE.md` architecture section condensed; documents the `agents/` (docs) vs `claude-code/agents/` (loadable definitions) split.

### Fixed

- Path-traversal vulnerability in the context assembler's extended-reference file resolution — caught and fixed during Story 2's own review cycle before ever shipping.
- `claude-code/agents/writ-tester.md` model pinned to `sonnet` (was drifting on `inherit`).
- Two malformed `Dependencies:` headers (prose `none` instead of the required bracket `[]`) caught by this release's spec-validation gate — `2026-08-03-deterministic-story-substrate` and the previously-shipped `2026-07-26-leanness-instrumentation`.

### Internal

- `scripts/` surface grew ~3,176 lines, justified in `.writ/leanness-baseline.json` (Business Rule 8 — moving hint-budget logic from unmeasured prose into measured, tested code); `commands/`/`skills/` growth from the frontmatter/lifecycle batch justified and reseeded.
- Two comparative research analyses added (`writ-vs-code-captain`, `writ-vs-openspec`); one improvement issue filed (structured ceremony-skip marker) and deliberately scoped out of this release.

## [0.24.0] - 2026-07-26

**Full-Surface Leanness Measurement & Coverage Guard** — closes the blind spot that let `scripts/`, the largest surface in the framework, go entirely unmeasured by the Tier A leanness tripwire (32% actual product coverage behind an appearance of full coverage). Rewrites the measurement registry to cover the entire product surface, adds a hard-FAIL coverage guard against future blind spots, introduces a static `story_context_bytes` proxy metric, and replaces percentage growth tolerance with a per-surface reduction ratchet.

### Added

- **Full-surface measurement** — registry-driven `compute_metrics()` now measures `commands/`, `agents/`, `skills/`, `adapters/`, `scripts/`, and `system-instructions.md` (previously commands-only); new `per_surface`, `total_product_lines`/`total_product_chars`, and `writ_workspace_lines` metrics, with legacy keys retained for zero-break Tier B continuity ([Story 1](.writ/specs/2026-07-26-leanness-instrumentation/user-stories/story-1-full-surface-measurement.md)).
- **Coverage guard** — `check_coverage()` hard-FAILs on any top-level repo entry that is neither in the registry nor explicitly declared out of scope, closing the exact blind spot that let `scripts/` go unmeasured across two prior audit cycles ([Story 2](.writ/specs/2026-07-26-leanness-instrumentation/user-stories/story-2-coverage-guard.md)).
- **`story_context_bytes`** — a static, deterministic proxy metric for what `implement-story` declares it loads for a full-pipeline story, explicitly labeled as declared load, never consumed tokens ([Story 3](.writ/specs/2026-07-26-leanness-instrumentation/user-stories/story-3-story-context-bytes.md)).
- **Reduction ratchet** — replaces the old percentage growth tolerance: per-surface baseline comparison where decreases are silent, justified increases are silent (via a `justification` field), and unjustified increases warn ([Story 4](.writ/specs/2026-07-26-leanness-instrumentation/user-stories/story-4-reduction-ratchet.md), [ADR-019](.writ/decision-records/adr-019-full-surface-leanness-measurement.md)).

### Fixed

- Coverage guard no longer flags `eval.sh`'s own `--report=` output file as an unmeasured surface — caught by CI on the PR's first real run and fixed before merge.

### Internal

- `scripts/tests/test_eval_leanness.sh`: 5 → 32 assertions.
- `.writ/leanness-baseline.json` migrated to schema 2 (per-surface `lines`/`chars` + `justification`); trend line deliberately reset.
- `.writ/docs/leanness-audit-format.md` updated for the new metric set ([Story 5](.writ/specs/2026-07-26-leanness-instrumentation/user-stories/story-5-adr-and-tier-b.md)).

Zero user-facing surface: dogfooding-only, no `commands/*.md` changes.

## [0.23.0] - 2026-07-19

**Git-Native Provenance & Recovery (Phase 9)** — makes git Writ's durable audit and recovery substrate, and hardens command robustness: a `refs/notes/writ` audit channel, logical-unit `/revert`, and an Artifact Integrity handshake without a new `.writ/index.md`.

### Added

- **Git-notes audit channel** — `/ship` attaches a spec/phase audit digest to the landed base-branch commit under `refs/notes/writ`; `/release` attaches a version rollup; install/update configure fetch/push refspecs; default-on with clean `writ.auditNotes=false` opt-out; `/status` surfaces the latest note ([ADR-017](.writ/decision-records/adr-017-git-notes-audit-channel.md), [format](.writ/docs/git-notes-audit-format.md)).
- **`/revert`** — logical-unit revert (story|spec) via layered commit resolver (`scripts/revert-resolve.py`: recorded SHA → `/ship` `Ref:` footer → phase-state → confirmed ghost-commit match), safe `git revert` by default, and Writ artifact restoration (status, WWB, drift log, `context.md`).
- **Artifact Integrity handshake** — standing rule in `commands/_preamble.md` (required → HALT + bounded repair; optional → warn+degrade); `## Artifact Map` in regenerated `.writ/context.md`; Required Artifacts blocks on seven high-traffic commands; eval index-guard against `.writ/index.md`.

### Internal

- Eval Tier 1: `git-notes-audit` (26/26), `revert` (23/23), `artifact-integrity` (19/19); full suite green at land.
- Reserved [ADR-018](.writ/decision-records/adr-018-third-party-skill-trust-model.md) (third-party skill trust) — documented, not activated this release.

## [0.22.0] - 2026-07-18

**Model-Tier Delegation** — a portable `model_tier` convention where agents carry an enforceable tier (`orchestration` | `capability`), resolved per-platform via native relative primitives, while skills and commands carry advisory-only tier metadata. Corrects the originating issue's skill-carrier framing: the tier lives at the agent spawn boundary, the only place Writ passes a `model` parameter. Ships with zero behavioral regression — every agent resolves to the same concrete model it runs today.

### Added

- **`model_tier` convention** — two named tiers (`orchestration` → anchor/`inherit`, `capability` → floor/`fast`), documented in `system-instructions.md` and its byte-identical `cursor/writ.mdc` mirror: enforcement boundary (agents enforced; commands/skills advisory only), carrier-per-file-type, schema, graceful degradation, and a reserved ordinal-offset form for a future finer-grained resolver ([ADR-016](.writ/decision-records/adr-016-model-tier-delegation.md)).
- **Agent adoption** — all 7 agents (`agents/*.md` + `.writ/manifest.yaml`) declare an explicit `model_tier`, mapped from today's `model:` settings with no change to the resolved concrete model.
- **Adapter resolution tables** — `adapters/cursor.md`, `adapters/codex.md`, `adapters/openclaw.md`, and `adapters/claude-code.md` each document a tier → native-resolution table and a warn-and-fall-back graceful-degradation rule.
- **Authoring + lint integration** — `/new-skill` scaffolds an advisory `model_tier:` frontmatter field; `/new-command` documents an advisory `model_tier` prose note (commands have no frontmatter mechanism); `scripts/lint-skill.sh` validates tier values in both shapes.
- **`.writ/docs/model-tiers.md`** — canonical user-facing explainer, referenced from `README.md` and `AGENTS.md`.

## [0.21.1] - 2026-07-18

**Housekeeping** — README and `/status` reconciled with shipped reality; the workspace ledger swept clean.

### Fixed

- **`/status` command allowlist reconciled** — added `/new-skill`, `/create-uat-plan`, and `/knowledge` to both allowlist locations, so `/status` can suggest every command that actually exists in `commands/*.md`.

### Changed

- **README brought current with v0.21.0 state** — all six live skills cataloged with descriptions, the two-command `--recommend` policy summarized with per-command annotations ([ADR-013](.writ/decision-records/adr-013-recommended-autonomous-delivery.md)), native-memory interop noted, the OpenClaw adapter added to Platform Support, the command count corrected to 30, and `uat-plan.md` / `recommendation-log.md` shown in the spec-package tree.

### Internal

- Workspace ledger reconciled: 9 stale spec headers set to terminal states with commit-level evidence (`infrastructure-command-refinement` closed as Abandoned — its targets left the suite), all 7 stale issues triaged (5 closed with evidence and deleted, 1 parked to the roadmap parking lot, 1 kept open), completed execution state purged from `.writ/state/`, and `.writ/context.md` regenerated.

## [0.21.0] - 2026-07-17

**Recommend Redistribution** — `--recommend` moves to the right seams. Experience showed a single command carrying one spec all the way through a production-approval boundary was the wrong first cut; per [ADR-013 (revised 2026-07-17)](.writ/decision-records/adr-013-recommended-autonomous-delivery.md), evidence-backed autonomy now lives on exactly two commands, and neither merges, opens PRs, nor releases — production stays a human decision.

### Added

- **`/implement-phase --recommend`** — the sole end-to-end autonomous loop: auto-authors missing specs (via `/create-spec --recommend`), auto-accepts its decomposition and execution-plan confirmations, and runs `/implement-spec` per spec through the existing isolated-lane flow. Terminal scope unchanged: honest completion report with manual UAT handoff.

### Changed

- **`/create-spec --recommend` authors and stops.** It autonomously runs contract-first discovery, auto-adopts the evidence-backed contract lock, story decomposition, sub-spec set, and visual-reference default — recording each material decision in `recommendation-log.md` — then delivers the locked, validated package without implementing.
- **`/implement-spec` is a plain execute command** — no confirmation gate, no flag. Invoking it runs the plan.
- **ADR-013 rewritten as a single coherent decision** — the current two-command policy stated directly, with the original single-spec shape recorded under Rejected Alternatives and Revision History. Policy (`system-instructions.md`, `cursor/writ.mdc`, `commands/_preamble.md`), product (mission, mission-lite, roadmap), and adapter surfaces reconciled to match.

### Removed

- **`--recommend` from `/implement-spec`, `/ship`, and `/create-uat-plan`.** The autonomous staging → production-approval flow is deferred ("bigger loops later"); its machinery (`scripts/recommend-state.py`, `.writ/docs/recommended-delivery-state-format.md`) is kept dormant as the preserved design — still eval-guarded, not deleted.

### Internal

- **Eval falsifiability gate reconciled in the same change:** `autonomy-governance` repointed to the revised policy literals with regression forbids; `recommended-spec-implementation` static assertions reconciled to the two-command model (162/162 scenarios, 16/16 static); `recommended-staging` redirected to guard only the dormant machinery plus an adapter merge-forbid (60/60 scenarios). Full suite green — 0 findings.
- `commands/_preamble.md` trimmed to 79 lines (within the 80-line eval limit).

## [0.20.1] - 2026-07-11

Internal eval robustness patch. Hardens the `recommended-spec-implementation` check against a pathological subprocess-spawn cost that read as a hang under x86_64 Python via Rosetta, and clears a Python 3.13+ deprecation warning. No user-facing feature or command changes.

### Fixed

- **Eval Python 3.13+ compatibility.** `scripts/eval-refresh-evidence.py` passes `maxsplit` to `re.split` by keyword, clearing a `DeprecationWarning` surfaced under native arm64 Python 3.14.

### Internal

- **Eval fixture-template reuse.** The `recommended-spec-implementation` check builds its git fixture repo once and `copytree`s it per fixture across both Python phases (`scripts/eval.sh`, `scripts/eval-recommend-state-adversarial.py`), cutting fixture-setup subprocess spawns (`git init` 40→3, `git config` 80→6) with all 36/36 static assertions still passing. Root cause traced to aggregate cross-arch spawn cost, not git or the helper — see [the improvement issue](.writ/issues/improvements/2026-07-11-eval-recommended-spec-spawn-heaviness.md).
- **Eval progress heartbeats.** The check emits stderr progress markers (fixture-template build, sandbox source build, per-platform install/update/unlink, adversarial suite) so a slow run is visibly progressing rather than looking hung.

## [0.20.0] - 2026-07-11

**Phase 8 (Memory Interop)** completes the 2026 harness-audit roadmap — Writ's markdown stays canonical while external memory layers become documented, optional indexes. Ships alongside two self-governance features: **Leanness Guardian** (the framework audits its own weight) and **Product Reconciliation** (verify/revise the product layer, closing the gap that only specs previously had).

### Added

- **Memory Interop — GBrain compatibility.** A new `gbrain-interop` skill plus `.writ/docs/gbrain-recipe.md` let a GBrain-equipped project register `.writ/` as a source (markdown-canonical routing, artifact→page mapping, graceful absence when no brain is installed) — grounded in GBrain's real interface, zero new Writ infrastructure.
- **Native-memory guidance per adapter.** All four adapters (Cursor, Claude Code, Codex, OpenClaw) document what belongs in native memory (session prefs, trivia) vs. the reviewable ledger (negotiated decisions, conventions, lessons), backed by a `memory-interop` eval check.
- **Leanness Guardian.** A Tier A eval tripwire (aggregate-weight + registry-parity) and a Tier B audit ritual let Writ govern its own growth, per [ADR-015](.writ/decision-records/adr-015-leanness-self-governance.md).
- **Product Reconciliation.** `/verify-spec --product` (a P1–P4 consistency lint over `.writ/product/`), `/plan-product --reconcile` (a targeted revision posture), and a read-only `/retro` product-drift nudge — the product-layer equivalent of spec verify/revise.

### Changed

- **Product docs reconciled with reality.** Mission, roadmap, and context realigned; Phase 8 marked implemented across all product docs (first dogfood output of `/plan-product --reconcile`).

### Internal

- **Two Tier 1 eval checks added** — `memory-interop` and `leanness` — both green on CI.

## [0.19.0] - 2026-07-11

Two phases ship together: **Phase 6 (Autonomy Ceiling)** — supervised multi-spec execution replacing the Ralph loop — and **Phase 7 (Compounding Layer)** — making Writ's self-improvement falsifiable and its skills primitive adopted.

### Added

- **Skill lifecycle.** Every skill carries a lifecycle state — `candidate` → `proven` → `promoted` — with supporting evidence in frontmatter. The boundary lint and `eval.sh` enforce that a skill's claimed maturity matches its recorded evidence, and the generated catalog renders lifecycle at a glance. See [ADR-014](.writ/decision-records/adr-014-skill-lifecycle.md).
- **Four skills extracted from commands.** `tdd-cycle` (from `/implement-story`'s coding phase), `error-rescue-mapping` (from `/create-spec`), `safe-refactor-loop`, and `code-explanation` are now first-class reusable capabilities instead of logic locked inside a single command — all lint-clean per `scripts/lint-skill.sh`.
- **`/knowledge --consolidate`.** A new mode that merges duplicate knowledge entries, surfaces contradictions for human resolution, and prunes stale ones — non-destructively, with a reviewable diff. Backed by a consolidation reducer, a registered eval check, and a `/retro` nudge to run it.

### Changed

- **Supervised multi-spec execution replaces the loop.** Use `/implement-phase` for multi-spec work: it sequences specs by authoritative cross-spec `Dependencies`, runs each spec in a fresh isolated execution lane (branch + worktree), quarantines terminal failures while independent specs continue, reconciles state read-only on resume, and reports categorical production health. Bounded single-spec autonomy remains separately supported via `/implement-spec --recommend <one-spec>`; multi-spec `/implement-phase --recommend` stays excluded per [ADR-013](.writ/decision-records/adr-013-recommended-autonomous-delivery.md).
- **`/implement-phase` gains a decomposition pre-pass.** When a roadmap phase has unspecced features, the command can propose a spec breakdown — dependency graph, single-writer file ownership, and named seams — for one planning confirmation, then seed `/create-spec` per spec. The phase→specs boundary becomes an explicit, contract-first artifact bound to the current codebase instead of tacit judgment made once at the first `/create-spec`.
- **`/refresh-command` is evidence-bound.** Command refinements now require a cited transcript signal (source transcript, observable signal, affected section). A fixture-driven `refresh-evidence` eval check and a pre-merge acceptance gate keep the refresh log honest; entries dated before `LEARNING_CONTRACT_SINCE = 2026-07-11` are grandfathered.

### Removed

- **Ralph, the autonomous CLI loop, is retired.** The `/ralph` command, `ralph.sh` loop, `PROMPT_build.md` prompt template, and CLI-pipeline/state-format docs are archived under `archive/ralph/` (preserved, not deleted) and removed from command discovery, the generated `SKILL.md` catalog, `.writ/manifest.yaml`, `.writ/docs/config-format.md`, all platform adapters, the README, and `/status` suggestions. See [ADR-012](.writ/decision-records/adr-012-ralph-deprecation.md).
- **`/explain-code` is retired into the `code-explanation` skill.** The capability is preserved as a reusable skill; the standalone command is removed from discovery and the catalog.

### Migration

- **This release does not migrate Ralph state.** There is no compatibility reader for `ralph-*.json`. **Finish or abandon any in-flight `ralph-*.json` run before upgrading**, then drive remaining multi-spec work with `/implement-phase`. The deliberate trade-off is the loss of opaque unbounded execution in exchange for isolation, resumability, and honest evidence.

## [0.18.1] - 2026-05-08

### Fixed

- **Startup update check false positives.** Writ now only recommends `/update-writ` after a copied installation proves upstream is strictly newer than the installed identity, preventing successful upstream reachability checks from triggering unnecessary update prompts.

### Internal

- **Issue backlog captured.** Added tracked issue records for the update-check false positive, spec branch preflight, and Writ business-process pipeline follow-ups.

## [0.18.0] - 2026-05-06

### Added

- **Codex CLI adapter support.** Writ now installs natively for Codex CLI with `adapters/codex.md`, Codex TOML agent translations, `AGENTS.md` Writ-block integration, `.codex/config.toml` seeding, and self-dogfooding `.codex/agents` support.

- **Codex lifecycle script parity.** `install.sh`, `update.sh`, `unlink.sh`, and `uninstall.sh` now understand `--platform codex`, including AGENTS.md merge/removal safeguards, install-once config behavior, and Codex-specific agent parity tooling.

### Changed

- **Lifecycle commands and README now document Codex.** `/update-writ`, `/reinstall-writ`, `/uninstall-writ`, `/refresh-command`, and README platform guidance cover Codex paths, TOML agents, restart expectations, and `.agents/skills/` behavior.

### Internal

- **Codex adapter spec package completed.** Added the completed `.writ/specs/2026-05-06-codex-cli-adapter/` audit trail with smoke evidence, story completion records, and source issue writeback.

## [0.17.0] - 2026-05-04

### Added

- **Skills — the third Writ primitive.** Reusable capability files (`skills/<name>/SKILL.md`) sit alongside commands and agents; commands and agents `Read` skills at the moment they need a tool. Foundation includes manifest schema, root catalog auto-render via `scripts/gen-skill.sh`, install/update fanout with three-way overlay, and boundary lint (`scripts/lint-skill.sh`) enforcing the verb/noun/tool roles per [ADR-009](.writ/decision-records/adr-009-command-agent-skill-boundary.md). All Writ-authored skills set `disable-model-invocation: true` so platforms don't ambient-load them. (Stories 1–3, 7)

- **`/new-skill` command** — three-phase scaffolder (capture → lint → write). Coaches verb-phrase descriptions before writing, runs the boundary lint pre-write, appends manifest entry alphabetically. (Story 6)

- **`/refresh-command --lint-skills`** — lints all `skills/*/SKILL.md` against the ADR-009 boundary; never auto-rewrites skill bodies. New Phase 5 in the standard `/refresh-command` flow. (Story 6)

- **`required_skills:` frontmatter convention** — schema documented across `system-instructions.md`, `cursor/writ.mdc`, and all three platform adapters (`cursor.md`, `claude-code.md`, `openclaw.md`). Reserve-only this release; no agent or command declares it yet. Review trigger: 2026-08-03. (Stories 4, 5)

- **`conventional-commits` skill — first pilot extraction.** Authors Conventional Commits messages (type, scope, summary, body, footers) from a diff; matches the project's existing convention when one exists; covers common anti-patterns. Lint-clean per `scripts/lint-skill.sh`.

- **Documentation surface for skills** — new `.writ/docs/skills.md` (canonical user-facing explainer), README "Three Primitives" + "Skills" sections, AGENTS.md updates, `.writ/docs/self-dogfooding.md` Skills section. (Story 7)

### Changed

- **`/ship`, `/release`, and the coding agent defer commit-format guidance to the `conventional-commits` skill** instead of inlining duplicate format spec. Single source of truth for message grammar; the commands retain orchestration concerns (splitting heuristic, source-mapping table, parsing-direction notes). Coding-agent commits now match `/ship`'s downstream format.

- **Root catalog `SKILL.md`** auto-renders the new "Available Skills" section when the manifest's `skills:` list is non-empty.

- **README refreshed for the new primitive** — "Three Primitives" section reflects the shipped pilot, "Skills" table added (parallel to the Agents table), `/new-skill` row added to "Setup & Lifecycle", command count corrected (30 → 31).

### Internal

- **Self-dogfooding parity for skills** — `.cursor/skills` and `.claude/skills` symlink to repo-root `skills/`, matching the existing pattern for `commands/` and `agents/`. Edits to any skill propagate to all three platforms via symlink.

- **Spec workspace** — `.writ/specs/2026-05-03-skills-foundation/` ships as the audit trail (spec, spec-lite, technical spec, 7 user stories, verification report).

## [0.16.0] - 2026-04-28

### Added

- **Daily Writ update awareness** — startup instructions now define a quiet first-in-session update check that runs before auto-orientation or command workflows, uses a once-per-day `.writ/state/` cache, and points copied installations to `/update-writ` only when an upstream update appears available. ([Daily Story 1], [Daily Story 2], [Daily Story 3])

### Internal

- **Daily update check spec package** — added the completed spec, technical spec, verification checklist, source issue linkage, and What Was Built records for the startup update awareness work.

## [0.15.0] - 2026-04-28

### Added

- **Writ runtime timestamp helper** — added the tiny `@sellke/writ` npm package surface for deterministic `date`, `timestamp`, and compact timestamp output, plus release guidance for public scoped publishing. This is a runtime helper for command metadata and filenames, not a general Writ CLI.

### Changed

- **Date helper references** — active Writ command docs now reference `npx @sellke/writ date` with local system date fallback where package availability should not block work.

## [0.14.0] - 2026-04-26

### Added

- **Knowledge ledger** — `.writ/knowledge/` directory for cross-cutting institutional
  knowledge (decisions, conventions, glossary, lessons), with the `/knowledge` command
  for capture and agent context-loading hooks at task start. Substrate is plain-text
  markdown over a database — see ADR-005. ([Story 1])

- **Spec `owner:` field** — recognized in `spec.md` frontmatter; `/verify-spec` Check 8
  flags missing owners (warning for legacy specs, required for new specs). Supports the
  team-readiness trajectory in ADR-007. ([Story 2])

- **SKILL.md auto-generation** — `.writ/manifest.yaml` is the single source of truth
  for command and agent listings; `scripts/gen-skill.sh` regenerates `SKILL.md` from it
  and CI fails if it drifts (`--check`). ([Story 3])

- **Preamble standing instructions** — `commands/_preamble.md` houses Prime Directive
  recap, knowledge-loading hook, and references convention; every command and agent
  gained a `## References` footer pointing to it. ([Story 4])

- **Eval Tier 1 static checks** — `scripts/eval.sh` runs required-section validation,
  broken-reference detection, length sanity, and anti-sycophancy phrase scanning across
  `.writ/` artifacts. GitHub Actions workflow (`.github/workflows/eval.yml`) enforces
  the gate on every PR and push. ([Story 5])

### Changed

- **Mission reframed** — `mission.md`, `mission-lite.md`, and `roadmap.md` name "code
  and methodology that doesn't degrade as projects, teams, and AI platforms churn
  around them" as Writ's destination, with audience sequencing solo-now → team-forward.
  See ADR-006, ADR-007, ADR-008.

- **Adapter docs** — Cursor, Claude Code, and OpenClaw guides each gained sections
  covering knowledge loading and the preamble convention.

- **`/implement-story` and core agents** — `coding-agent`, `documentation-agent`, and
  `user-story-generator` integrate the knowledge-loading hook directly; all other
  agents and commands carry the `## References` footer.

- **README** — `/knowledge` added to the Planning & Specification table;
  `.writ/knowledge/` and `.writ/eval/` added to the directory tree.

### Internal

- **Decision records** — ADR-005 (knowledge substrate: markdown over database), ADR-006
  (non-degrading destination), ADR-007 (team audience sequencing), ADR-008
  (spec-as-team-contract moat).
- **Spec format doc** — `.writ/docs/spec-format.md` formalizes spec frontmatter
  including the new `owner:` field.
- **Research** — `2026-04-24-writ-vs-gstack-rigor-comparison.md` informs the strategic
  refresh.
- **Phase 4 spec package** — full spec, sub-specs, 5 user stories with relocated
  verification checklists, two verification reports, and a CHANGELOG capturing the
  post-ship contract update.
- **Organic-validation issues** — two issues track Story 1 (knowledge loading on next
  Phase 5 feature) and Story 5 (remote CI gate). Story 5 confirmed in real-time on
  PR #15 (both eval CI runs PASS, ~6-8s).

[Daily Story 1]: .writ/specs/2026-04-28-daily-writ-update-check/user-stories/story-1-startup-protocol.md
[Daily Story 2]: .writ/specs/2026-04-28-daily-writ-update-check/user-stories/story-2-cache-and-detection-contract.md
[Daily Story 3]: .writ/specs/2026-04-28-daily-writ-update-check/user-stories/story-3-verification-and-issue-linkage.md

[Story 1]: .writ/specs/2026-04-24-phase4-production-grade-substrate/user-stories/story-1-knowledge-ledger.md
[Story 2]: .writ/specs/2026-04-24-phase4-production-grade-substrate/user-stories/story-2-spec-owner-field.md
[Story 3]: .writ/specs/2026-04-24-phase4-production-grade-substrate/user-stories/story-3-skill-md-generation.md
[Story 4]: .writ/specs/2026-04-24-phase4-production-grade-substrate/user-stories/story-4-preamble-enforcement.md
[Story 5]: .writ/specs/2026-04-24-phase4-production-grade-substrate/user-stories/story-5-eval-tier-1.md

## [0.13.1] - 2026-04-08

### Added

- **Plan Mode workflow integrity constraint** — Fourth Hard Constraint in Prime Directive: "Never let Plan Mode absorb a command's workflow." Prevents AI platforms from treating planning conversations as deliverables instead of producing documented artifacts. Applied to both `system-instructions.md` and `cursor/writ.mdc`.

- **Per-command Completion sections** — All 9 planning commands (`/create-spec`, `/plan-product`, `/new-command`, `/create-issue`, `/create-adr`, `/create-uat-plan`, `/research`, `/design`, `/edit-spec`) now have `## Completion` sections with concrete artifact requirements, suggested next steps, and terminal constraints prohibiting implementation offers.

- **Adapter Command Workflow Integrity** — Each adapter (Cursor, Claude Code, OpenClaw) has a `## Command Workflow Integrity` section naming its platform-specific tendency and countermeasure. `/prototype` signposted as escape valve for users who want fast implementation.

## [0.13.0] - 2026-04-02

### Added

- **Writ lifecycle management commands** — `/update-writ` (interactive update with per-file customization control), `/reinstall-writ` (full removal + fresh install), `/uninstall-writ` (remove platform files, preserve `.writ/`). Supports Cursor and Claude Code platforms. Codex and OpenClaw deferred to future work.
- **`scripts/uninstall.sh`** — Non-interactive terminal counterpart to `/uninstall-writ` with `--dry-run`, `--no-commit`, `--platform`, and `--include-writ` flags.

### Changed

- **README platform support** — Removed OpenClaw (deferred to future work alongside Codex). Command count updated 27→29. "Setup & Utilities" section renamed to "Setup & Lifecycle" with new lifecycle commands.
- **`/status` command allowlist** — Added `update-writ`, `reinstall-writ`, `uninstall-writ`.

## [0.12.0] - 2026-04-01

### Added

- **Ralph review sub-agent (Phase 2.5)** — Read-only review sub-agent in the Ralph CLI pipeline between validate and commit. Verifies acceptance criteria (per-criterion VERIFIED/UNVERIFIED), code quality, security, and spec drift before marking a story complete. PASS/FAIL/PAUSE contract matching Cursor's Gate 3 review agent. Closes the primary quality parity gap between CLI autonomous execution and supervised `/implement-story`.

- **Review back pressure** — Max 2 fix-and-re-review iterations per story (3 total reviews). Separate from the test/lint fix loop cap (3). Large drift triggers quarantine branching (`ralph/quarantine/{storyKey}`) and escalation to developer via `/ralph status`.

- **Ralph state schema extensions** — `reviewResult` (unknown/passed/failed/paused), `acVerified` ("N/M" format), `quarantineBranch` fields. Iteration log enriched with review data. New escalation types: `drift`, `review`.

### Changed

- **`/ralph status` display** — Completed stories show AC verification count and drift level. Failed stories surface review-specific errors (`review-failed`, `large-drift`) with quarantine branch guidance.
- **Ralph pipeline diagram** — Updated from 4 phases to 5 phases across `commands/ralph.md`, `PROMPT_build.md`, `ralph-cli-pipeline.md`, and `README.md`.
- **Claude Code adapter** — Key differences section updated for review sub-agent, architecture check omission, and sub-agent spawning clarification.
- **Changelog trimmed** — Entries for 0.7.0–0.11.0 archived in GitHub releases.

## [0.6.1] - 2026-03-20

### Fixed

- **`/implement-story` context schema title** — `context.md` schema heading corrected from `# Writ Context` to `# Writ Project Context`, matching the authoritative definition in the technical spec. Eliminates title inconsistency that could cause schema validation or parsing failures.
- **`/implement-story` context regeneration note** — Step 3 preamble now accurately states that `.writ/context.md` is regenerated once at Story Completion (Step 4), not after each gate. The prior wording implied per-gate regeneration that no gate implementation actually performed.

## [0.6.0] - 2026-03-20

### Added

- **Config persistence layer** (`/initialize`, `/ship`, `/release`, `/status`) — `.writ/config.md` as a shared convention store; commands load from it first, fall back to detection, and offer to persist detected values. Eliminates repeated convention re-detection across sessions.
- **Agent iteration caps** (`coding-agent`, `testing-agent`, `/implement-story`) — `MAX_SELF_FIX_ITERATIONS = 3` hard limit; agents emit `STATUS: BLOCKED` after 3 attempts; orchestrator surfaces a repair decision (retry / skip / abort) instead of silently continuing.
- **Spec-lite integrity check** (`/verify-spec`) — Check 9 detects material divergence between `spec-lite.md` and `spec.md`; `--fix` flag (and default auto-fix mode) fully regenerates spec-lite from the authoritative spec.
- **`/status` North Star rewrite** — Reads `.writ/config.md` for instant orientation; surfaces in-flight batch jobs from execution state files; surfaces `/refresh-command --batch` opportunities when 3+ transcripts accumulate; removes all legacy phantom command references.
- **Prototype → spec escalation** (`/prototype`, `/create-spec`) — On scope escalation, `/prototype` actively offers `/create-spec --from-prototype`; the new `--from-prototype` mode reads the current git diff, pre-populates the discovery contract, and marks Story 1 complete.
- **ADR unification** (`/plan-product`, `/create-adr`) — `/plan-product` now outputs foundational decisions as numbered ADR files (ADR-000-series) in `.writ/decision-records/` instead of `decisions.md`; `/create-adr` documents both ADR families and when to use each.
- **`.writ/context.md` auto-loading** (`/implement-story`, `/implement-spec`, `/status`, coding/review/arch-check agents) — Auto-maintained context snapshot (product mission, active spec, recent drift, open issue count); fully regenerated at each gate transition and story completion; loaded as the first context item by all three implementation agents.
- **Issue → spec promotion pipeline** (`/create-issue`, `/create-spec`, `/status`) — `spec_ref` field in issue template; `/create-spec --from-issue [path]` pre-populates the discovery contract from issue fields and writes `spec_ref` back on completion; `/status` surfaces stale untriaged issues (7+ days, no spec_ref).
- **`/refresh-command --batch` mode** — Ingests last N transcripts (default 5, overridable via `--n`); detects friction patterns recurring across 2+ sessions; recurrence-weighted proposals include frequency strings ("Observed in N/M sessions"); `/status` auto-triggers the suggestion when 3+ new transcripts accumulate since the last logged refresh.

## [0.5.0] - 2026-03-19

### Changed

- **Pipeline streamlining** (`/verify-spec`, `/ship`, `/release`) — each command owns one job. `/verify-spec` is a metadata-only diagnostic (checks 1–5 and 8) with default auto-fix; `/ship` skips tests unless `/ship --test`; `/release` runs an inline gate (spec validation, build probes when configured, conditional full test suite via `gh` merge-commit vs `HEAD`) before changelog work. Added `/release --skip-gate`. README command summaries aligned.
- **Migration docs** — `SKILL.md` and `commands/migrate.md` updated for the new flow (no `--pre-deploy` / Trello).

## [0.4.4] - 2026-03-19

### Fixed

- `unlink.sh` crashing with `unbound variable` on bash 3.2 (macOS default) when `DIR_SYMLINKS` array is empty — `set -u` treats `"${arr[@]}"` on an empty array as unbound. Fixed all four array iterations to use the `${arr[@]+"${arr[@]}"}` safe expansion pattern.

## [0.4.3] - 2026-03-19

### Removed

- **Symlink install mode** — `install.sh --link` is no longer offered. Copy mode is the only installation method for external users. Linked installations posed risks around shared mutable state and non-portable `.cursor/` directories.
- Link mode update handler in `update.sh` — now errors with guidance to convert via `unlink.sh`
- README "Link mode (power users)" section and "Copy vs Link" callout

### Added

- `scripts/unlink.sh` — converts existing symlinked Writ installations to independent file copies with manifest rewrite, supporting both per-file and directory-level symlinks
- `/migrate` entry in README command table (was documented in migration section but missing from the table)

### Changed

- `install.sh` retains defensive symlink-removal when it detects an existing linked installation, ensuring a clean conversion to copy mode
- `update.sh` rejects linked installations with a clear error pointing to `unlink.sh`

## [0.4.2] - 2026-03-19

### Fixed

- `install.sh` and `update.sh` `overlay_scan` silently exiting on `set -e` when the last file alphabetically needed an update — `[ "$mode" = "apply" ] && cp ...` returns exit code 1 in preview mode, which became the function's return value and killed the script. Replaced all `[ ... ] && ...` conditionals with `if/fi` blocks. Affected copy-mode install and update on all platforms.

## [0.4.1] - 2026-03-18

### Added

- **README freshness check in `/release`** — new Step 1.3 cross-references `README.md` against the repo before each release, catching silent staleness in command tables, agent tables, pipeline diagrams, and install URLs. Structural drift detection only; semantic accuracy remains a human judgment call.

## [0.4.0] - 2026-03-18

### Changed

- **A-Grade Command Refinement** — 12 commands refined across 4 spec batches, applying the litmus test: every line must teach something non-obvious, set a quality bar, or prevent a specific mistake — or it gets cut. Templates become principles. Net reduction of ~2,700 lines, zero capability lost.
  - `assess-spec` and `edit-spec` — continued core refinement; compressed assessment tables, replaced edit-spec templates with principles (-633 lines)
  - `initialize`, `research`, `create-adr` — utility commands refined ~57%; cut duplicate next-steps blocks, replaced 86-line document template and 155-line ADR template with principles, converted auto-execute research to prerequisite gate
  - `create-issue`, `design`, `prototype` — secondary commands refined ~47%; cut Excalidraw JSON schema and component primitives, rewrote 80-line agent prompt to 25 lines of principles
  - `new-command`, `refactor`, `review`, `retro` — remaining commands refined ~47%; collapsed 5 mode-specific refactor workflows into one principle, cut JSON/markdown templates and bash pseudocode

### Removed

- Verbose templates in all 12 commands — replaced with concise principles the AI can generalize from
- Redundant "AI Implementation Prompt," "Best Practices," "Common Pitfalls," "Future Enhancements," and "Integration Notes" sections across all refined commands
- Hardcoded line-number references in `new-command` template selection logic (broke on any edit)
- Excalidraw JSON schema and component primitive definitions in `design` (the AI knows SVG primitives)
- Dialog mockups and bash pseudocode that restated CLI behavior the AI already knows

### Added

- Refinement specs for 4 command groups: utility, secondary, remaining, infrastructure (Specs: `2026-03-18-*-command-refinement`)
- Infrastructure command refinement spec for the next batch (migrate, prisma-migration, test-database) — planning documentation, not yet implemented

## [0.3.0] - 2026-03-18

### Changed

- **Core A-Grade Refinement** — all 9 core command and agent files refined from mixed B-/B/B+/A- grades to A-grade quality (Spec: `2026-03-18-core-agrade-refinement`)
  - Templates replaced with principles — the AI knows how to format; tell it what matters
  - `/plan-product` reduced 56% (623 → 272 lines) — Phase 1 discovery preserved intact, Phase 2 templates replaced with principles
  - `/create-spec` reduced 43% (805 → 458 lines) — discovery phase untouched, file-creation templates condensed to principled guidance
  - `/implement-story` reduced 39% (469 → 285 lines) — drift response rewritten from 117 procedural lines to ~40 lines of principles
  - `/implement-spec` reduced 17% (294 → 244 lines) — already near A-grade, minor tightening
  - Review agent: 31-item checklist → 5 categorized review dimensions; examples condensed 50%
  - Documentation agent: framework-specific sections (VitePress, Docusaurus, Nextra, MkDocs, Storybook) replaced with single "follow detected conventions" principle
  - Coding agent: verbose scope detection heuristic → single-paragraph principle
  - Architecture-check and testing agents: condensed examples and removed redundant sections
- Clean testing boundaries between `/implement-spec` and `/verify-spec` — clarified which command owns test execution vs. verification

### Removed

- Redundant "Key Improvements," "Best Practices," "Tool Integration," and "Integration with Writ Ecosystem" sections from all commands
- `SwitchMode` API calls replaced with natural language guidance (Cursor doesn't support programmatic mode switching)
- Verbose output format examples in review and documentation agents — one example demonstrates judgment, not three

## [0.2.0] - 2026-03-16

### Added

- `/assess-spec` command — pre-implementation health check that flags oversized stories, deep dependency chains, context accumulation risks, and file-overlap conflicts with specific decomposition recommendations
- Pre-flight assessment hook in `/implement-spec` (Step 2.3b) — runs lightweight sizing checks automatically before showing the execution plan, with option to hand off to full `/assess-spec`
- AI workflow best practices research (`.writ/research/2026-03-16-ai-workflow-best-practices-research.md`) with self-challenge appendix validating Writ's thin-rule architecture

### Changed

- `install.sh` link mode now creates per-file symlinks instead of directory symlinks, enabling per-project command customization alongside linked Writ commands
- `install.sh` link mode auto-cleans stale symlinks when source files are removed upstream
- `install.sh` link mode now commits linked command and agent files to git (previously only committed manifest)
- README updated with `/assess-spec` in pipeline diagram, commands table, and key features

## [0.1.0] - 2026-03-15

First public release. Three completed specs deliver the full Writ pipeline — from product planning through retrospective.

### Added

**Phase 1 — Foundation** (Spec: `2026-02-27-phase1-foundation`)

- `/prototype` command — lightweight executor for quick changes without a full spec, with auto-escalation to `/create-spec` when complexity warrants it
- Tiered spec-healing review agent with drift detection and auto-amendment
- Drift report format (`drift-log.md`) for tracking spec amendments across story implementation
- `/refresh-command` — learning loop that scans agent transcripts and proposes concrete command diffs
- `/refresh-command` promotion pipeline for staged rollout of command updates
- Command overlay system enabling per-project customization of Writ commands
- `/plan-product` gstack enhancement with opinionated posture and strategic framing (DEC-006)

**Pipeline Quality Improvements** (Spec: `2026-03-13-pipeline-quality-improvements`)

- Coding agent self-check to reduce pipeline round-trips
- Weighted review with change surface classification for proportional review depth
- "What Was Built" record auto-generated on story completion
- Living spec auto-amendment when drift is detected during implementation
- Cross-spec consistency check in `/create-spec` to catch planning-level conflicts
- Documentation agent framework agnosticism — adapts to VitePress, Docusaurus, README, etc.

**Phase 2a — Shipping & Review** (Spec: `2026-03-15-phase2a-shipping-review`)

- `/ship` command — unified shipping workflow: merge default branch, run tests, split commits by concern, create PR with structured body and auto-labels
- `/review` command — standalone pre-landing code review with error & rescue maps, shadow path tracing, interaction edge cases, and failure modes registry
- `/retro` command — git-based retrospective with session detection, streak tracking, Ship of the Week, persistent JSON snapshots, and rolling trend analysis
- Error mapping in `/create-spec` for systematic error handling and rescue paths

**Infrastructure & Platform**

- Install script (`install.sh`) with manifest tracking, three-way merge, and `--link` mode for multi-project sync
- Update script (`update.sh`) with file-level preservation of user customizations
- Migration script (`migrate.sh`) for Code Captain → Writ transition with full artifact preservation
- Platform adapters: Cursor (native), Claude Code (subagent system), OpenClaw
- `/implement-spec` orchestrator with parallel batch execution and dependency graph resolution
- `/implement-story` 6-gate SDLC pipeline: arch-check → code → lint → review → test → docs
- Proportional verification strategy for `/implement-spec` — scales validation to change scope
- Plan Mode for open-ended discovery, AskQuestion for bounded decisions (ADR-001)
- Visual design system — `/design` command, visual QA agent, mockup management
- `.writ/` workspace directory structure for specs, research, retros, decision records, and documentation

### Fixed

- Cross-platform migration script compatibility (macOS + Linux)
- Documentation bugs across commands and agents
- Retro data contract: `test_ratio` uses numeric `0` instead of `null` for zero-test periods