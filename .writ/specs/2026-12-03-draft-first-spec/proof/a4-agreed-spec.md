# Share my todo list with my team

> **Status:** Agreed
> **Agreed:** 2026-12-03 by Adam Sellke
> **Roadmap:** none

## Problem

Someone who keeps their work in this todo list has no way to show it to their team. The list lives in one file on their machine and only prints to their own terminal. To tell the team what they are working on, they retype items into chat or email, or paste a screenshot, and the copy is out of date as soon as they mark something done.

## Outcome

In one step, the person gets a copy of their current list in a form they can paste into team chat or email, and teammates can read it without having the tool.

**Measure:** Two weeks after release, at least 3 of the 5 people we ask say they used it in place of retyping or a screenshot in the past week.

## Scope

**In:**

- A share command that prints a readable snapshot of the whole list, ready to copy and paste.
- A heading on the snapshot that says it is a todo list and the date it was taken.
- Done and open items both included, with done items marked differently.

**Out:**

- A live or synced list that teammates see update. That needs a server, accounts, and conflict handling; it is a separate bet for the product plan, not this spec.
- Teammates adding, editing, or completing items.
- Sending the list anywhere (Slack, email, a link). The person pastes it.
- Choosing which items to share, or hiding private ones. The person edits the pasted text if needed.
- Access control. The snapshot goes wherever the person pastes it; nobody else can reach the list through the tool.
- Any change to how add, list, or done behave.

## Acceptance criteria

- **A1.** When the list has items and the person runs share, every item appears once, in the same order and with the same numbers as `list`.
- **A2.** Each shared item shows its text, whether it is done, and its due date when it has one.
- **A3.** The first line of the snapshot names it as a todo list and gives today's date as YYYY-MM-DD.
- **A4.** In the snapshot, done items are marked `[x]` and open items `[ ]`, as plain text.
- **A5.** Item text appears exactly as stored, including non-English characters and symbols such as `*`, `#`, and `_`.
- **A6.** When the snapshot is pasted into Slack and into an email, a person reading it can tell which items are done and which are due when. (Needs a person to look.)
- **A7.** When the list is empty, share prints the heading and a line saying there are no items, and exits successfully.
- **A8.** When there is no list file yet, share behaves as in A7 and does not create the file.
- **A9.** When the list file is unreadable or not valid, share prints one line naming the file and the problem, exits with a failure code, shows no traceback, and leaves the file unchanged.
- **A10.** With 1,000 items, share prints all 1,000 in under 2 seconds.
- **A11.** After share runs, the list file is byte-for-byte the same as before.

## Notes for the builder

- Today the product is a single-user command-line tool that keeps the list in `todos.json` in the current folder. There are no accounts and no network.
- The snapshot goes to standard output so the person can copy it or redirect it to a file.
- Plain `[x]` / `[ ]` was chosen over a Markdown checklist because it reads the same everywhere, including Slack, which does not render checklists.

## Decisions

## Proof
