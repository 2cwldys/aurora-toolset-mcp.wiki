<img src="images/header-Tails-wings-and-horns.svg" alt="Tails, wings and horns: In the colors of skin and hair, with movements of their own" width="100%">

**On this page:** [Say it like this](#say-it-like-this) · [Step by step](#step-by-step) · [When it goes wrong](#when-it-goes-wrong) · [For agents](#for-agents) · [Its updates](#its-updates) · [In short](#in-short)

---

There is no tool for them. You say them in the sentence about somebody, and they grow in that person's own colors.

<img src="images/bodies_three.webp" alt="A red tiefling with horns and a tail, a green man with green bat wings and a tail, and a woman in white with feathered wings" width="100%">

## Say it like this

| You want | Say |
|---|---|
| A tiefling | *"a red skinned tiefling with a long forked tail with a black tip and ram horns"* |
| Wings | *"a green skinned man with bat wings and a long spiked tail"* |
| An angel | *"a woman with angel wings in a white robe"* |
| For somebody who is there | *"give the guard a spiked tail"* |
| Other colors later | *"green skin"*, with their name |

## Step by step

**1. Make somebody.** The words for tail, wings and horns stand in the same sentence as the rest.

```python
new_area(name="The Armory", tileset="City Interior 2")
make_person(who="a red skinned tiefling named Vex with a long forked tail with a black tip and ram horns", area="The Armory")
```

**2. Look from all sides.** The tail moves with the body. From the side you see its shape and its points.

<img src="images/bodies_tails.webp" alt="Seen from the side: a long green tail with brown spikes, a red tail, and a white feathered wing" width="80%">

**3. Look from behind** for wings. The feathers are the game's own.

<img src="images/bodies_angel.webp" alt="Seen from behind: a woman in a white robe with two large grey feathered wings" width="50%">

**4. Change them later.** Another skin brings tail and horns along in the new color.

```python
make_person(who="green skin", name="Vex")
make_person(who="a guard", area="The Armory")
make_person(who="give the guard a spiked tail")
```

<details><summary><b>Which forms there are</b></summary>

| | Forms |
|---|---|
| Tail | spade, whip, forked, spiked, ridged, scaled, short; cat, fox, wolf |
| Wings | dragon, bat, demon, angel, bird, butterfly |
| Horns | ram, straight, swept, bull, stubs, broken |

</details>

> [!NOTE]
> Horns make a new head in your own hak, with the face of this person. The area needs that hak, as for other new things.

## When it goes wrong

| What you see | Why | What helps |
|---|---|---|
| The toolset shows the tail in other colors than the page | Tails and wings are pictures painted in the wearer's colors. The toolset's color window does not change them | Change the skin with `make_person`, not in the toolset |
| Wings are not there | A cloak hides them | Take the cloak off |
| A dragon or a wolf got no tail | Only people whose body is made of parts can have them | Ask for another creature |
| A small tail on a dwarf | Dwarves, gnomes and halflings get a smaller one | Say "a long tail" and look at it |

## For agents

- No tool of its own: put the words into `make_person`. For somebody who is there, name them.
- Look at the page's picture from behind before you say that the wings are there.
- "the game's devil tail" or "the game's demon wings" takes the game's own, not a new one.

```python
make_person(who="a cat's tail", name="Old Marta")
```

## Its updates

- [Update 307](Update-0307): The wiki explains armor, monsters, spells, sounds, tilesets, scripts and releases

## In short

What an agent reads before each such job: [Tails, wings and horns](Guide-tails).

<br>

<div align="center">

⬅️ [Gear with a name and magic](Gear-with-a-name-and-magic)  ·  🏠 [Home](Home)  ·  [Monsters of your own](Monsters-of-your-own) ➡️

</div>
