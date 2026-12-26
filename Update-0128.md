<img src="images/header-Update-0128.svg" alt="Update 128: Side by side, and beside a room" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 127](Update-0127)

## What changed

- **Things side by side are no longer mixed up.** What a click had set on a roof or in a tree is put on its spot right after placing. With a torch and a banner next to each other, the second was looked for where the first had just been taken away.
- **One thing that can't be found there no longer makes the whole call fail.** Everything is placed and saved, and the answer names what you should look at.
- **`next_to` takes a room, too:** "Kitchen" or "Dining Hall" means its middle. "Long Table" finds the "Table, Long".
- **A wrong name lists the 12 closest names**, no longer all of the area.

## What it does for you

Big wishes with many things go through in one go more often, and an answer that has to say no stays short enough to be read.

## Good to know

- It came from a trial in which the 9B model filled a castle hall with 24 people and two long tables.
- **Local agents** gain the most: a list of 80 names took the room in their head that they needed for the wish.

## Commits in it

- Engine: new things side by side are put right each by its own name, and a thing may stand next to a room

<br>

<div align="center">

⬅️ [Update 127](Update-0127)  ·  🏠 [Home](Home)  ·  [Update 129](Update-0129) ➡️

</div>
