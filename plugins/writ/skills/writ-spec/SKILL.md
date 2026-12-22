---
name: writ-spec
description: Agree on what will be built before anything is built - the problem, the outcome and its measure, what is in and out, and the acceptance criteria - and write it as one spec file the person signs off on. Also changes an agreed-on spec. Use for any capability users will rely on. Part of Writ.
---

# Writ spec

Read `../writ/rules.md` first.

The spec is a contract between the person and whoever builds. It says what and why, never how. Changing it now is cheap and changing it later is not, so the thinking happens here.

## Get to a contract

1. **Read first.** The request, the product plan, any prototype choice or research it came from, the part of the product it touches, and other specs in progress in the same area. Whatever the record already answers, do not ask.

2. **Draft the contract now,** from `spec-template.md` in this folder, and save it as `.writ/specs/<date>-<name>/spec.md` with `Status: Draft`. Do not interview first. In the Problem, Outcome, Measure, and Scope, wherever the draft says more than the request and the project's records support, write your best answer and end that line with `(assumed)`. Those are the parts only the person can settle:
   - who this is for and what goes wrong for them today,
   - what "it worked" would look like, and the measure,
   - what is in, and what they would assume is included that you would leave out.

   The acceptance criteria are yours to draft in full, including the edges: what it must not do, what happens when input is missing, wrong, or huge, and who is not allowed. They are in the draft for the person to read; do not mark them.

   Challenge the request when a smaller change would reach the same outcome, or when it would not reach the outcome at all. If a question is really "which would be better to use?", that is a prototype; say so.

   For the acceptance criteria:
   - each is a situation and a result someone can see or measure;
   - one condition per line. If part of a result can be checked by running the product and part only by a person looking (how a file opens in another program, how a page reads), make them two lines, so the proof can settle one and hand the other to the person;
   - cover what happens when things go wrong, not only when they go right;
   - no judgment words without a number or an example;
   - nothing about how it is built.

   If it would take more than about a week to build, or mixes two outcomes, propose a split and say where the line falls.

3. **Second reader, if set up.** If `../writ-jev/jev.py` exists, run `python3 <its path> contract <spec path>`. Each `flag` line names something a careful reader would stumble on. Fix the wording where the fix is obvious and keep the rest as questions for the person. `off` means it is not set up. Carry on, and do not mention it to the person.

4. **Show the person the whole contract** in the conversation. Put at most three questions on top: the assumptions that would change the contract most if they are wrong, and anything the second reader raised. Give your recommendation for each. Ask them, in one reply, to agree to the contract as it stands, answer the questions, or change it, and tell them that their agreement starts the build. They react to a draft; they do not have to write one. Nothing gets built from a Draft.

   If the person asks to talk it through instead, do that: one question at a time, your recommendation first.

5. **On their answers,** update the draft. A reply that answers the questions and asks for nothing else is their agreement: apply the answers, go on to step 6, and show what changed in a short list. Show the draft again and wait only when their reply changes the scope or a criterion in a way they have not yet seen, and then show only what changed.

6. **On agreement,** set `Status: Agreed` with the date and their name, remove any `(assumed)` marks left (agreeing to the contract confirms them), and commit the file. Then go straight on to `../writ-build/SKILL.md` in the same turn, without waiting for another reply: their agreement is the sign-off before building, and stopping here leaves them with a contract and nothing built. Stop after the spec only if they said so, such as "just the spec" or "don't build yet".

## Change an agreed-on spec

A contract can change. It cannot change silently.

Show the person the exact lines that would change and what that does to work already done. When they agree to the change, edit the spec and add a line to **Decisions**: the date, what changed, why, and who decided. If something is already built, say what has to be rebuilt or proved again.
