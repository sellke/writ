# Size the process to the ask

> **Status:** Agreed
> **Agreed:** 2026-12-17 by Adam Sellke (asked for the four fixes proposed after the 2026-12-16 ablation; criteria written by Claude)
> **Roadmap:** 2. The first outside product manager

## Problem

On 2026-12-16, five real tasks from Adam's projects ran once each with Writ and once with bare Opus 5.5, in isolated workspaces with hidden tests. Writ cost $8.97 a run against $2.20, took 32 minutes against 9, needed 18 replies from the owner against 2, and was accepted on 2 tasks against 3. On clear bugs both arms got the right answer and Writ only added cost. On the stored-data task Writ made six behaviour changes nobody asked for, which cost it the acceptance. Writ did get more of the intended behaviour right on the vague and stateful tasks (hidden checks 67/68 against 62/68). Design and results: project file `writ-quality/ablation-design.md`.

## Outcome

Writ keeps its edge on vague and stateful asks and stops charging for it on clear ones: a clear bug costs about what bare costs, a small change gets one verifier, nothing beyond the ask merges without the person's yes, and the person answers one sign-off at each end instead of a stream of questions.

**Measure:** on the next ablation run of the same five tasks, Writ's cost on the two clear-bug tasks is within 1.5x of bare's, unagreed behaviour changes that merge are 0, and owner replies per task average 2 or fewer. Accepted count is at least bare's.

## Scope

**In:**

- A light path in `writ` for clear bugs: reproduce, fix, before-and-after check, no separate verifier.
- One verifier for a small change; a fix after its verdict is checked by rerunning its reproduction.
- A rule that anything users meet beyond the ask is listed, and does not merge until the person says keep. The verifier lists these too.
- One sign-off before building and one at the end. Contract questions found mid-build wait for the end unless nothing else can be built.
- `writ-spec` treats a reply that answers its questions as agreement.
- `writ-ship` reads the build's sign-off and asks only about what is still open.

**Out:**

- The three-verifier cap on spec builds.
- What a contract contains, and the rules for acceptance criteria.
- The eval harness.
- A release. The version stays at 1.0.8 until the person ships it.

## Acceptance criteria

- **A1.** Given a request that reports a wrong result with an obvious right one, `writ` takes the clear-bug path: it reproduces the fault, fixes it, shows the check failing before and passing after, and starts no verifier helper.
- **A2.** Given a small change, `writ` starts exactly one verifier, even when that verifier returns `NOT PROVED`.
- **A3.** When a build adds a behaviour users meet that the contract does not ask for, the report lists it to keep or drop, and `writ-ship` does not merge it until the person says keep.
- **A4.** A contract question found mid-build appears in the end-of-build sign-off, not as a separate message, when other work could continue without its answer.
- **A5.** The end-of-build report has one numbered sign-off list that one reply can answer.
- **A6.** A reply to `writ-spec` that answers its questions and asks for no other change sets the spec to Agreed without a second round.
- **A7.** `check.py`, pytest on 3.9 and 3.14, and the bash tests pass.

## Decisions

- 2026-12-17: A change beyond the ask that the person does not explicitly keep comes out before merging, so "ship it" alone drops it. Chosen by Claude because a default of keep would let the ablation's six unagreed changes through on a one-word reply.
- 2026-12-17: The clear-bug and small-change exceptions to "a new commit needs a new verdict" are stated once in `rules.md`, so `writ-ship` does not call a second verifier for them.

## Proof

Not yet proved. Only A7 has been run (see the pull request). A1 to A6 are behaviour and need headless trials, which this cloud session cannot run (the `claude` CLI is not signed in here). The next ablation run on Adam's Mac is the planned check.
