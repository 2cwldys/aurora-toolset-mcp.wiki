<img src="images/header-Loading-screens-of-your-own-places.svg" alt="Loading screens of your own places: While an area loads, players see that very place, with its people and light" width="100%">

**On this page:** [Say it like this](#say-it-like-this) · [Step by step](#step-by-step) · [When it goes wrong](#when-it-goes-wrong) · [For agents](#for-agents) · [What went wrong here once](#what-went-wrong-here-once) · [Its updates](#its-updates) · [In short](#in-short)

---

While an area loads, players see a picture. Without a word it is one of the game's own. One sentence paints one from your area instead, with its own furniture, light and people.

<div align="center">
<img src="images/loading_throne.webp" alt="A wide loading screen of a throne hall with banners, statues, a king on the throne and a guard beside him, with the name Royal Hall in gold letters" width="100%">
</div>

*"A loading screen of the Royal Hall, of the throne, with its name"*

## Say it like this

| You say | What you get |
|---|---|
| *"A loading screen for the Royal Hall"* | A view of the largest room with people |
| *"Of the throne, with its name"* | It looks at the throne, the name stands in it in the game's letters |
| *"Closer, and darker"* | Nearer to what matters, less light |
| *"In black and white, without people"* | The hall alone, gray |
| *"Like an old painting"*, *"sepia"* | A different look |
| *"Give me the game's own again"* | Back to one of the game's pictures |

## Step by step

### 1. Build the place first
A loading screen is a picture of what is there. Make the hall, set the king and the guard, then ask.

### 2. Ask for it
```python
loading_screen("Royal Hall", how="of the throne, with its name")
```

`"Royal Hall, Crypt"` paints several, `"everywhere"` six areas at a time.

### 3. Change how it looks
```python
loading_screen("Royal Hall", how="closer, darker")
loading_screen("Royal Hall", how="black and white, without people")
```

<div align="center">
<img src="images/loading_closer.webp" alt="The throne hall seen closer and darker: the king on the throne and the guard" width="100%">
<img src="images/loading_bw.webp" alt="The same throne hall in black and white with nobody in it" width="100%">
</div>

Called again, it takes the place of the one before: there is one for each area. It is three times as wide as high.

### 4. Your own picture, or the game's
`picture="C:/pictures/hall.png"` uses a file of yours, `picture="Castle03"` one of the game's. Use only pictures that you may share.

## When it goes wrong

- **It shows an old state.** While a wish is only shown, the picture is painted anew as things come into the area. After it is made, nothing paints it again by itself: `story()` says which area looks different now, with the call that renews it.
- **"By night" looks like day.** On a village outside, asking for night changed little or nothing on the preview. Ask for *"darker"*.
- **Enemies are not in the picture.** They are left out, or the picture would give them away. *"With the monsters"* shows them.
- **The hak grows.** Each screen is about three quarters of a megabyte that players load. In a large module paint only the places that matter.

## For agents

- `guide('loading')`. Call it last, when the area is done.
- The picture is shown only until the user says yes. Nobody has seen it in the game until they do.
- It does not show up for other areas: it has no tileset, so the game never picks it at random.

## What went wrong here once

2 faults were mended here. They are written down so that nobody falls into them again.

<details>
<summary><b>Show them</b></summary>

- **A 0 that was never written** (`libraries/loading/waiting.py`): when the toolset saves an area, it adds fields such as `SunFogAmount` with a 0. Compared with what was planned, each area looked different right after it was made. Whoever compares how two things look counts a 0 like nothing.
- **A painting full of colors that nobody painted** (`libraries/loading/strips.py`): a filter that gives each spot the value that most around it have does so for red, green and blue apart, and mixes them anew. So it goes over the numbers of a palette: there each number is one paint.

</details>

## Its updates

- [Update 307](Update-0307): The wiki explains armor, monsters, spells, sounds, tilesets, scripts and releases

## In short

What an agent reads before each such job: [Loading screens](Guide-loading).

<br>

<div align="center">

⬅️ [Sounds from a sentence](Sounds-from-a-sentence)  ·  🏠 [Home](Home)  ·  [Spells, classes and races of your own](Spells-classes-and-races-of-your-own) ➡️

</div>
