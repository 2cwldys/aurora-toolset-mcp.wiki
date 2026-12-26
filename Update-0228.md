<img src="images/header-Update-0228.svg" alt="Update 228: A second Sir Roland leaves the post to the first" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 227](Update-0227)

## What changed

- **A second Sir Roland no longer walks to the post of the first.** Placed from the palette, he had the same tag, and the game finds a post by the tag. Now he gets a number, such as ROLAND_2, and stays where he was put.
  The answer says so.
- It happens only if a post, a place for the night or a round belongs to that tag. A tag that you choose yourself stays as it is.

## What it does for you

Somebody with a name and a post can be copied like anybody else, and the first one keeps his.

## Good to know

- Tried in the real toolset.
- **Not solved by it:** a copy that you place with your own mouse still has the tag of the first.
- **Local agents** need nothing for it: it happens by itself in `place`.
- **Pitfalls** a second copy of somebody with a post: it stands in [the list](Pitfalls-for-builders) now.

## Commits in it

- A second copy of somebody with a post gets a number and stays where it is placed

<br>

<div align="center">

⬅️ [Update 227](Update-0227)  ·  🏠 [Home](Home)  ·  [Update 229](Update-0229) ➡️

</div>
