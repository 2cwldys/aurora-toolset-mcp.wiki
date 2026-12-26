<img src="images/header-Update-0257.svg" alt="Update 257: People in a module with tables of its own" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 256](Update-0256)

## What changed

- **A table of classes without names stops nobody.** With one of its own in which no row had a name, everybody you asked for ended in "KeyError: ''", even a simple guard.
- **An item palette without clothes stops nobody, either.** It ended in "StopIteration". Now somebody keeps what the blueprint has on, and the answer says so.
- **A weapon that your palette doesn't have is told.** The person is made without it, and the answer lists it as not used.

## What it does for you

Modules with rules and items of their own, also half finished ones, can be filled with people.

## Good to know

- A class without a name can't be asked for. Give its row one in `Name`, and "a level 5 warden" works.
- **Local agents** use the same tool, `make_person`.
- **Pitfalls** a pattern made of an empty list fits everywhere: it stands in [the list](Pitfalls-for-builders) now, with its tests.

## Commits in it

- A module with a table of classes or an item palette of its own can have people again

<br>

<div align="center">

⬅️ [Update 256](Update-0256)  ·  🏠 [Home](Home)  ·  [Update 258](Update-0258) ➡️

</div>
