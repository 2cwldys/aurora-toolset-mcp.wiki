<img src="images/header-Pitfalls-Local-models-and-other-clients.svg" alt="Pitfalls: Local models and other clients: 10 things that went wrong once, and what keeps them away" width="100%">

10 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. [A game begins, and the model keeps the graphics card for another minute](#p1)
2. ["make_it(1) goes on with step 1" is followed for ever](#p2)
3. [A model says that all is done, and the cook is missing](#p3)
4. [A call is refused although everything in it is right](#p4)
5. [An answer sends a small model the wrong way](#p5)
6. [A tool that got another name is unknown to whoever still calls the old one](#p6)
7. ["Input should be a valid list", four times in a row](#p7)
8. [No wish of a library can place a new thing in a trial run: "can't be the name of a hak"](#p8)
9. ["Missing ; on the line above" for a function that does not exist](#p9)
10. [The first call that is refused after a start is answered a second later than the next one](#p10)

<a id="p1"></a>

### 1. A game begins, and the model keeps the graphics card for another minute

Where: (`agent.py`): "stop" was only looked at between two words. While Ollama loads a model or reads a long talk nothing comes at all, and `asyncio` waits for the thread that reads. Now whoever reads looks for the stop ten times a second and hangs up, and Ollama stops as well. On Windows, closing or shutting down the socket from another thread does not wake somebody who waits in `recv`. Tests: `test_panic_stops_a_tool_and_a_thought`, `test_a_game_that_starts_gets_the_graphics_card_at_once`.

<a id="p2"></a>

### 2. "make_it(1) goes on with step 1" is followed for ever

Where: (`make_it`): advice that names the next call must name the end as well. A step that the rest needs is never left out, so after the second time the answer says that nobody shall call it again, and a third call touches nothing in the toolset, until something has changed or the user says so.

<a id="p3"></a>

### 3. A model says that all is done, and the cook is missing

Where: (`agent.py`): it was told once what was missing, all in one long line, and did a part of that. Now the program asks for what the files don't show, six demands at a time, in the order of making, three times and each time another way, and tells the user at the end what is still missing. Test: `test_what_is_missing_is_asked_for_in_small_groups`.

<a id="p4"></a>

### 4. A call is refused although everything in it is right

Where: (`drafts.py`): clients send all default values along. `0`, `""` and nothing at all mean the same: not said.

<a id="p5"></a>

### 5. An answer sends a small model the wrong way

Where: (`jobs.py`): it does the first thing that an answer names. Say what comes next, and never what could be done if all else fails.

<a id="p6"></a>

### 6. A tool that got another name is unknown to whoever still calls the old one

Where: (`aurora_mcp.py`): old talks, saved scripts and notes keep it. Its old name gets a line in `oldnames.py`; `test_a_tool_can_be_called_by_the_name_it_had_before`.

<a id="p7"></a>

### 7. "Input should be a valid list", four times in a row

Where: (`calls.py`): a small model sends a list as text and closes one bracket too many, and that answer told it nothing. Closing brackets that are left over don't count, and of a list that breaks off it hears where. Test: `test_a_list_in_quotation_marks_is_a_list`.

<a id="p8"></a>

### 8. No wish of a library can place a new thing in a trial run: "can't be the name of a hak"

Where: (`trials.py`): the hak was named after "lib-..." with its hyphen. All such wishes were 0 of 17 because of it. `hak_of`, looked at by `test_agent.py`.

<a id="p9"></a>

### 9. "Missing ; on the line above" for a function that does not exist

Where: (`compiler.py`): the game's compiler has one name for both, PARSING VARIABLE LIST, and a small model does the first thing that an answer names. The commoner cause stands first now, and a mistake is tried with the real compiler; `test_the_cause_that_is_named_first_is_the_real_one`.

<a id="p10"></a>

### 10. The first call that is refused after a start is answered a second later than the next one

Where: (`slips.py`): the logbook wants a checksum of each function in the file that refused, and `ast.get_source_segment` takes the whole file apart for each of them. The lines are counted once now: `test_a_function_is_known_by_the_checksum_of_its_text`.

<br>

<div align="center">

⬅️ [Pitfalls: A place, and who and what is in it](Pitfalls-A-place-and-who-and-what-is-in-it)  ·  🏠 [Home](Home)  ·  [Pitfalls: Other programs](Pitfalls-Other-programs) ➡️

</div>
