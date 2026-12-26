<img src="images/header-Update-0078.svg" alt="Update 78: A failed step leaves nothing in the way" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 77](Update-0077)

## What changed

- **A step that fails closes the windows it opened,** with Cancel. Nothing stands in the way of the next one.
- **Questions about spells no longer stop the work.** The toolset doubts the spells of many priests, its own choice included. They keep what they have.
- **The test runs of local models close the toolset at the end,** also when their time is up.

## What it does for you

One mistake stays one mistake. Before, a window that was left open could make everything after it fail.

## Good to know

- Windows that you opened yourself stay open.
- **Local agents** gain most: a small model rarely finds out by itself that a window is open somewhere.

## Commits in it

- A job that failed leaves no window of the toolset open behind it
- A priest with the spells he was given gets made, without a question that nobody answers
- Trials close the toolset before they end, also when their time is up

<br>

<div align="center">

⬅️ [Update 77](Update-0077)  ·  🏠 [Home](Home)  ·  [Update 79](Update-0079) ➡️

</div>
