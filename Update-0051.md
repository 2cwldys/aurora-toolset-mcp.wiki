<img src="images/header-Update-0051.svg" alt="Update 51: The local agent reads its own slips" width="100%">

**On this page:** [What changed](#what-changed) · [What it does for you](#what-it-does-for-you) · [Good to know](#good-to-know)

---

2026-12-24 · follows [update 50](Update-0050)

## What changed

- **A step with a small mistake in it no longer ends the work.** The local model sometimes leaves out a word when it calls a tool. Ollama then refused the whole answer with *"expected element type
  &lt;function&gt; but have &lt;parameter&gt;"*, and the agent asked what to build, as if nothing had been said.
- **Now the agent reads what the model meant,** from the model's own words, and goes on. You don't notice it.
- **It happens less often, too:** the model is reminded of the right form.
- **If nobody can read a step, the model writes it again,** by itself, up to six times.
- **What you asked for is never dropped.** Even if all of that fails, "go on" is enough.

## What it does for you

You type your wish once. Whether the model slips on the way is no longer your problem.

## Good to know

- Tried with the 9B model and a wish that failed nine times out of ten before: 32 of 32 steps came through.
- If Ollama itself breaks off in the middle of an answer, the step is repeated as well.
- The mistake is described among the [pitfalls](Guide-pitfalls), so every agent knows it.

<br>

<div align="center">

⬅️ [Update 50](Update-0050)  ·  🏠 [Home](Home)  ·  [Update 52](Update-0052) ➡️

</div>
