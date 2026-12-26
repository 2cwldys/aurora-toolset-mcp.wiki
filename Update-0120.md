<img src="images/header-Update-0120.svg" alt="Update 120: Things find their place in small areas" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 119](Update-0119)

## What changed

- **Placing things works in small new areas, too.** In some areas the toolset puts its camera over the southwest corner instead of the middle. The agent then didn't find the outline of the area, and placed nothing.
- It now looks where the camera really stands, and moves it.

## What it does for you

Fewer jobs that stop with *"the outline wasn't found"*.

## Good to know

- Found while a helper built a fresh area of 4 x 4 tiles.
- **Local agents** place through the same code, so they get the repair as well.

## Commits in it

- Things can be placed in areas where the toolset puts its camera over the corner instead of the middle

<br>

<div align="center">

⬅️ [Update 119](Update-0119)  ·  🏠 [Home](Home)  ·  [Update 121](Update-0121) ➡️

</div>
