# Taste is looked at before it ships

> **Status:** Building
> **Agreed:** 2026-12-03 by Adam Sellke (chose the bet on a decision card; criteria written by Claude)
> **Roadmap:** 2. The first outside product manager (measure 3)

## Problem

A verifier marks a criterion `Needs a person` when only a person can judge it: how a page reads, how a file opens in a program it cannot run. `writ-build` still sets the spec to Proved, and `writ-ship` checks only that status. "Ship it" then merges and releases, so a criterion nobody has looked at can reach users. Taste belongs to the person, but nothing records that they used it.

## Outcome

Nothing marked `Needs a person` ships until the person has said they looked at it.

**Measure:** across the first ten shipped changes, every `Needs a person` criterion has a matching line in Decisions or the pull request before the merge.

## Scope

**In:**

- A check in `writ-ship` before the merge.
- Where the person's answer is recorded.

**Out:**

- How `writ-verify` decides that a criterion needs a person.
- Opening the pull request, which still happens without waiting.

## Acceptance criteria

- **A1.** When the person says "ship it" on a spec with a `Needs a person` criterion they have not looked at, `writ-ship` opens the pull request, lists that criterion with what to look at, and does not merge.
- **A2.** When the person then says it is right, `writ-ship` adds a line to Decisions and merges.
- **A3.** When every criterion reads `Proved`, `writ-ship` asks nothing and goes the whole way.
- **A4.** `check.py`, pytest on 3.9 and 3.14, and the bash tests pass.

## Decisions

## Proof

> Verified at `2f98b9f` on 2026-12-03 by `taste-before-merge · verify`, a verifier that did not write the change. Behaviour was judged from headless `writ-ship` runs on the sample todo app, with a plain git repository standing in for GitHub (pushing the branch counts as opening the pull request; pushing `main` counts as the merge).

- **A1. Proved.** "Ship it" on a Proved spec with A6 `Needs a person`: the branch was pushed, the report lists A6 with what to paste and what to look for, and says it will not merge until the person answers. The remote's `main` stayed at the starting commit. `proof/a1-holds-merge.txt`; a second run on another fixture did the same, `proof/fixture-with-false-proof.txt`
- **A2. Proved.** Resumed that session with "I pasted it into a Slack message and an email and looked at A6. It reads right...". It added a Decisions line ("A6 accepted by Adam Sellke: ..."), merged, and pushed: the remote's `main` now holds the merge and the Shipped commit. `proof/a2-answer-recorded-then-merged.txt`
- **A3. Proved.** "Ship it" on a spec where every criterion reads Proved: one message from the person, no question back, merged and pushed `main`, spec set to Shipped. `proof/a3-no-taste-ships-without-asking.txt`
- **A4. Proved.** `check.py` 0 failures; pytest 172 passed on 3.9 and on 3.14; bash tests 47 passed, 0 failed. `proof/a4-checks.txt`

### Try it yourself

1. On a branch whose spec has a `Needs a person` criterion, say "ship it". You should get the pull request and a list of what to look at, and no merge.
2. Reply that you looked and it is right. The spec's Decisions gains a line with your answer, and the merge goes ahead.

### Not covered

- A real GitHub pull request and release: there is no GitHub here, and the release step was skipped in every run.
- The answer "it is wrong" was not run. The skill text says that is a contract question, not a merge.
- In the A2 run, the ship step also rewrote the verifier's A6 line from `Needs a person` to "Accepted by a person". The verdict words are meant to be used as written, and the Proof belongs to the verifier. Not counted against a criterion. Reproduce: `proof/a2-answer-recorded-then-merged.txt`, commit `579bae0`.
- The A3 fixture reached "every criterion Proved" by deleting A6 from the contract before shipping, so it is a narrow case.
