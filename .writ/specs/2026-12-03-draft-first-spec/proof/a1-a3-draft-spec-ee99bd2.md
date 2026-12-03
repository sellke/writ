# Share my todo list with my team

> **Status:** Draft
> **Agreed:** —
> **Roadmap:** none

## Problem

Someone who keeps their todos in `todo.py` works on a team, and their teammates cannot see what they are working on or what is due (assumed). The list lives only in a file on their own machine. Today they cope by reading it out at standup or retyping it into chat, and the copy is out of date by the next `add` or `done` (assumed).

## Outcome

Teammates can see each person's current list, including what is done and what is due, without asking for it and without the owner doing anything after the first setup.

**Measure:** Two weeks after release, at least three people on one team have sharing turned on, and they report that nobody reads or retypes their list at standup any more (assumed).

## Scope

**In:**

- Turning sharing on once, by naming a folder the team already shares (a synced drive or a shared network folder) and the name to share under (assumed).
- Keeping the shared copy current: every `add` and `done` after that also updates the shared copy (assumed).
- Showing everyone's lists from that folder in one command (assumed).
- Turning sharing off, which also removes the owner's shared copy (assumed).

**Out:**

- Deciding who can see the lists. Whoever can open the folder can read them; the folder's own permissions are the only control (assumed).
- Changing a teammate's list, assigning todos to someone else, comments, or notifications.
- Keeping some todos private. Once sharing is on, every todo is shared, done ones included (assumed).
- Accounts, a server, or a website. Teammates read the lists with `todo.py` (assumed).
- Sending the list to chat or email.
- Any change to how `add`, `list`, and `done` behave for someone who has not turned sharing on.

## Acceptance criteria

Setting up

- **A1.** When the person runs `todo.py share --to <folder> --as <name>` and the folder exists, their whole list appears in that folder under `<name>`, and the command prints `sharing as <name> in <folder>` and exits 0.
- **A2.** When `<folder>` does not exist or cannot be written to, `share` prints an error naming the folder, exits non-zero, and later `add` and `done` commands do not try to share.
- **A3.** When `<name>` is empty or contains `/`, `\`, or `..`, `share` prints an error naming the problem and exits non-zero, and nothing is written to the folder.
- **A4.** When a list under `<name>` already exists in that folder and this directory is not the one sharing it, `share` prints `<name> is already taken in <folder>`, exits non-zero, and leaves that list unchanged (assumed).
- **A5.** After `share` succeeds, a later run of any command from the same directory still shares as `<name>` in `<folder>` without the options being given again.

Staying current

- **A6.** After sharing is on, when the person runs `add` or `done`, the next `todo.py team` run by any teammate shows that change.
- **A7.** When the folder cannot be reached during an `add` or `done`, the change is still saved to the person's own list, the command prints `not shared: <folder> unavailable`, and exits 0.
- **A8.** After a run that printed `not shared`, the next successful `add` or `done` brings the shared copy fully up to date, including the change that was missed.

Seeing the team

- **A9.** `todo.py team` prints one section per shared list in the folder, sorted by name, each headed by the name and followed by that person's todos in the same line format `list` uses.
- **A10.** A shared list with no todos shows its name followed by `(no todos)`.
- **A11.** When one file in the folder cannot be read as a shared list, `team` shows every other list, adds the line `<file>: could not be read`, and exits 0.
- **A12.** When sharing is not set up, `team` prints `Sharing is not set up. Run: todo.py share --to <folder> --as <name>` and exits non-zero.
- **A13.** With 20 shared lists of 200 todos each in the folder, `team` finishes in under 2 seconds on the person's machine (assumed).

Turning it off

- **A14.** `todo.py unshare` removes the person's shared list from the folder, prints `stopped sharing`, and exits 0; later `add` and `done` commands do not touch the folder.
- **A15.** `unshare` when sharing is not on prints `Sharing is not on.` and exits 0.

Nothing else changes

- **A16.** For a person who never ran `share`, `add`, `list`, and `done` print exactly what they print today and create nothing outside the current directory.
- **A17.** The shared copy contains each todo's text, whether it is done, and its due date, and nothing else from the person's machine.

## Notes for the builder

- Two people on the same shared folder may run commands at the same moment. Each person writes only their own list, so this should not lose anyone's todos.
- The request was "share their todo list with their team". This draft reads that as ongoing visibility, not a one-off copy, because `todo.py list` already produces a copy someone can paste.

## Decisions

## Proof
