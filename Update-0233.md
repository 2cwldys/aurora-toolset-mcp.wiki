<img src="images/header-Update-0233.svg" alt="Update 233: A building for your tileset is shown again before it is made" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 232](Update-0232)

## What changed

- **`build_into` works again with the preview on**, which is the usual way. It sets a building into a cliff, a castle wall or the shore. Since [update 84](Update-0084) it only
  answered `TypeError: seen() got multiple values for argument 'name'`. With the preview off it always worked.
- The small made-up game has a palette for its tileset now, and walk maps as the game writes them. So this wish is played on GitHub with each change.

## What it does for you

"Set a boat house at the shore" shows you the building first and makes it after your yes, like everything else.

## Good to know

- Nothing you made before is touched, for nothing was made while it failed.
- **Local agents** had the same error and get the same mend.
- **Pitfalls** a function that is given the values of a tool may have no parameter with one of their names: it stands in [the list](Pitfalls-for-builders) now, with the test that catches it.

## Commits in it

- A building for a cliff, a wall or the shore is shown before it is made again, instead of an error

<br>

<div align="center">

⬅️ [Update 232](Update-0232)  ·  🏠 [Home](Home)  ·  [Update 234](Update-0234) ➡️

</div>
