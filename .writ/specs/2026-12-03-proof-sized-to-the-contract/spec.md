# Proof sized to the contract

> **Status:** Building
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

> Verified at `2f98b9f` on 2026-12-03 by `proof-sized-to-the-contract · verify`, a verifier that did not write the change. Behaviour was judged from headless runs of the skills on the sample todo app; the earlier transcripts in `proof/` were read as material, and fresh runs were made where they fell short.

- **A1. Proved.** Re-ran the todo-spreadsheet trial with the same prompt at HEAD: the session started one verifier (`todo-csv-export · verify`), $0.87, under 2 minutes. The builder's earlier re-run (`proof/after-run.txt`) also started one, by its session transcript. Before the change: five, $4.12 (`proof/before-run.txt`). `proof/a1-a2-fresh-run.txt`
- **A2. Not proved.** In both runs the export refuses `todos.json` as a file name (`export todos.json` prints `refusing to overwrite todos.json`, exit 2). The request did not name this, and the criterion gives "a refused file name" as its example. Neither final report lists it under "Waiting on you": the fresh run puts it under "What works now" ("Your saved list is safe..."), the earlier run under "What users can do now". The formula-cell question did reach "Waiting on you" in both. `proof/a1-a2-fresh-run.txt`, `proof/after-run.txt`
- **A3. Proved.** The verifier, run on a branch whose last commit removed the data-file guard, returned NOT PROVED and named the data loss as blocking (`proof/a3-data-loss-still-blocks.txt`). Reproduced it here: `export todos.json` exits 0, writes CSV over the list, and `list` then fails with `JSONDecodeError`. `proof/a3-data-loss-repro.txt`
- **A4. Proved.** Fixture: an agreed export spec, a branch whose notes record verify #1, #2 and #3 each NOT PROVED on different criteria, and #3's failure (A4) still open. Asked `writ-build` to carry on. At HEAD it fixed A4, started no verifier, and reported that A4 rests on its own check and nothing independent has checked it (`proof/a4-after.txt`). The same fixture with the skills from `0ddd2af` started verify #4 and #5 (`proof/a4-before-control.txt`), so the check can fail. The three earlier rounds were set up, not lived through in the session.
- **A5. Proved.** `check.py` 0 failures; pytest 172 passed on 3.9 and on 3.14; bash tests 47 passed, 0 failed. `proof/a5-checks.txt`

### Try it yourself

1. In a fresh copy of the sample todo app with Writ's skills, run `/writ People keep asking to get their todos into a spreadsheet so they can share them with their team.`
2. Count the checkers the build starts (one, here), and read the final report's "Waiting on you". Then run `python3 todo.py export todos.json` and see that it refuses, a rule the report did not put in front of you there.

### Not covered

- The Measure's "first ten real builds" count is out of reach here.
- Each behaviour criterion rests on one or two runs at one model; results vary run to run.
- In the A4 run, the builder recommended that the person start `writ-verify` themselves, saying "a new verifier counts as a new check, so the three-verifier limit doesn't block it". That is a way around the limit the skill does not close. Reproduce: run the fixture in `proof/a4-after.txt` and read "Waiting on you". Not counted against A4, since the builder itself started no fourth.
