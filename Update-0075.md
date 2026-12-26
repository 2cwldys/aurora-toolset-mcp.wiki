<img src="images/header-Update-0075.svg" alt="Update 75: Patience with a toolset that is loading" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 74](Update-0074)

## What changed

- **While the toolset is loading something, the program waits for it,** up to a minute longer than usual.
- Before, it gave up after 10 seconds. A window that opened later then stood in the way of every step that followed.
- If the toolset listens and nothing opens, it still says so after the usual time.

## What it does for you

Opening a person with much to wear, or a large area, no longer breaks off a request.

## Good to know

- The toolset hears nothing while it loads. That is how the program knows the difference between "still loading" and "nothing is coming".
- **Local agents** gain most: a small model that met such a window repeated the same step again and again.

## Commits in it

- A window that takes long to open is waited for, not given up after 10 seconds

<br>

<div align="center">

⬅️ [Update 74](Update-0074)  ·  🏠 [Home](Home)  ·  [Update 76](Update-0076) ➡️

</div>
