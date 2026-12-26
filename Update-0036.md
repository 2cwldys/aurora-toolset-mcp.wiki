<img src="images/header-Update-0036.svg" alt="Update 36: The checks pass on every computer" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know)

---

2026-12-24 · follows [update 35](Update-0035)

## What changed

- **One of the tests failed on GitHub:** it compared a folder's short name, such as `RUNNER~1`, with its full one. Now it always compares the full one.
- **A failed check names the test that failed:** GitHub cuts long messages off, and the important part was at the end.

## What it does for you

Nothing changes for you: the tool itself did the right thing all along. The green mark on GitHub can be trusted again.

## Good to know

- `test.cmd` runs the same tests on your own computer. They use a pretend toolset and never touch your mouse or keyboard.

<br>

<div align="center">

⬅️ [Update 35](Update-0035)  ·  🏠 [Home](Home)  ·  [Update 37](Update-0037) ➡️

</div>
