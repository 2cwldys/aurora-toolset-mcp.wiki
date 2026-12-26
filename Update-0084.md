<img src="images/header-Update-0084.svg" alt="Update 84: Tilesets are a library" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 83](Update-0083)

## What changed

- **Making and changing tilesets is a library now:** `libraries/tilesets`. New tilesets, changed ones, and buildings set into cliffs and walls belong to it.
- What the engine needs for painting ground stayed in the engine.

## What it does for you

Nothing changes in how you ask. Without this library the engine still starts and paints; with it, it also makes tilesets.

## Good to know

- The tile maker keeps its folder, `nwntilemaker`.
- **Local agents** find its tools as soon as a request speaks of tilesets.

## Commits in it

- Tilesets are a library of their own: changing one, making one from nothing, and buildings set into cliffs and walls

<br>

<div align="center">

⬅️ [Update 83](Update-0083)  ·  🏠 [Home](Home)  ·  [Update 85](Update-0085) ➡️

</div>
