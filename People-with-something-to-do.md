<img src="images/header-People-with-something-to-do.svg" alt="People with something to do: A king on his throne, guests at the table, a jester who dances, guards who greet dwarves" width="100%">

**On this page:** [Say it like this](#say-it-like-this) · [Step by step](#step-by-step) · [When it goes wrong](#when-it-goes-wrong) · [For agents](#for-agents) · [What went wrong here once](#what-went-wrong-here-once) · [Its updates](#its-updates) · [In short](#in-short)

---

Say who is there and what they do, a line each. Everybody gets a place that makes sense in the room as it stands.

<div align="center">
<img src="images/life_hall.webp" alt="A throne hall from above: guests sit at a long table, a jester dances in the middle, a king sits on the throne and braziers burn" width="100%">
</div>

## Say it like this

```python
make_person("""a king with a golden crown who sits on the throne
four noble guests who sit at the table and talk with each other
two guards in plate at the door
a jester who dances
a maid who sweeps between the table and the fireplace
The guard greets dwarves with 'Well met, cousin!'""", area="Royal Hall")
```

| Words | What happens |
|---|---|
| *sit, stand guard, patrol, dance, drink, sleep ...* | The movement and the place for it |
| *"at the bar", "in the corner", "next to the well"* | Where |
| *"by day ... at night sleeps in the inn"* | A day and a night place, linked areas walk there |
| *"greets dwarves with ...", "runs away when attacked"* | How they react to players |
| *"players can sit on the chairs"* | Up to 60 chairs become usable |

## Step by step

### 1. Say all of it in one call
The answer names each place: here the king on the throne, the guests at the table talking, two guards at the door, the jester in the open middle.

<div align="center">
<img src="images/life_throne.webp" alt="The king with a golden crown sits on his throne, a jester in green and purple dances before him" width="80%">
</div>

### 2. Read what did not fit
"NOT as said" and "Not used" name what did not work, such as a shop with no trader. The answer also names who has nothing to say: ask for lines.

### 3. Change somebody who is there
*"The king sits on the throne"* moves the king you have. What an earlier call made for them is cleared away.

## When it goes wrong

- **Somebody stands in a strange spot.** Say where, with the name of a thing in the room.
- **Nobody says anything.** `make_person("everybody has something to say", area=...)`, or write a conversation.
- **A reaction does not show on the preview.** It is a script: only the game tells whether it does it. Try it there.

## For agents

- `guide('life')` for all movements, places and reactions. Take the user's sentences as they are.
- Tell the user every "NOT as said".
- A patrol makes waypoints named after the person: move them in the toolset to change the way.

## What went wrong here once

11 faults were mended here. They are written down so that nobody falls into them again.

<details>
<summary><b>Show them</b></summary>

- **What several do was understood of one alone** (`libraries/life/doing.py`): the patterns knew "pours" and "plays", and not "servants pour" and "two bards play". So they stood there, and the answer said "Not used". The other form counts only behind several people: "guests with bread and drink" carry it.
- **"There and back" is one way** (`libraries/life/doing.py`): behind "walks from the quay to the inn" the words "and back" were told as not used, though every patrol comes back.
- **No seat isn't always a mistake** (`libraries/life/living.py`): a beggar in the street stood up because no chair was there. Who begs, plays or is a prisoner sits on the ground, and outside everybody does who is no lord. At a table nobody does.
- **A crowd that isn't called by a trade stands in rows** (`libraries/life/doing.py`): "twelve people live there" stood in three straight lines, because nobody knew what "people" do. Words for anybody at all (people, folk, onlookers, neighbors) count as guests and mingle.
- **"Two nobles talk beside the throne" sat on a bench at the other wall** (`libraries/life/living.py`): nobles sit as a rule, and a throne is a seat, so the nearest free seat was looked for. Beside, before and behind a throne people stand.
- **"Two guards stand behind the king" stood at the door** (`libraries/life/company.py`): the king of the same text wasn't placed yet when their turn came. Who stands before, behind or beside somebody waits for that one now, also over several steps.
- **A merchant stood in the kitchen, because a cook was in the same sentence** (`libraries/life/living.py`): the room for all who have no place of their own is the one that suits most of them, and the cook's stove counted, too, though the kitchen was said for the cook alone. Only those without a room count now.
- **"Two servants bow to the king" stood there, and "bow" was not used** (`libraries/life/doing.py`): the script has had the movement for long, but only for a line such as "*bows*". `GESTURES` turns the words into that line: bow, curtsy, salute, wave, greet, yawn, cough, whistle.
- **The king's guards stood before his table with their backs to the guests** (`libraries/life/company.py`): chairs took the places at both sides of the throne, and the next free spot was in front. They stand behind the chairs now. Two thrones count as one thing, or one guard stands between king and queen.
- **"NOT as said: no seat is free for the queen", though nobody said that she sits** (`libraries/life/company.py`): what somebody does by habit was told like a wish. A small model then tries to mend what is fine. `note(..., said=False)` for all that nobody asked for.
- **A word means one thing inside and another outside** (`libraries/life/company.py`): "near the inn" was the table of the smith, for in a tavern "the inn" is its bar and its tables. In a street it is the building, and if none stands there, the answer says so.

</details>

## Its updates

- [Update 308](Update-0308): The wiki explains busy people, textures, a story that stays, helpers and Linux servers

## In short

What an agent reads before each such job: [People with something to do](Guide-life).

<br>

<div align="center">

⬅️ [People from one sentence](People-from-one-sentence)  ·  🏠 [Home](Home)  ·  [Conversations and voices](Conversations-and-voices) ➡️

</div>
