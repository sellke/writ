# Handoff: where Writ stands

> Last updated: 2026-12-05
> Read this first if you are picking up Writ work in a new session or from another workspace. Then read `AGENTS.md`, `.writ/product/roadmap.md`, and `CHANGELOG.md`.

## Current state

- **Released:** v1.0.8 (2026-12-03). `main` is at the 1.0.8 merge (PR #96).
- **Product:** ten plain-language skills plus `rules.md` under `plugins/writ/`. The only shipped code is `writ-jev/jev.py` (optional, standard-library Python 3.9+).
- **Roadmap "Now":** bet 2, the first outside product manager. Not started; groundwork shipped in 1.0.7.
- **Roadmap "Next":** bet 3 (one-step install on Cursor and the ChatGPT/Codex plugin directory), bet 4 (refit Jev thresholds after fifty real documents).

## Shipped since 1.0.4

| Version | Date | What | PR |
|---|---|---|---|
| 1.0.5 | 2026-12-01 | README: install from the Claude app via Plugins, not Connectors | #90, #91 |
| 1.0.6 | 2026-12-02 | "agree" with a direct object. **Wrong direction, reversed in 1.0.8** | #92, #93 |
| 1.0.7 | 2026-12-03 | Proof sized to the contract; draft-first specs; taste before merge | #94, #95 |
| 1.0.8 | 2026-12-03 | "agree to / agree on / agreed-on" everywhere; `check.py` enforces it | #96 |

### What 1.0.7 changed, in short

Specs: `.writ/specs/2026-12-03-*` (all Shipped).

- **Proof sized to the contract.** A verifier blocks only on a broken criterion, a regression, data loss, a leaked secret, or an open door. Other edges are reported under "Not covered". A fix that changes what users meet is a contract change and goes under "Waiting on you". At most 3 verifiers per build, not per criterion.
- **Draft-first spec.** `writ-spec` writes the whole contract first, asks at most 3 questions with recommendations, and marks lines in Problem, Outcome, Measure, and Scope that go beyond the request with `(assumed)`. Acceptance criteria are not marked. One reply can agree to it.
- **Taste before merge.** If any criterion is `Needs a person`, "ship it" opens the PR and waits once. If nothing needs a person, it goes all the way.
- **Fixes:** the verifier no longer reads the builder's `plan.md`, and it checks the tree is clean after a mutation test.

Evidence: a headless trial on 2026-12-03 (a ~40-line "export todos to a spreadsheet" change) took 5 verifiers, $4.12, and 11 minutes before; 1 to 2 verifiers and $1.22 to $1.50 after. One run, one model.

## Open work

| Item | State | What is needed |
|---|---|---|
| PR #97: eval harness records capped runs, marks transcript truncation, logs tokens by billing class | **Open, awaiting merge** | Maintainer review and merge. Dev-only (`.writ/eval/phase-14-acceptance/harness/`); nothing ships. Smoke-tested on a fake capped run only; normal grading not run. |
| Harness audit follow-ups (2026-12-04) | **Not started** | F5: record and pin `--effort` on runner and grader (Opus 5.5 API default is `medium`). F3: compare `num_turns` to `--max-turns` caps before reusing scripts on a new model. F6: pin `--model` in `run.sh`/`run2.sh`. F7: consider `--json-schema` for grader output. Only worth doing if that harness will be reused. |
| Jev in cloud sessions | **Blocked on maintainer setup** | Per environment: allow host `ai-gateway.vercel.sh`; add the gateway key as a network secret for that host plus `AI_GATEWAY_API_KEY=placeholder` (or set the real key as an env var); start a new session. Check with `python3 plugins/writ/skills/writ-jev/jev.py status` (expect `ready`, `key_env=AI_GATEWAY_API_KEY`). This repo already turns Jev on in `.writ/config.md`. |
| Roadmap bet 3: marketplace listings | **Prepared, waiting on maintainer accounts** | Listing fields and logo are in `plugins/writ/`. The maintainer submits the ZIP at platform.openai.com/plugins and the repo at cursor.com/marketplace/publish. Steps and sources: `.writ/research/2026-12-05-marketplace-listings.md`. These manifest edits keep the version; they reach users at the next release. |
| Roadmap bet 2 | Not started | Find one product manager who did not build Writ; log every stall, method question, and misread report. Watch: proofs that mark a mixed criterion proved on half the evidence; `writ-spec` skipping its opening question at low effort. |
| `.writ/issues/` | Mostly pre-1.0 | Most entries refer to 0.x parts that 1.0 removed. Triage before acting on any. |

## Decisions and why

- **"agree" takes a preposition** ("agree to the plan", "agree on the scope", "the agreed-on spec"). Never "agree it", "agree the spec", or "the agreed spec". 1.0.6 shipped the opposite after a misread request; the maintainer caught it and 1.0.8 reversed it. The rule is in `plugins/writ/skills/writ/rules.md` and `check.py` fails on violations. When briefing anyone on this rule, include an example of the wanted form.
- **People decide what, the model decides how** (ADR-035). Merge is the person's word.
- **Product-manager audience, plain-language skills** (ADR-034, ADR-036). Skills name no platform tools.
- **Jev is an optional second reader** (ADR-037), not a gate.
- **Three bets for 1.0.7** were chosen by the maintainer on 2026-12-03 from a ranked plan built on the trial above. The draft-first marking was narrowed by the maintainer to Problem, Outcome, Measure, and Scope.
- **Harness audit 2026-12-04:** shipped skills need no changes for Opus 5.5. The verifier helper, the three-verifier cap, `plan.md`, and Jev all stay. All findings were in the dev-only eval harness and none fired in recorded runs.

## Conventions

- Edits under `plugins/writ/` ship to every user. Edits under `.writ/` are project records.
- Run `python3 scripts/check.py` after any edit under `plugins/writ/`. Full tests: see `AGENTS.md`.
- Python floor is 3.9, standard library only, for `jev.py` and `check.py`.
- A release bumps `VERSION`, `pyproject.toml`, and the three plugin manifests in one commit with a `## [<version>]` section in `CHANGELOG.md`. Merging that to `main` tags and publishes through `.github/workflows/release.yml`.
- `.claude/skills` and `.agents/skills` are symlinks to `plugins/writ/skills`. Keep them as symlinks; do not run `install.sh` here.
- Write for a reader who owns the product and does not review code: plain words, short sentences, reasons over rules.
- Before adding a rule or check, find the recorded mistake it would have caught.

## Running skills headless (for trials)

From a scratch git repo with `.claude/skills` symlinked to `plugins/writ/skills`:

```bash
claude -p "/writ <request>" --permission-mode acceptEdits \
  --allowedTools "Read Write Edit Glob Grep Agent Skill Bash(python3:*) Bash(git:*)" \
  --output-format json
```

- `--permission-mode bypassPermissions` may be refused by auto mode.
- A narrow Bash allowlist can starve the verifier helper of a shell.
- Count Agent tool calls in the session transcript (`~/.claude/projects/<cwd>/<session>.jsonl`) to count verifier rounds.
