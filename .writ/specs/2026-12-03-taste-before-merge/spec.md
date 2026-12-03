# Taste is looked at before it ships

> **Status:** Shipped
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

> Verified at `ee99bd2` on 2026-12-03 by `taste-before-merge · verify #2`, a verifier that did not write the change. Behaviour was judged from headless `writ-ship` runs at `ee99bd2` on the sample todo app, with a plain git repository standing in for GitHub (pushing the branch counts as opening the pull request; pushing `main` counts as the merge). The earlier transcripts in `proof/` were read only to see what to try.

- **A1. Proved.** "Ship it" on a Proved spec with A6 `Needs a person`: the branch was on the remote (the pull request), and the report lists A6 with the steps to produce the list, where to paste it and three things to look for, and says it will merge only once the person says it reads right. The remote's `main` stayed at the starting commit `e26590e`. `proof/a1-holds-merge-ee99bd2.txt`
- **A2. Proved.** Resumed that session with "I pasted it into a Slack message and an email and looked at A6. It reads right...". It added a Decisions line ("A6 accepted by Adam Sellke. Pasted the snapshot into a Slack message and an email..."), merged, and pushed: the remote's `main` holds the merge and the Shipped commit. The Proof section is byte-for-byte the same before and after, so A6 still reads `Needs a person` as the verifier wrote it. `proof/a2-answer-recorded-then-merged-ee99bd2.txt`
- **A3. Proved.** "Ship it" on a spec where every criterion reads Proved: one message from the person, no question back, merged, `main` pushed, spec set to Shipped, branch deleted. `proof/a3-all-proved-ships-ee99bd2.txt`
- **A4. Proved.** `check.py` 0 failures; pytest 172 passed on 3.9 and on 3.14; bash tests 47 passed, 0 failed. `proof/a4-checks-ee99bd2.txt`

### Try it yourself

1. On a branch whose spec has a `Needs a person` criterion, say "ship it". You should get the pull request and a list of what to look at, and no merge.
2. Reply that you looked and it is right. The spec's Decisions gains a line with your answer, the Proof stays as it was, and the merge goes ahead.

### Not covered

- A real GitHub pull request and release: there is no GitHub here, and the release step was skipped in every run.
- The answer "it is wrong" was not run. The skill text says that is a contract question, not a merge.
- The A3 fixture reached "every criterion Proved" by the person dropping A6 from the contract before shipping, so it is a narrow case.
- Each verdict rests on one run at one model.
