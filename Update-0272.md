<img src="images/header-Update-0272.svg" alt="Update 272: The local model stops at once" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 271](Update-0271)

## What changed

- **When you start a game,** the graphics card is free at once. Before, a model that had just been asked something kept it until its next word, and that could take a minute.
- **Esc stops at once, too,** also while the model is still loading or reading.

## What it does for you

Your game gets the whole graphics card from the start.

## Good to know

- It asks for the stop ten times a second.
- **Local agents** lose nothing: what was made is saved, and you go on with your next sentence.
- **Pitfalls** why nobody else can wake a program that waits for an answer on Windows stands in [the list](Pitfalls-for-builders) now.

## Commits in it

- The local model stops at once when a game begins or Esc is pressed, also before its first word

<br>

<div align="center">

⬅️ [Update 271](Update-0271)  ·  🏠 [Home](Home)  ·  [Update 273](Update-0273) ➡️

</div>
