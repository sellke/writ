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
