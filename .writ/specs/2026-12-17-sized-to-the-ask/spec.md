# Size the process to the ask

> **Status:** Shipped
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
- 2026-12-17: Shipped as 1.0.9 with A1 to A6 not proved, by Adam Sellke ("Ship 1.0.9 now, keep extras"). The next ablation rerun on his Mac tests the released version.
- 2026-12-17: The four guardrails the verifier listed beyond the ask stay, by Adam Sellke: the clear-bug path asks for steps when it cannot reproduce; a clear-bug fix that touches stored data moves to a spec; a small change stops when the fix after verify would be large; the builder lists related improvements instead of building them.

## Proof

> Verified at `dfb11d9` on 2026-12-17 by a verifier that did not write the change (`sized-to-the-ask · verify #1`).

The product here is instructions an agent follows. A1 to A6 are about what an agent does when it follows them, so the check for each is a trial run of the skill. No trial could run in this session: the `claude` command line is not signed in here, and this verifier cannot start a separate agent (`proof/headless-attempt.txt`). For A1 to A6, all I could do was read the text each criterion depends on (`proof/a1-a6-text-trace.txt`). Reading it is not a run, so those criteria are not proved.

- **A1. Not proved.** No trial run was possible. Read only: the `writ` routing table now has a clear-bug row, and its light path says to reproduce, fix, show the before-and-after check, and report that no separate verifier looked. `rules.md` and `writ-ship` say the same. The text asks for everything the criterion names. Whether an agent follows it is still unobserved.
- **A2. Not proved.** No trial run was possible. Read only: `writ` says "One verifier, not more", and on `NOT PROVED` to rerun the verifier's reproduction. One line still points the other way: `writ-verify` ends its `NOT PROVED` return with "a fresh verifier will check the fix", and the small change's verifier reads that line. A trial would show whether it pulls the builder toward a second verifier.
- **A3. Not proved.** No trial run was possible. Read only: `rules.md`, `writ-build` (the fix rule and the sign-off), `writ-verify` (the break-it pass and a new **Beyond the ask** proof line) and `writ-ship` (stop for it, and take out what was not kept) all carry the rule. The spec template's Proof section has no **Beyond the ask** heading, although `writ-verify` now asks for one.
- **A4. Not proved.** No trial run was possible. Read only: `writ-build` puts a contract change on the sign-off list and asks at once only when nothing useful is left to build. `rules.md` says the same under "One sign-off at each end".
- **A5. Not proved.** No trial run was possible. Read only: the `writ-build` report has a **One sign-off** item. It asks for one numbered list, a recommendation on each item, and an example reply that settles everything.
- **A6. Not proved.** No trial run was possible. Read only: `writ-spec` step 5 now says a reply that answers the questions and asks for nothing else is agreement, and goes straight to step 6, which sets `Status: Agreed`.
- **A7. Proved.** I ran `python3 scripts/check.py` (0 failures, 11 skills). pytest passed 174 tests on Python 3.9 and 174 on Python 3.14, and `scripts/tests/test_install.sh` passed. To show that the check can fail on the edited text, I added "Build the agreed spec." to the `writ` skill. `check.py` then failed on that line, and I restored the file; git shows no change to the product. Evidence: `proof/a7-checks.txt`.

### Try it yourself

1. In a project that uses Writ, with this branch installed, type `/writ` with a clear bug, such as "the total on the invoice page adds tax twice". Expect a reproduction, a fix, a check that fails before and passes after, and a report that says no separate verifier looked. Check that no verifier helper starts.
2. Ask `/writ` for a small change. Expect exactly one verifier helper, even if it says `NOT PROVED`. Expect one numbered sign-off list at the end.
3. Run `/writ-spec` on a new idea and answer its questions in one reply without asking for other changes. Expect the spec to go to `Status: Agreed` with no second draft shown.

### Beyond the ask

- The clear-bug path refuses to fix a bug it cannot reproduce. It says what it tried and asks the person for the steps.
- A clear bug whose fix would change stored data is sent to `writ-spec`. A clear bug whose right result turns out to be in doubt, or whose fix would change anything else users meet, is sent to the small-change path.
- On a small change, the builder now stops and says the change needed a spec when a fix after `NOT PROVED` would be large, or when the verifier shows the three lines were wrong.
- `writ-build` now tells the builder to list, and not build, related improvements, checks it thinks are missing, and wording it would improve. That is wider than "a fix users would meet".
- The README paragraph on starting at any step was rewritten to describe the clear-bug and small-change paths.

### Not covered

- A1 to A6 as behaviour. Each needs a trial of the skill under a signed-in agent. The spec's Measure names the next ablation run of the five tasks as the planned check, and that run would decide them.
- No independent check of how a clear bug's before-and-after evidence reaches `writ-ship` in a later session. The light path writes no file, and `writ-ship` asks for "its before-and-after check". This is a hunch from reading the text, not something I reproduced.
- The spec template's Proof section has no **Beyond the ask** heading, although `writ-verify` now asks for one. To see it, open `plugins/writ/skills/writ-spec/spec-template.md`. It does not block anything; verifiers write the line anyway.
