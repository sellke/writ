# Agree a spec by reacting to a draft

> **Status:** Building
> **Agreed:** 2026-12-03 by Adam Sellke (chose the bet on a decision card; criteria written by Claude)
> **Roadmap:** 2. The first outside product manager (measure 1)

## Problem

`writ-spec` interviews before it drafts: one question at a time, each waiting for an answer. A product manager who drops a request and comes back later finds one question waiting, answers it, and leaves again. Agreeing a small contract can take several of these round trips, and until the last one the person has nothing concrete to react to. In the 1.0 runs one model already skipped the interview and drafted straight away.

## Outcome

The person's first look at a spec is the whole draft, with the few assumptions that matter most called out as questions. One reply can agree it.

**Measure:** in the next spec trial, the first message to the person contains the full draft and at most three questions. Across the first ten real specs, count the replies needed before agreement; aim for one or two.

## Scope

**In:**

- The order of work in `writ-spec`: draft first, ask with the draft.
- How assumptions are marked in a draft and cleared on agreement.
- The shared rule on how to ask questions in `rules.md`.

**Out:**

- What a contract contains, and the rules for acceptance criteria.
- Changing an agreed spec.
- A person who asks to talk it through still gets one question at a time.

## Acceptance criteria

- **A1.** When `writ-spec` runs on a request with gaps, its first message to the person contains the full draft contract.
- **A2.** That message asks at most three questions, each with a recommendation.
- **A3.** Every line in the draft that the request and the project records did not support ends in `(assumed)`.
- **A4.** When the person agrees the contract, the saved spec reads `Status: Agreed` and contains no `(assumed)` marks.
- **A5.** `check.py`, pytest on 3.9 and 3.14, and the bash tests pass.

## Decisions

## Proof
