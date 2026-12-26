<img src="images/header-Pitfalls-Shown-first-then-made.svg" alt="Pitfalls: Shown first, then made: 40 things that went wrong once, and what keeps them away" width="100%">

40 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. [One more of it somewhere else: "multiple values for keyword argument 'area'"](#p1)
2. [A sign that said "Yes, make it: make_it(1)" was taken for the user's click](#p2)
3. ["No! Forget the cellar", and the cellar was made](#p3)
4. [One click made forty rings](#p4)
5. [They said yes to the hall, and got a cellar as well](#p5)
6. [One click for work by hand counted all evening](#p6)
7. [Two agents, and the preview of one is gone](#p7)
8. [An agent that knows the page's address can press its buttons](#p8)
9. [A new tool that nobody sorted](#p9)
10. ["Take the last step back" would have taken back nothing](#p10)
11. [The stop was forgotten as soon as a module was opened](#p11)
12. [An agent showed something, said "yes, make it" in the same breath, and made it](#p12)
13. [The user stopped an agent, and it went on by itself](#p13)
14. [A conversation on the preview page covers its own title](#p14)
15. ["Preview 1, step 8: portrait ."](#p15)
16. [The light that shows what is new stands beside the elf who sits](#p16)
17. [What is a picture was lost on the way to the phone](#p17)
18. [Each other way was one more step](#p18)
19. [A candlestick stands right before the king in the picture](#p19)
20. ["That is step 1 of preview 1 already", though the thing has another shape now](#p20)
21. ["Give him a red beard" on the king is told as a spot on the ground](#p21)
22. [Something new is made at once, without being shown](#p22)
23. [A mistake in our own code looks like something that only the toolset can do](#p23)
24. [The same step twice](#p24)
25. ["Call new_area first", though the hall was just shown](#p25)
26. [A spell that somebody was given is gone](#p26)
27. [Pictures vanish from the page after an hour](#p27)
28. [The picture of a finished scene is black](#p28)
29. [A tool of a library works, but with the preview on it is only "TypeError: seen() got multiple values for argument" ...](#p29)
30. ["AttributeError: 'NoneType' object has no attribute ..." when no module is open](#p30)
31. ["KeyError: 'castlehall.git'"](#p31)
32. [A model that isn't there ends in "FileNotFoundError"](#p32)
33. [Two swords of one wish look the same after the yes, or a loop plays the growl of another sound](#p33)
34. [An own sword that comes before the first area of a module is made twice, and its hak keeps the files of the first](#p34)
35. [A statue is called thorn when it is made at once, and thorn2 when it was shown first](#p35)
36. [Somebody is shown, the user says yes, and only then it is told that the module has no area](#p36)
37. ["No picture: nothing is called ..." for what a tool of a library has just taken out, though its words are right](#p37)
38. [A model was changed in Blender, and "That is step 1 of preview 1 already"](#p38)
39. [In fast mode the toolset is closed, opened and imports more often than in the usual way](#p39)
40. [In fast mode a wish that was one do_steps opens the module twice](#p40)

<a id="p1"></a>

### 1. One more of it somewhere else: "multiple values for keyword argument 'area'"

Where: (`aurora_mcp.py`, `made_so`): what was shown at a place has that place in its step, and `make_it(2, area=...)` added the new one to it. The new place replaces the old one now. What only puts things of the game somewhere would do the same again at the same spot: that is refused before anybody is asked for a click (`not_again`).

<a id="p2"></a>

### 2. A sign that said "Yes, make it: make_it(1)" was taken for the user's click

Where: (`local_agent/agent.py`, `pressed_there`): its program looked for these words in what a tool answers, and a tool answers with whatever stands in a module. Such words are a hint at most. Whether somebody clicked, only the server knows, and it is asked.

<a id="p3"></a>

### 3. "No! Forget the cellar", and the cellar was made

Where: (`browser.py`, `Recipes.call_off`): the yes to the whole preview still stood in its row. Something else after a stop ends the yes to all that isn't made yet.

<a id="p4"></a>

### 4. One click made forty rings

Where: (`aurora_mcp.py`, `make_it`): with `yes: button` the click stayed in the row, and `make_it(2, area=...)` makes one more of it each time. It is used up when it is made.

<a id="p5"></a>

### 5. They said yes to the hall, and got a cellar as well

Where: (`aurora_mcp.py`, `asked_about`): the agent put it into the same preview while the question stood in their program. How many steps it had when they were asked is kept, from the first round of the question on: a client asks in two.

<a id="p6"></a>

### 6. One click for work by hand counted all evening

Where: (`aurora_mcp.py`, `still_by_hand`): each step made its time longer. It is for one wish, and for `held.WORK` seconds at most. Its clock is `time.monotonic`: the other one jumps when the computer's time is set.

<a id="p7"></a>

### 7. Two agents, and the preview of one is gone

Where: (`browser.py`, `Recipes`): both servers write into `shown.json`. The last one to write undid what the other had written, both gave out the same number while they drew, and "the last preview" was that of the other module. It is read and written under a lock, a number is given out once, and each preview knows its module.

<a id="p8"></a>

### 8. An agent that knows the page's address can press its buttons

Where: (`aurora_mcp.py`, `its_address`): it is told only while nobody has the page open, for then the user needs it. This keeps an agent from misunderstanding, not one that means harm: that one could write `settings.txt` as well.

<a id="p9"></a>

### 9. A new tool that nobody sorted

Where: (`held.py`, `FREE`): with `yes: button` it asks for a click for a mere look, or nobody knows that it changes something. `test_each_tool_is_known_as_harmless_as_shown_first_or_as_one_that_asks` names it.

<a id="p10"></a>

### 10. "Take the last step back" would have taken back nothing

Where: (`held.py`, `Before`): the copy from before each call was overwritten by the next call, which only showed something. A copy counts from the moment when the module really changed, also if it is saved later, and no longer when somebody else saved it in between. Tests: `test_only_a_step_that_changed_something_is_the_last_one`, `test_it_may_be_saved_later_and_not_by_somebody_else`.

<a id="p11"></a>

### 11. The stop was forgotten as soon as a module was opened

Where: (`open_module` in `aurora_mcp.py`): it cleared the key for the new window, and each tool asked for the stop itself, or did not. One place asks now, before every tool (`holds`), and only the word of the user ends it. Test: `test_no_tool_goes_around_it` calls all of them.

<a id="p12"></a>

### 12. An agent showed something, said "yes, make it" in the same breath, and made it

Where: (`make_it` in `aurora_mcp.py`): the server can not see the chat, so it took the words for those of the user. It knows when it was shown, though. For whoever wants to be sure there is `yes: button`: only a click counts then. Tests: `test_an_agent_that_says_yes_in_the_same_breath`, `test_with_the_button_nothing_changes_without_a_click`.

<a id="p13"></a>

### 13. The user stopped an agent, and it went on by itself

Where: (`held.py`): `resume` believed whoever called it, and an agent that is eager to finish calls it. A stop now waits for a word of the user: a button on the page, a question of their program, what they type into a local agent, or words that an agent passes on. Those are refused if they come faster than anybody reads (`Hurry`), and each time the wait grows. Tests: `test_words_that_come_too_soon_are_not_theirs`, `test_their_program_their_page_and_tell_know_it_from_them`.

<a id="p14"></a>

### 14. A conversation on the preview page covers its own title

Where: (`look.css`): in windows under 1560 points the text begins in the middle, right where a long title still stands. It begins lower there. Look at each page of the preview at 1280 points as well, for that is what a laptop has. Test: `test_preview.py`, the rules of look.css.

<a id="p15"></a>

### 15. "Preview 1, step 8: portrait ."

Where: (`rehearsal.py`, `in_short`): a step is named after who or what it is about, and `portrait` calls that `of`, which nobody had thought of. A tool whose first argument has a new name needs it in that row, or its step has none in the answer, on the page and in the history. Test: `test_steps_are_named_and_taken_out_again`.

<a id="p16"></a>

### 16. The light that shows what is new stands beside the elf who sits

Where: (`changes.py`, `for_page`): the module has somebody who sits next to the chair, and the page shows them on it, as the game does. The light looked for the very spot, found nobody there, and lit the floor. For people the nearest picture of the same person counts now. Test: `test_another_ground_and_light_are_told`.

<a id="p17"></a>

### 17. What is a picture was lost on the way to the phone

Where: (`phone.py`): of the facts beside a preview its page takes a name and words. A picture among them, such as what players see while an area loads, goes along as one more sheet.

<a id="p18"></a>

### 18. Each other way was one more step

Where: (`aurora_mcp.py`, `shelf.py`): "by night", then "rather at dusk", and after the yes both pictures would have been painted and made, one over the other. Of what an area has only one, the last call takes the place of the one before, and comes last. A library says so with `instead`.

<a id="p19"></a>

### 19. A candlestick stands right before the king in the picture

Where: (`inside.js`, `left`): what hides somebody was counted alike at any distance, and a thin thing as next to nothing. How wide a thing is and how near it stands decide now, so the eye goes a step aside.

<a id="p20"></a>

### 20. "That is step 1 of preview 1 already", though the thing has another shape now

Where: (`aurora_mcp.joins`): "sculpted Old Oak" stays the same words when `sculpt` gave it a new lid, and the guard against a step said twice only compared the words. A maker says with `behind` what it goes by besides them, and when that is another, the whole wish is drawn again. Test: `test_changed_before_the_yes_it_is_shown_again`.

<a id="p21"></a>

### 21. "Give him a red beard" on the king is told as a spot on the ground

Where: (`flags.py`, `phonetags.py`): his robe, he and the cook were shown side by side, and that picture is called like the first of them. A later one of the robe alone counted as its next version and took over the tags. Things shown side by side go on only to a picture that has all of them, and a tag never goes on without its thing.

<a id="p22"></a>

### 22. Something new is made at once, without being shown

Where: (`rehearsal.py`, `aurora_mcp.py`): shortly after a yes, known things need no look. What goes into a hak was taken for a known one, for only the files of the module were compared. Test: `test_a_yes_counts_for_repairs_and_not_for_the_next_wish`.

<a id="p23"></a>

### 23. A mistake in our own code looks like something that only the toolset can do

Where: (`aurora_mcp.py`): only `ToolError`, `ValueError` and `RuntimeError` are about the wish. All others are told as a fault of the tool.

<a id="p24"></a>

### 24. The same step twice

Where: (`aurora_mcp.py`): small models call it once more to be sure, and eight sailors sat there instead of four. The very same step counts once.

<a id="p25"></a>

### 25. "Call new_area first", though the hall was just shown

Where: (`jobs.py`): an answer about what is missing also has to look at what is only shown so far, and name it. Small models believe every word of it.

<a id="p26"></a>

### 26. A spell that somebody was given is gone

Where: (`plans.py`): the toolset's window for levels writes each class anew. What a library gives comes after the levels.

<a id="p27"></a>

### 27. Pictures vanish from the page after an hour

Where: (`browser.py`): `tidy` throws away what no scene names. Whatever is new in a scene has to be found there, too.

<a id="p28"></a>

### 28. The picture of a finished scene is black

Where: (`world.js`): it was taken while the camera still stood outside.

<a id="p29"></a>

### 29. A tool of a library works, but with the preview on it is only "TypeError: seen() got multiple values for argument" ...

Where: (`tilesets/library.py`): what draws it took a parameter `name` of its own, and the tool has one, too, whose values all come by name. A function that gets the values of a tool has its own parameters before a `/`. Nobody had called `build_into` with the preview on since the tilesets became a library (test_a_building_is_shown_before_it_is_made).

<a id="p30"></a>

### 30. "AttributeError: 'NoneType' object has no attribute ..." when no module is open

Where: (`aurora_mcp.py`): what only goes into a hak needs no module, but its preview asked for the module's memory and file. Ask `its_module()`, never `session.module` alone. `test_nothing_falls_over_that_is_called_too_early` calls each tool of the libraries, and `shelving.too_early` any other.

<a id="p31"></a>

### 31. "KeyError: 'castlehall.git'"

Where: (`plans.py`, `jobs.py`): a small model names an area that isn't there yet, and learns nothing from a bare fault. `whereto.no_area` says which there are and how it is made.

<a id="p32"></a>

### 32. A model that isn't there ends in "FileNotFoundError"

Where: (`glb.py`): the file of a user is asked for before it is read, and the answer says what to give instead.

<a id="p33"></a>

### 33. Two swords of one wish look the same after the yes, or a loop plays the growl of another sound

Where: (`hakbox.py`, `modelbox.py`): who looked for a free number asked the hak on the disk, and before the yes nothing of the wish is in it. Each change of own armor also left its 478 files behind for good. Makers ask `hakbox.all_names` and `all_files`, which know both; `test_nobody_who_makes_something_asks_the_disk_alone`, `test_two_of_a_kind_stay_two_and_a_change_leaves_nothing_behind`.

<a id="p34"></a>

### 34. An own sword that comes before the first area of a module is made twice, and its hak keeps the files of the first

Where: (`jobs.py`): after the yes the hak was written, then `brought` asked where players begin in the new area, and there was none ("list index out of range"). Then each step was made once more, with the next free numbers. Taking somebody from another module into an empty one failed the same way. Without any area `brought` writes into the closed module now. Tests: class `Empty` in `test_whole.py`.

<a id="p35"></a>

### 35. A statue is called `thorn` when it is made at once, and `thorn2` when it was shown first

Where: (`sculpting/studio.py`): it left out the files of its own hak when it asked which names are taken, so a sword Thorn in there could lose its pictures to it. Whatever lies in the hak counts. Test: `test_one_called_like_a_sword_gets_files_of_its_own`.

<a id="p36"></a>

### 36. Somebody is shown, the user says yes, and only then it is told that the module has no area

Where: (`jobs.py`): the toolset raises levels in a window that needs an open area, and what is only shown needs none. Their sword lay in the hak by then. `needs_area` says it before anything is shown or written, and a module on paper refuses it, too. Test: `test_who_needs_an_area_is_told_so_before_anybody_says_yes`.

<a id="p37"></a>

### 37. "No picture: nothing is called ..." for what a tool of a library has just taken out, though its words are right

Where: (`aurora_mcp.py`): a library draws its last step by doing it once more, and on the stage it was done already. `shown_so_far` calls `sees` on `one.earlier`, the wish without its last step. A fault in the drawing costs the picture and not the wish; kept results and tests still see it (`rehearsal.strict`).

<a id="p38"></a>

### 38. A model was changed in Blender, and "That is step 1 of preview 1 already"

Where: (`aurora_mcp.py`): it is saved under its old name, so the call was the same to the letter, and nobody saw the new shape before the yes. A step also goes by what lies behind its words (`behind`): the files that it names, what the user said of their world, and what a maker adds with `shelf.Maker.behind`. `test_the_same_words_for_another_model_show_it_again`.

<a id="p39"></a>

### 39. In fast mode the toolset is closed, opened and imports more often than in the usual way

Where: (`aurora_mcp.py`): after a yes a whole wish came in at once, but in fast mode each call, and each library that took over some of its words, went by itself: six imports for four sailors, three haks for a king and his cook. A call is now played on paper first, `do_steps` takes whole tools and brings all of them in at once, and `trips.py` counts it. `test_no_library_makes_a_trip_too_many` tells when a library gets more.

<a id="p40"></a>

### 40. In fast mode a wish that was one `do_steps` opens the module twice

Where: (`made_together` in `aurora_mcp.py`): all steps up to the first one that can't be played on paper come in together, and what follows is another trip. `add_haks` between the models and `place` was such a step, though its hak came along anyway, and the guides say to do it in this order. `trips.py` counts the trips; `test_a_hak_that_is_added_between_them_costs_no_trip`.

<br>

<div align="center">

⬅️ [Pitfalls: Files and haks](Pitfalls-Files-and-haks)  ·  🏠 [Home](Home)  ·  [Pitfalls: On paper, kept results and tests](Pitfalls-On-paper-kept-results-and-tests) ➡️

</div>
