<img src="images/header-Update-0073.svg" alt="Update 73: What a cut-off toolset had is kept" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 72](Update-0072)

## What changed

- **When the agent's own toolset was cut off,** by a crash or a power cut, the next one doesn't stop at the question whether to destroy what it had.
- **What it had goes into the backups** first, so nothing is lost.

## What it does for you

Work goes on by itself after a crash, and the last minutes before it can still be brought back.

## Good to know

- Only for toolsets that the agent started. If the toolset asks about work of yours, you are asked.
- **Local agents** get it by themselves.

## Commits in it

- A toolset of the agent that was cut off no longer stops the next one: what it had is kept in the backups

<br>

<div align="center">

⬅️ [Update 72](Update-0072)  ·  🏠 [Home](Home)  ·  [Update 74](Update-0074) ➡️

</div>
