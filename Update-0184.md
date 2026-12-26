<img src="images/header-Update-0184.svg" alt="Update 184: Names in another .tlk are noticed" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 183](Update-0183)

## What changed

- **A hak that was made for a module with another .tlk is told apart:** the answer names the tables and rows whose names nobody finds, and what to do about it.
- **New spells, races and classes don't go into such a hak.** The answer offers another name for it.

## What it does for you

The toolset stops with a fault at such a row, and that looked as if the whole module was broken.

## Good to know

- A module has only one .tlk. What was made in a hak for another one is best made anew while this module is open.
- **Local agents** get the same answer, with the name to use instead.

## Commits in it

- Engine: add_haks says which names of a hak nobody finds, because it was made for a module with another .tlk
- Rules: nothing is made in a hak whose older rows have their names in another .tlk than the module uses
- The text of make_rule is shorter again

<br>

<div align="center">

⬅️ [Update 183](Update-0183)  ·  🏠 [Home](Home)  ·  [Update 185](Update-0185) ➡️

</div>
