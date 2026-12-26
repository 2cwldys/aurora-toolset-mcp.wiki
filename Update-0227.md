<img src="images/header-Update-0227.svg" alt="Update 227: Your own monsters lie among your blueprints, and Wolf is called Wolf" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 226](Update-0226)

## What changed

- **A monster of your own is among your own blueprints now, also when it is made at once.** Its blueprint lay in the hak then, where nobody can open it in the toolset, and `edit_blueprint` took it for one of the game. Now
  only the body, its pictures, its sounds and its rows are in the hak.
- **New wolves, spiders, skeletons and zombies stand in the palette.** For 34 bodies of the game `make_monster` made one that the toolset showed nowhere, so nobody could place it. It also had the strength of a ranger's
  companion or a summoned creature; now it is that of the plain one.
- **You name a body as you would say it:** *"Wolf"*, *"Stone Golem"*, *"Giant Spider"*. Until now only the game's own names were found, such as Dog_Wolf.

## What it does for you

*"Make me a green wolf, half as large again"* works with one wish: it is made, it is in the palette, and you can change it and place it like any other.

## Good to know

- Tried in the real toolset: made, changed, placed, and made anew.
- Somebody has such a monster in a hak already? It stays there. Is it made again, both change.
- *"Giant"* or *"Dragon"* alone may be many: the answer names some of them.
- **Local agents** save a step: `add_haks` isn't needed after `make_monster`.
- **Pitfalls** a blueprint that the palette hides, one that lies in the hak, and names that only the game uses: all three stand in [the list](Pitfalls-for-builders) now.

## Commits in it

- Creatures are found as people call them: Wolf, Stone Golem, Giant Spider
- New wolves, spiders, skeletons and zombies stand in the palette and can be placed
- A new monster lies among the user's own blueprints, also when it is made at once

<br>

<div align="center">

⬅️ [Update 226](Update-0226)  ·  🏠 [Home](Home)  ·  [Update 228](Update-0228) ➡️

</div>
