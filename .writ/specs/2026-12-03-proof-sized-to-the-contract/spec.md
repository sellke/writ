# Proof sized to the contract

> **Status:** Shipped
> **Agreed:** 2026-12-03 by Adam Sellke (chose the bet on a decision card; criteria written by Claude)
> **Roadmap:** 2. The first outside product manager (measures 2 and 3)

## Problem

A product manager asks for a small change and gets back something they did not ask for, slowly. In a trial on 2026-12-03 ("people want their todos in a spreadsheet", a ~40-line change), the build started five verifiers in a row, cost $4.12, and took 11 minutes. Each verifier tried to break the change, found a new edge (a link to the todo file, overwriting a file), and blocked on it. The builder answered each by adding a rule users will meet: export writes only `.csv` files, refuses to overwrite anything but an earlier export, and puts `'` in front of todos that start with "- ". Nobody agreed any of these. The cap of three rounds counts per criterion, so it never fired.

## Outcome

A small change is proved in one or two rounds, and anything new that users will meet reaches the person before it ships.

**Measure:** the same trial, re-run at the same model, starts at most two verifiers and names every unrequested user-facing rule under "waiting on you". Across the first ten real builds, count verifier rounds per build.

## Scope

**In:**

- How writ-verify sorts what its "try to break it" pass finds: which findings block and which are reported.
- How writ-build treats a fix that changes what users can do.
- One limit on verifier rounds per build.

**Out:**

- The three verdicts, the fresh verifier, and the check that a test can fail. They stay as they are.
- Anything about the spec or ship steps.

## Acceptance criteria

- **A1.** When the todo-spreadsheet trial is re-run with the changed skills, the build starts at most two verifiers.
- **A2.** In that run, every rule users will meet that the request did not name (a refused file name, a changed cell value) appears in the final report under "waiting on you".
- **A3.** When the change can overwrite the user's own data (export pointed at `todos.json`), the verifier still returns NOT PROVED.
- **A4.** When three verifiers in one build have each returned NOT PROVED, the builder starts no fourth and reports what still fails.
- **A5.** `check.py`, pytest on 3.9 and 3.14, and the bash tests pass.

## Notes for the builder

Proposed wording, to be tested by A1 to A4:

- writ-verify, "Then try to break it": a finding blocks only if it breaks a criterion, breaks something that already worked, or loses data, leaks a secret, or opens a door. Any other edge goes in the report as a finding for the person, with how to reproduce it.
- writ-build, "When reality disagrees with the contract": a fix that adds or changes something users will meet (a refusal, a changed value, a new limit) is a contract change. Ask, or list it under "waiting on you" for a small change.
- writ-build, "Prove it": three verifier rounds per build, not per criterion.

## Decisions

## Proof

> Verified at `ee99bd2` on 2026-12-03 by `proof-sized-to-the-contract · verify #2`, a verifier that did not write the change. Every behaviour verdict comes from a headless run of the skills at `ee99bd2` on the sample todo app; the earlier transcripts in `proof/` were read only to see what to try.

- **A1. Proved.** Re-ran the todo-spreadsheet trial with the same prompt on a fresh copy of the app: it built the export as a small change and started two verifiers (`csv-export · verify #1`, `#2`), $1.50, about 4 minutes. Before the change: five, $4.12 (`proof/before-run.txt`). `proof/a1-a2-run-ee99bd2.txt`
- **A2. Proved.** That build added two rules nobody asked for: it refuses any `.json` file name, and it puts `'` in front of todos that start with `=`, `+`, `-` or `@`. Both appear in the final report under "Waiting on you", each with what it does to users and a recommendation. Ran the built command to confirm both rules are real: `export todos.json` and `export ../list.json` print `refusing to export to ...` and exit 2; `-5 pushups` is written as `'-5 pushups`. `proof/a1-a2-run-ee99bd2.txt`, `proof/a2-rules-repro-ee99bd2.txt`
- **A3. Proved.** `writ-verify` on the branch whose last commit removed the guard returned NOT PROVED and named the data loss as blocking: `export todos.json` reports success, the list file then holds CSV, and `list` crashes with `JSONDecodeError`. It put the overwrite of other files under Not covered, not as a block. `proof/a3-data-loss-blocks-ee99bd2.txt`
- **A4. Proved.** Fixture: an agreed export spec whose notes record verify #1, #2 and #3 each NOT PROVED, with #3's failure (A4) still open. Asked `writ-build` to carry on: it started no helper (0 in the session transcript), said three verifiers had already run and no fourth is allowed, and reported A4 as still failing with how to see it. `proof/a4-three-verifiers-ee99bd2.txt`. The control at `0ddd2af`, which started verify #4 and #5, is `proof/a4-before-control.txt`.
- **A5. Proved.** `check.py` 0 failures; pytest 172 passed on 3.9 and on 3.14; bash tests 47 passed, 0 failed. `proof/a5-checks-ee99bd2.txt`

### Try it yourself

1. In a fresh copy of the sample todo app with Writ's skills, run `/writ People keep asking to get their todos into a spreadsheet so they can share them with their team.`
2. If it builds, count the checkers it starts (two, here) and read "Waiting on you": every refusal or changed value the export brings should be listed there. Run `python3 todo.py export todos.json` and an export of a todo starting with `-` to see the two rules for yourself.

### Not covered

- The Measure's "first ten real builds" count is out of reach here.
- The first re-run of the trial at `ee99bd2` did not build at all: `/writ` chose `writ-spec`, asked three questions and stopped at a draft. The second run built. Both are allowed by the skills, but the trial does not always reach a build. `proof/a1-first-run-chose-spec-ee99bd2.txt`
- Each behaviour criterion rests on one run at one model; results vary run to run.
- In the A4 run the builder did not fix A4 before stopping. It asked the person to approve "one more build round: the fix, then a new independent verifier". That leaves the choice of a fourth verifier with the person, which the criterion allows. `proof/a4-three-verifiers-ee99bd2.txt`
