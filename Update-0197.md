<img src="images/header-Update-0197.svg" alt="Update 197: Checks are much faster" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 196](Update-0196)

## What changed

- **A heavy check runs at the quarter of the processor that it may have.** One limit within another had made it a quarter of a quarter.

## What it does for you

All checks before an update took 190 seconds here, and between 500 and 880 before. Your computer is as free as it was.

## Good to know

- What programs may use is set in `limits.ini`, see [docs/USING.md](Using-it).
- **Local agents** wait less for their turn, too.

## Commits in it

- Engine: a limit for the processor within another one is no part of it, so checks that wait for their turn are four times as fast

<br>

<div align="center">

⬅️ [Update 196](Update-0196)  ·  🏠 [Home](Home)  ·  [Update 198](Update-0198) ➡️

</div>
