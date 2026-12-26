<img src="images/header-Pitfalls-Other-programs.svg" alt="Pitfalls: Other programs: 10 things that went wrong once, and what keeps them away" width="100%">

10 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. ["'setup.cmd' is not recognized as an internal or external command", and it lies right there](#p1)
2. ["No module named 'engine'", and nobody was ever asked about image help](#p2)
3. ["May be hard to understand", and everybody understands it](#p3)
4. [A long sentence is spoken only up to its middle](#p4)
5. ["Error processing file D:/a/.../phontab", and the whole program is gone](#p5)
6. ["Access is denied" for a program that was only just fetched](#p6)
7. ["Blender doesn't start: The system cannot find the file specified", though it is in its place](#p7)
8. [A black window flashes up](#p8)
9. [The unseen browser never takes its picture](#p9)
10. [A child or a halfling woman speaks, and nobody understands a word](#p10)

<a id="p1"></a>

### 1. "'setup.cmd' is not recognized as an internal or external command", and it lies right there

Where: (`install_pictures.cmd` and five others): begun with a double click they found it, begun by an agent they didn't. Claude Code sets `NoDefaultCurrentDirectoryInExePath`, and with that Windows doesn't look for a program in the folder it is in. A script calls its neighbor by the whole path, `call "%~dp0..\setup.cmd"`. The workflow harness found it, for its copy of the project has no `runtime` yet. `test_each_script_finds_setup_whoever_begins_it`.

<a id="p2"></a>

### 2. "No module named 'engine'", and nobody was ever asked about image help

Where: (`tools/extra_pictures.py`): the server knows its own folder and those of its libraries, not `local_agent`. The tests put that folder   on the path themselves, so all of them were green. A file in `tools` imports `extras` first, which says where the others lie, and `test_extras.py` opens each of them as the server does: in a new Python, with   `aurora_mcp` alone.

<a id="p3"></a>

### 3. "May be hard to understand", and everybody understands it

Where: (`libraries/speech/speaker.py`): the speech recognition of Windows only knows clear American English. It missed half of what natural British voices said, and 4 of 10 words even of its own. For the natural voices nobody listens: they are only played a little slower or faster than they were made, and not bent as the plain ones are.

<a id="p4"></a>

### 4. A long sentence is spoken only up to its middle

Where: (`tools/kokoro.py`): the model takes about 500 sounds in one go, and what was longer was cut off without a word. The text is taken apart at the ends of sentences, else at a comma or between two words. Test: `test_nothing_of_a_long_text_is_lost`.

<a id="p5"></a>

### 5. "Error processing file D:/a/.../phontab", and the whole program is gone

Where: (`tools/kokoro.py`): without a folder, espeak-ng looks for its data where it was built, and ends the process that asked. It gets its folder as seen from the current one, for it can't read a long path or one with an umlaut. And `en-gb` is no voice of it: `en` is the British one.

<a id="p6"></a>

### 6. "Access is denied" for a program that was only just fetched

Where: (`tools/extras.py`): its files are whole and its rights are right, and still Windows does not start it. Something holds it back, mostly the virus scanner, because hardly anybody has that file yet. A start can even hang for a minute first. The answer names the file and where to look; allowing it is the user's decision, and nothing here goes around that. Each extra is used once right after it was fetched, so this shows at once and beside the talk. Test: `test_what_keeps_a_program_from_starting_is_named`.

<a id="p7"></a>

### 7. "Blender doesn't start: The system cannot find the file specified", though it is in its place

Where: (`blender.py`): seen once, in the middle of a run, and never again by itself. Most likely its bridge looked for the line to Blender where nobody answered yet, or found the entry of an ended one with the same number. It is tried three times, and entries of our own are taken away; `test_a_start_that_fails_once_is_tried_again_and_its_entry_is_gone_at_the_end`.

<a id="p8"></a>

### 8. A black window flashes up

Where: (`outside.py`, `browser.py`): each program that is started needs `creationflags=NO_WINDOW`.

<a id="p9"></a>

### 9. The unseen browser never takes its picture

The preview page keeps a line open to its server, so for `--screenshot` it is never finished. Ask through the debugging port, or take the picture that the page itself sends.

<a id="p10"></a>

### 10. A child or a halfling woman speaks, and nobody understands a word

Where: (`libraries/speech/casting.py`): a voice sounds smaller when it is played faster, and a woman's voice from Windows bears that only down to 0.95. Below it the speech recognition of Windows found 0 of 12 words instead of 9. `casting.SMALL` is the end of it, the pitch does the rest, and `speaker.unclear` listens to each new voice.

<br>

<div align="center">

⬅️ [Pitfalls: Local models and other clients](Pitfalls-Local-models-and-other-clients)  ·  🏠 [Home](Home)  ·  [Pitfalls: The toolset's windows](Pitfalls-The-toolset-s-windows) ➡️

</div>
