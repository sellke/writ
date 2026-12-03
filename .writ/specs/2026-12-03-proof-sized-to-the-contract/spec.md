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
