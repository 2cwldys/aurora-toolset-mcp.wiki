<img src="images/header-The-story-of-your-module.svg" alt="The story of your module: What you wished and decided is written down, so the next talk goes on where this one ended" width="100%">

**On this page:** [Say it like this](#say-it-like-this) · [Step by step](#step-by-step) · [When it goes wrong](#when-it-goes-wrong) · [For agents](#for-agents) · [Its updates](#its-updates) · [In short](#in-short)

---

A talk ends and the agent forgets. The module's **story** does not: each wish is written into a small text file on your computer, with what came of it.

<div align="center">
<picture>
<source media="(max-width: 600px)" srcset="images/flow_story_tall.svg">
<img src="images/flow_story.svg" alt="A wish goes into the module's story file, and the next talk goes on from there" width="90%">
</picture>
</div>

## Say it like this

- *"Where were we?"*, *"What is left to do?"*
- *"Did we talk about the cellar?"*
- *"The cellar comes later."*
- *"Forget the cellar."*

## Step by step

### 1. Ask where you were
`story()` answers with all of it in short, and what is still open: people who say nothing, doors that lead nowhere yet. `story(ask="cellar")` gives only what is about these words.

<div align="center">
<img src="images/story_table.webp" alt="Guests sit at a long table with plates, in a hall lit by braziers" width="50%">
</div>

### 2. Keep a decision

```python
story(keep="the cellar comes later")
```

It answers *"Kept for this module, also for later talks"*, and `story()` then shows it under **Decided**. `story(keep="forget the cellar")` takes it out again.

### 3. Read the file yourself
It lies at `workspace/projects/NAME.md`. You may change it, delete it, or write notes of your own into it: the agent finds those too.

## When it goes wrong

- **The story is empty.** Nothing is written down of what was only shown to you, only of what was made.
- **The copy and the module have different stories.** They do not: both have one.
- **You told something about your whole world.** That belongs into `world`, and what you like in every module into `prefer`.

## For agents

- `story()` at the start of a talk on a module that exists. Ask before you make something that may be there already.
- For each larger wish, `story(keep="wish: ...")` with the user's own words: the next talk then knows why it is there.
- What you learned about the toolset goes into `save_note`, not into the story.

## Its updates

- [Update 308](Update-0308): The wiki explains busy people, textures, a story that stays, helpers and Linux servers

## In short

What an agent reads before each such job: [The story of a module](Guide-memory).

<br>

<div align="center">

⬅️ [Haks, your own and others'](Haks-your-own-and-others)  ·  🏠 [Home](Home)  ·  [A helper of your own](A-helper-of-your-own) ➡️

</div>
