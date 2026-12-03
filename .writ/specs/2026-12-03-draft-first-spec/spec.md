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
- **A3.** Every line in the draft's Problem, Outcome, Measure, and Scope that the request and the project records did not support ends in `(assumed)`.
- **A4.** When the person agrees the contract, the saved spec reads `Status: Agreed` and contains no `(assumed)` marks.
- **A5.** `check.py`, pytest on 3.9 and 3.14, and the bash tests pass.

## Decisions

- **2026-12-03.** A3 narrowed from every line to the Problem, Outcome, Measure, and Scope — two verifier rounds showed agents leave invented criteria details unmarked, and marking them all would bury the three questions that matter — Adam Sellke, on a decision card.

## Proof

> Verified at `ee99bd2` on 2026-12-03 by `draft-first-spec · verify #2`, a verifier that did not write the change. Behaviour was judged from headless runs of `writ-spec` at `ee99bd2` on the sample todo app (request: "Let people share their todo list with their team."); the earlier transcripts in `proof/` were read only to see what to try.

- **A1. Proved.** The first and only message holds the whole draft: Problem, Outcome and Measure, In and Out, and all 17 acceptance criteria. The draft is saved as `Status: Draft`. `proof/a1-a3-first-message-ee99bd2.txt`, `proof/a1-a3-draft-spec-ee99bd2.md`
- **A2. Proved.** The message asks exactly three questions, each with "I recommend" and what the other choice costs. Same file.
- **A3. Not proved.** 11 lines carry `(assumed)`, including two criteria (A4, A13). Most criteria still make choices the request and the app do not supply, with no mark: the command `share --to <folder> --as <name>`, the messages `sharing as <name> in <folder>`, `not shared: <folder> unavailable`, `(no todos)`, `stopped sharing`, `Sharing is not on.`, which exits are 0 and which non-zero, the names refused, and sorting by name. The skill text now asks for these to be marked; the run did not. `proof/a3-unmarked-lines-ee99bd2.txt`
- **A4. Proved.** Resumed the session with "Your recommendations on all three are right. Agreed.": the committed spec reads `Status: Agreed`, `Agreed: 2026-12-03 by Adam Sellke`, with 0 `(assumed)` marks and nothing left uncommitted. `proof/a4-agreement-ee99bd2.txt`, `proof/a4-agreed-spec-ee99bd2.md`
- **A5. Proved.** `check.py` 0 failures; pytest 172 passed on 3.9 and on 3.14; bash tests 47 passed, 0 failed. `proof/a5-checks-ee99bd2.txt`

Also checked, from **Out**: when the person asks to talk it through first, `writ-spec` wrote nothing and asked one question, with its recommendation first. `proof/out-talk-it-through-ee99bd2.txt`

### Try it yourself

1. In a fresh copy of the sample todo app with Writ's skills, run `/writ-spec Let people share their todo list with their team.`
2. The first reply should be the whole draft with at most three questions on top. Look at the acceptance criteria: every command name, message, exit code or limit you never gave should end in `(assumed)`. Here, most did not.

### Not covered

- The Measure's "first ten real specs" count is out of reach here.
- Each verdict rests on one run at one model.
- The shared rule change in `rules.md` ("the fewest questions that settle it, all at once") reaches every skill; only `writ-spec` was run.
