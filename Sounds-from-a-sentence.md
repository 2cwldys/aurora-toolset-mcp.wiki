<img src="images/header-Sounds-from-a-sentence.svg" alt="Sounds from a sentence: Crows by day, a waterfall heard from 30 m, a door that creaks: said in a sentence, chosen by listening" width="100%">

**On this page:** [Say it like this](#say-it-like-this) · [Step by step](#step-by-step) · [When it goes wrong](#when-it-goes-wrong) · [For agents](#for-agents) · [What went wrong here once](#what-went-wrong-here-once) · [Its updates](#its-updates) · [In short](#in-short)

---

The agent cannot hear. You can. So it looks for sounds by words, the page plays them, and you press **Take it** on the one you like. For the rest, one sentence says what sounds, when, how often, how far and how loud.

<div align="center">
<img src="images/sounds_find.webp" alt="The page for the words old door creaks: a list of sounds, each with a play button, a picture of its wave, its length and a button Take it" width="100%">
</div>

## Say it like this

| You say | What you get |
|---|---|
| *"Crows now and then by day, everywhere"* | Two crow calls of the game by turns, every 20 to 30 seconds, only by day, in the whole area |
| *"A waterfall, heard 30 m far, next to the well"* | A loop without a gap at the well, heard up to 30 m |
| *"A crackling fire, very quietly, at night, next to the well"* | A quiet loop by night |
| *"Make the crows quieter"* | The same sound, softer, also where it is placed |
| *"Find me a sound like an old door"* | A list to listen to |

## Step by step

### 1. Listen first
```python
find_sounds("old door creaks", where="game")
```

Each line has a name in front, such as `as_cv_woodframe1`. That name is the sound: give it to `make_sound` in `sounds`. `where="made"` shows the ones made on your computer, and `where="online"` looks for free ones on the internet. Before anything goes out you are asked, and only the words you search for are sent.

### 2. Put it into an area
```python
make_sound("a waterfall, heard 30 m far, next to the well", area="Millbrook")
```

<div align="center">
<img src="images/sounds_well.webp" alt="A village on the preview page with a ring of light beside the well, where the new sound stands" width="100%">
</div>

The ring by the well is where the new sound stands. If you say no distance, a sound at a spot is heard 15 m far, and one without a spot in the whole area.

### 3. The words that count

| About | Words |
|---|---|
| How often | on and on, now and then, every 20 to 40 seconds, often, rarely, once (for scripts) |
| When | by day, at night, at dawn, in the evening, at midnight, from 20 to 5 o'clock |
| Where | everywhere, heard 30 m far, around the tomb |
| How loud | loud, quietly, very quietly |

### 4. Build a place in layers
One quiet thing for the whole area (wind, a crowd), then what stands there (a fire, a stream, a mill), then a few single sounds now and then. Too much is worse than too little: the game plays only a few loops at a time.

## When it goes wrong

- **A sound you did not ask for appears.** In *"a waterfall, heard 30 m far, next to the mill"* the word *mill* also made a sound of a mill wheel, and nothing called *mill* stood there to put it next to. Say the name of the thing as it is listed, and read the answer.
- **"Not placed: nothing is called ..."** The answer lists what stands there. Use one of those names.
- **None of them fits.** Ask for free ones from the internet, or give a .wav or .mp3 file that you may use.
- **A sound from the internet with "CC BY".** Its author has to be named where the module is published. `credits.txt` in the hak keeps the names.

## For agents

- `guide('sounds')`. Say honestly that you cannot hear: let the user listen and take one.
- A sound of the game needs no hak. Others go into the hak `my_things`, and players need it.
- Give the same `name` again to change a sound. Only what you say changes.
- Read the answer: it says what was made, what was placed and what was not.

## What went wrong here once

1 faults were mended here. They are written down so that nobody falls into them again.

<details>
<summary><b>Show them</b></summary>

- **"Other music plays there", about the tune that was made for it** (`libraries/sounds/listened.py`): rows were compared with those that the game has for a tavern, and a row of one's own is none of these. Whatever stands behind the last row of the game was put there on purpose. `test_listened.py`.

</details>

## Its updates

- [Update 307](Update-0307): The wiki explains armor, monsters, spells, sounds, tilesets, scripts and releases

## In short

What an agent reads before each such job: [Sounds](Guide-sounds).

<br>

<div align="center">

⬅️ [Ambushes and waves](Ambushes-and-waves)  ·  🏠 [Home](Home)  ·  [Music for every place](Music-for-every-place) ➡️

</div>
