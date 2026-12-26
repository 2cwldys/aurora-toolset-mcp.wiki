<img src="images/header-Update-0331.svg" alt="Update 331: The tests on GitHub are done in half the time" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-26 · follows [update 330](Update-0330)

## What changed

- **Two computers share the tests on GitHub**, for Windows and for Linux through Wine. Each test runs on one of them, and the long ones are spread evenly.

## What it does for you

Whoever sends in a change knows sooner whether it is good. And no change is turned away any more only because GitHub's computers had a slow day: one job had needed 14 of its 15 minutes.

## Good to know

- On your own computer nothing changes: `test.cmd` runs all of them. With `--part 1/2` it runs every second file.
- Reckoned from the times of each file here, both halves take about the same. On GitHub this is the first run with it.
- **Local agents** nothing to do for them.
- **Pitfalls** one new entry in [the list](Pitfalls-for-builders): a job that is cut off although no test waits for anything.
- **Wiki** small: [How everything is tested](How-it-is-tested)

## Commits in it

- Two computers share the tests on GitHub, so no job runs out of time

<br>

<div align="center">

⬅️ [Update 330](Update-0330)  ·  🏠 [Home](Home)

</div>
