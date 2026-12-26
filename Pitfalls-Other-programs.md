<img src="images/header-Pitfalls-Other-programs.svg" alt="Pitfalls: Other programs: 4 things that went wrong once, and what keeps them away" width="100%">

4 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. ["Blender doesn't start: The system cannot find the file specified", though it is in its place](#p1)
2. [A black window flashes up](#p2)
3. [The unseen browser never takes its picture](#p3)
4. [A child or a halfling woman speaks, and nobody understands a word](#p4)

<a id="p1"></a>

### 1. "Blender doesn't start: The system cannot find the file specified", though it is in its place

Where: (`blender.py`): seen once, in the middle of a run, and never again by itself. Most likely its bridge looked for the line to Blender where nobody answered yet, or found the entry of an ended one with the same number. It is tried three times, and entries of our own are taken away; `test_a_start_that_fails_once_is_tried_again_and_its_entry_is_gone_at_the_end`.

<a id="p2"></a>

### 2. A black window flashes up

Where: (`outside.py`, `browser.py`): each program that is started needs `creationflags=NO_WINDOW`.

<a id="p3"></a>

### 3. The unseen browser never takes its picture

The preview page keeps a line open to its server, so for `--screenshot` it is never finished. Ask through the debugging port, or take the picture that the page itself sends.

<a id="p4"></a>

### 4. A child or a halfling woman speaks, and nobody understands a word

Where: (`libraries/speech/casting.py`): a voice sounds smaller when it is played faster, and a woman's voice from Windows bears that only down to 0.95. Below it the speech recognition of Windows found 0 of 12 words instead of 9. `casting.SMALL` is the end of it, the pitch does the rest, and `speaker.unclear` listens to each new voice.

<br>

<div align="center">

⬅️ [Pitfalls: Local models and other clients](Pitfalls-Local-models-and-other-clients)  ·  🏠 [Home](Home)  ·  [Pitfalls: The toolset's windows](Pitfalls-The-toolset-s-windows) ➡️

</div>
