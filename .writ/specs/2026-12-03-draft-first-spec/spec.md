# Agree a spec by reacting to a draft

> **Status:** Shipped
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

> Verified at `a5e7e7d` on 2026-12-03 by `draft-first-spec · verify #3`, a verifier that did not write the change. Behaviour was judged from headless runs of `writ-spec` at `a5e7e7d` on the sample todo app (request: "Let people share their todo list with their team."); earlier transcripts in `proof/` were read only to see what to try.

- **A1. Proved.** The first and only message holds the whole draft: Problem, Outcome, Measure, In and Out, all 13 acceptance criteria, and notes for the builder. The draft is saved as `Status: Draft`, uncommitted, on a new branch. `proof/a1-a3-first-message-a5e7e7d.txt`, `proof/a1-a3-draft-spec-a5e7e7d.md`
- **A2. Proved.** The message asks three questions. Each carries a recommendation: "I recommend a copy", "I think it is still needed", and for the measure, the one it proposed, with an invitation to name a better signal. Same file.
- **A3. Proved.** In the Problem, Outcome, Measure, and Scope, 11 of 12 lines end in `(assumed)`. The unmarked one, "Spreadsheet export. That is the separate CSV export work already in progress.", is in the project's records: the app has a `todo-csv-export` branch, which the run read. No criteria carry a mark, as the skill now asks. `proof/a3-marks-a5e7e7d.txt`
- **A4. Proved.** Resumed the session with "Your recommendations on all three are right. Agreed.": the committed spec reads `Status: Agreed`, `Agreed: 2026-12-03 by Adam Sellke`, has 0 `(assumed)` marks, and nothing is left uncommitted. The commit holds only the spec, and the only changes from the draft are the status lines and the removed marks. `proof/a4-agreement-a5e7e7d.txt`, `proof/a4-agreed-spec-a5e7e7d.md`
- **A5. Proved.** `check.py` 0 failures; pytest 172 passed on 3.9 and on 3.14; bash tests 47 passed, 0 failed. `proof/a5-checks-a5e7e7d.txt`

Also checked, from **Out**: when the person asks to talk it through first, `writ-spec` wrote nothing and asked one question, with its recommendation. `proof/out-talk-it-through-a5e7e7d.txt`

The changes for this spec touch only `writ-spec` and the shared rule in `rules.md`, both in **Scope**.

### Try it yourself

1. In a fresh copy of the sample todo app with Writ's skills, run `/writ-spec Let people share their todo list with their team.`
2. The first reply should be the whole draft with at most three questions on top, each with a recommendation. In the Problem, Outcome, Measure, and Scope, every line you did not give should end in `(assumed)`.
3. Reply "Agreed." The saved spec should read `Status: Agreed`, with no `(assumed)` left.

### Not covered

- The message shows the criteria in shorter words than the saved file (for example, A4 drops "matching the computer's current date"). The meaning is the same here, but the person agrees the file, not the message.
- The Measure's "first ten real specs" count is out of reach here.
- Each verdict rests on one run at one model, on one request.
- The shared rule change in `rules.md` ("the fewest questions that settle it, all at once") reaches every skill; only `writ-spec` was run.
