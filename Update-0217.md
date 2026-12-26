<img src="images/header-Update-0217.svg" alt="Update 217: Whoever comes later gets nobody else&#x27;s post" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know) · [Commits in it](#commits-in-it)

---

2026-12-25 · follows [update 216](Update-0216)

## What changed

- **Each of several has a tag of its own now:** two guards are GUARD_1 and GUARD_2. Until now the last of them kept GUARD, the tag that the palette gives.
- **So whoever comes later gets nobody else's post.** The game finds the posts and the rounds of somebody by the tag. One more guard from the palette, also one that you put there by hand, had the tag of the last one, and
  both of them walked to one spot.
- The same for a single *"guard who patrols the hall"*: more of his kind may follow.

## What it does for you

Fill your castle in as many steps as you like, with a wish or with your own mouse: every guard keeps his own door.

## Good to know

- Somebody with a name of their own keeps the tag: *"Sir Roland: a knight who guards the door"*. Scripts and quests ask for him by it.
- Whoever is in your module already keeps the tag that you know, also when they get something to do.
- **Not solved by it:** a second copy of Sir Roland himself, placed later, still shares his post. Make another person for that.
- **Local agents** need nothing for it: it happens by itself in `make_person` and `new_area`.
- **Pitfalls** two people with one tag share a post, and a kept result that somebody writes into by hand: both stand in [the list](Pitfalls-for-builders) now.

## Commits in it

- Life: whoever comes later gets nobody else's post

<br>

<div align="center">

⬅️ [Update 216](Update-0216)  ·  🏠 [Home](Home)  ·  [Update 218](Update-0218) ➡️

</div>
