# Share my todo list with my team

> **Status:** Draft
> **Agreed:** —
> **Roadmap:** none

## Problem

Someone who keeps their work in this todo list has no way to show it to their team. When a teammate or lead asks "what are you on, and what's due?", they retype or screenshot the list into chat, or answer from memory. That costs a few minutes each time and the answer is often incomplete or out of date. (assumed)

## Outcome

The person can hand their team an accurate, readable copy of their current list, including what is done and what is due, in under a minute, without retyping anything. Teammates can read it without installing the app. (assumed)

**Measure:** Ask the person after two weeks of use: in the last week, how many times did they share their list by copying the app's output instead of retyping or screenshotting it? Target: every time they shared. (assumed)

## Scope

**In:**

- A command that prints the whole list as a read-only snapshot, formatted to paste into team chat or email: each item, whether it is done, and its due date. (assumed)
- The date the snapshot was taken, so readers know how current it is. (assumed)

**Out:**

- Live or synced sharing. Teammates get a copy; it does not update when the list changes. (assumed)
- Teammates editing, ticking off, or adding to someone else's list. (assumed)
- Accounts, teams, invitations, or permissions. The app has no notion of users today. (assumed)
- Sending anything. The app never posts to chat, email, or any network service; the person pastes the snapshot themselves. (assumed)
- Choosing which items to include or hide. It is the whole list or nothing. (assumed)
- The person's name in the snapshot. They are posting it themselves, so the channel already shows who sent it. (assumed)
- Spreadsheet export. That is the separate CSV export work already in progress.

## Acceptance criteria

- **A1.** When the person runs the share command with a list of open and done items, the output lists every item in the same order and numbering as `list`.
- **A2.** In the share output, each done item is marked as done and each open item is marked as not done, with a mark that is visibly different between the two (for example `[x]` and `[ ]`).
- **A3.** In the share output, each item with a due date shows that date as `YYYY-MM-DD`; items without a due date show no date text.
- **A4.** The first line of the share output states the date the snapshot was taken, as `YYYY-MM-DD`, matching the computer's current date.
- **A5.** When the share output is pasted into a team chat (Slack or Teams) and into a plain-text email, it reads as a checklist with one item per line and no stray formatting characters. (Checked by a person looking.)
- **A6.** Running the share command does not change the stored list: the saved list is byte-for-byte the same before and after.
- **A7.** Running the share command makes no network connection.
- **A8.** When the person has no list yet, or the list is empty, the share command prints the snapshot date and the line `No todos.`, and exits successfully.
- **A9.** When the stored list cannot be read (for example the file is not valid list data), the share command prints a one-line message saying the list could not be read, prints no partial list, exits with a failure status, and leaves the file unchanged.
- **A10.** Item text containing characters that chat apps treat as formatting (`*`, `_`, `` ` ``, `#`, `>`, `[`, `]`) appears in the share output exactly as the person typed it.
- **A11.** Item text containing non-English characters and emoji (for example `café ☕ 日本`) appears in the share output exactly as typed.
- **A12.** With a list of 1,000 items, each with 500 characters of text, the share command prints all 1,000 items in under 2 seconds.
- **A13.** The usage message shown when the app is run with no command lists the share command.

## Notes for the builder

- The app is a single-user command-line tool that keeps its list in a local file. There are no users, server, or network today, and this change should not add any.
- The CSV export branch (`todo-csv-export`) touches the same command handling; expect to reconcile with it.

## Decisions

## Proof
