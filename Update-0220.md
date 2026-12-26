<img src="images/header-Update-0220.svg" alt="Update 220: A tool no longer gets the wrong file of the game" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 219](Update-0219)

## What changed

- **Mended:** now and then a tool read a table of the game and got another one, such as spells instead of classes: *"There is no class 'fighter'. There are: Acid Fog, Aid ..."* The same call worked a moment later.
- It happened while the preview page was listing your module: both read the same open file of the game at the same time. They take turns now.

## What it does for you

One fault less that came and went without a reason.

## Good to know

- It costs no time that one could notice.
- **Local agents** gain most: a small model took such an answer for the truth.
- **Pitfalls** two who read one open file at a time get each other's data: it stands in [the list](Pitfalls-for-builders) now.

## Commits in it

- Engine: while the preview page lists your module, a tool no longer gets the wrong file of the game now and then

<br>

<div align="center">

⬅️ [Update 219](Update-0219)  ·  🏠 [Home](Home)  ·  [Update 221](Update-0221) ➡️

</div>
