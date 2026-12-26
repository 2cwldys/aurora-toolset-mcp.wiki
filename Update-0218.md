<img src="images/header-Update-0218.svg" alt="Update 218: A hall with its guards is made a good deal faster" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 217](Update-0217)

## What changed

- **People of one kind get their levels once.** For each person with a class and a level the toolset's wizard has to be gone through, about 11 seconds each time. Of six guards alike only the first one goes through it now.
- **The others get what it wrote:** classes, feats, skills and hit points. Name, face, clothes and what they say stay their own.
- Measured in the real toolset: a throne hall with nine people, six of them with levels, takes 64 seconds after your yes instead of 90.

## What it does for you

The more guards, servants or soldiers of one kind, the more time it saves you.

## Good to know

- Somebody with other values, or with something that is left to choose, still goes through the wizard alone.
- If it fails for the first of a kind, the next one takes the turn.
- **Local agents** need nothing for it: it happens by itself in `make_person` and `make_it`.
- **Pitfalls** none that had to be mended. Two that lie in the way of whoever works on it stand in [the list](Pitfalls-for-builders): the wizard chooses feats by chance, and a head stands in a file under two names.

## Commits in it

- People of one kind get their levels once: a hall with its guards is made a good deal faster

<br>

<div align="center">

⬅️ [Update 217](Update-0217)  ·  🏠 [Home](Home)  ·  [Update 219](Update-0219) ➡️

</div>
