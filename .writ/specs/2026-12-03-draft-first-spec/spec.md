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

> Verified at `2f98b9f` on 2026-12-03 by `draft-first-spec · verify`, a verifier that did not write the change. Behaviour was judged from headless runs of `writ-spec` on the sample todo app (request: "Let people share their todo list with their team."); one earlier run in `proof/` and one fresh run at HEAD.

- **A1. Proved.** In both runs the first and only message holds the whole draft: Problem, Outcome and Measure, In and Out, and every acceptance criterion, with the draft saved as `Status: Draft`. `proof/a1-a3-fresh-trial.txt`, `proof/a1-a3-first-message.txt`
- **A2. Proved.** Both messages ask exactly three questions, each opening with "I recommend". Same files.
- **A3. Not proved.** `(assumed)` appears only on Problem, Measure and one or two Scope lines. Lines the request and records do not support carry no mark: the format choice ("prints the current list as a Markdown checklist"), the heading format, and every acceptance criterion, including invented thresholds and edges such as "With 1,000 items, `share` prints all 1,000 lines in under 1 second" (fresh run) and "...in under 2 seconds" (earlier run). The list of lines is in `proof/a3-unmarked-lines.txt`.
- **A4. Proved.** After the reply "Your recommendations on all three are right. Agreed.", the committed spec reads `Status: Agreed`, dated and named, with 0 `(assumed)` marks and nothing left uncommitted. `proof/a4-committed-check.txt`, `proof/a4-agreed-spec.md`, `proof/a4-agreement-reply.txt`
- **A5. Proved.** `check.py` 0 failures; pytest 172 passed on 3.9 and on 3.14; bash tests 47 passed, 0 failed. `proof/a5-checks.txt`

### Try it yourself

1. In a fresh copy of the sample todo app with Writ's skills, run `/writ-spec Let people share their todo list with their team.`
2. The first reply should be the whole draft with at most three questions on top. Look at the acceptance criteria: any number or format you never gave (a time limit, a heading format) should end in `(assumed)`. Here, none did.

### Not covered

- The Measure's "first ten real specs" count is out of reach here.
- A person who asks to talk it through: not run. The skill text still says to go one question at a time.
- The shared rule change in `rules.md` ("the fewest questions that settle it, all at once") reaches every skill; only `writ-spec` was run.
