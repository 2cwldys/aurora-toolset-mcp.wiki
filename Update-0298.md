<img src="images/header-Update-0298.svg" alt="Update 298: Checks that have nothing to do with a change stay away" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-26 · follows [update 297](Update-0297)

## What changed

- **A new page of the wiki no longer starts the long tests** on Windows and Linux. Before each update a dozen checks look at the project, and each says which folders it looks at. Now it can also say "but not these". So whoever explains something waits for the check of the pages, and for nothing else.
- **The drawings of the docs start only the check of the docs.** They started the long tests as well, although nothing there ever looks at them.
- **Nothing is left out by mistake.** The tests of the code run without the long pages, so none can depend on one unseen. A test that opens a file which its check left out is red.

## What it does for you

Nothing that you would see in the toolset. Explanations and small corrections reach you sooner.

## Good to know

- When in doubt everything runs, as before: after a change to the checks themselves, for a file that no check names, or if there is nothing to compare with.
- **Local agents** nothing changes for them.
- **Pitfalls** none: nothing was broken, it only took longer than it had to.
- **Wiki** none: only the checks of this project are faster.

## Commits in it

- A job is skipped when nothing changed that it ever reads: a page of the wiki no longer starts the long tests

<br>

<div align="center">

⬅️ [Update 297](Update-0297)  ·  🏠 [Home](Home)  ·  [Update 299](Update-0299) ➡️

</div>
