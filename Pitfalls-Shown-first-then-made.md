<img src="images/header-Pitfalls-Shown-first-then-made.svg" alt="Pitfalls: Shown first, then made: 27 things that went wrong once, and what keeps them away" width="100%">

27 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. [A conversation on the preview page covers its own title](#p1)
2. ["Preview 1, step 8: portrait ."](#p2)
3. [The light that shows what is new stands beside the elf who sits](#p3)
4. [What is a picture was lost on the way to the phone](#p4)
5. [Each other way was one more step](#p5)
6. [A candlestick stands right before the king in the picture](#p6)
7. ["That is step 1 of preview 1 already", though the thing has another shape now](#p7)
8. ["Give him a red beard" on the king is told as a spot on the ground](#p8)
9. [Something new is made at once, without being shown](#p9)
10. [A mistake in our own code looks like something that only the toolset can do](#p10)
11. [The same step twice](#p11)
12. ["Call new_area first", though the hall was just shown](#p12)
13. [A spell that somebody was given is gone](#p13)
14. [Pictures vanish from the page after an hour](#p14)
15. [The picture of a finished scene is black](#p15)
16. [A tool of a library works, but with the preview on it is only "TypeError: seen() got multiple values for argument" ...](#p16)
17. ["AttributeError: 'NoneType' object has no attribute ..." when no module is open](#p17)
18. ["KeyError: 'castlehall.git'"](#p18)
19. [A model that isn't there ends in "FileNotFoundError"](#p19)
20. [Two swords of one wish look the same after the yes, or a loop plays the growl of another sound](#p20)
21. [An own sword that comes before the first area of a module is made twice, and its hak keeps the files of the first](#p21)
22. [A statue is called thorn when it is made at once, and thorn2 when it was shown first](#p22)
23. [Somebody is shown, the user says yes, and only then it is told that the module has no area](#p23)
24. ["No picture: nothing is called ..." for what a tool of a library has just taken out, though its words are right](#p24)
25. [A model was changed in Blender, and "That is step 1 of preview 1 already"](#p25)
26. [In fast mode the toolset is closed, opened and imports more often than in the usual way](#p26)
27. [In fast mode a wish that was one do_steps opens the module twice](#p27)

<a id="p1"></a>

### 1. A conversation on the preview page covers its own title

Where: (`look.css`): in windows under 1560 points the text begins in the middle, right where a long title still stands. It begins lower there. Look at each page of the preview at 1280 points as well, for that is what a laptop has. Test: `test_preview.py`, the rules of look.css.

<a id="p2"></a>

### 2. "Preview 1, step 8: portrait ."

Where: (`rehearsal.py`, `in_short`): a step is named after who or what it is about, and `portrait` calls that `of`, which nobody had thought of. A tool whose first argument has a new name needs it in that row, or its step has none in the answer, on the page and in the history. Test: `test_steps_are_named_and_taken_out_again`.

<a id="p3"></a>

### 3. The light that shows what is new stands beside the elf who sits

Where: (`changes.py`, `for_page`): the module has somebody who sits next to the chair, and the page shows them on it, as the game does. The light looked for the very spot, found nobody there, and lit the floor. For people the nearest picture of the same person counts now. Test: `test_another_ground_and_light_are_told`.

<a id="p4"></a>

### 4. What is a picture was lost on the way to the phone

Where: (`phone.py`): of the facts beside a preview its page takes a name and words. A picture among them, such as what players see while an area loads, goes along as one more sheet.

<a id="p5"></a>

### 5. Each other way was one more step

Where: (`aurora_mcp.py`, `shelf.py`): "by night", then "rather at dusk", and after the yes both pictures would have been painted and made, one over the other. Of what an area has only one, the last call takes the place of the one before, and comes last. A library says so with `instead`.

<a id="p6"></a>

### 6. A candlestick stands right before the king in the picture

Where: (`inside.js`, `left`): what hides somebody was counted alike at any distance, and a thin thing as next to nothing. How wide a thing is and how near it stands decide now, so the eye goes a step aside.

<a id="p7"></a>

### 7. "That is step 1 of preview 1 already", though the thing has another shape now

Where: (`aurora_mcp.joins`): "sculpted Old Oak" stays the same words when `sculpt` gave it a new lid, and the guard against a step said twice only compared the words. A maker says with `behind` what it goes by besides them, and when that is another, the whole wish is drawn again. Test: `test_changed_before_the_yes_it_is_shown_again`.

<a id="p8"></a>

### 8. "Give him a red beard" on the king is told as a spot on the ground

Where: (`flags.py`, `phonetags.py`): his robe, he and the cook were shown side by side, and that picture is called like the first of them. A later one of the robe alone counted as its next version and took over the tags. Things shown side by side go on only to a picture that has all of them, and a tag never goes on without its thing.

<a id="p9"></a>

### 9. Something new is made at once, without being shown

Where: (`rehearsal.py`, `aurora_mcp.py`): shortly after a yes, known things need no look. What goes into a hak was taken for a known one, for only the files of the module were compared. Test: `test_a_yes_counts_for_repairs_and_not_for_the_next_wish`.

<a id="p10"></a>

### 10. A mistake in our own code looks like something that only the toolset can do

Where: (`aurora_mcp.py`): only `ToolError`, `ValueError` and `RuntimeError` are about the wish. All others are told as a fault of the tool.

<a id="p11"></a>

### 11. The same step twice

Where: (`aurora_mcp.py`): small models call it once more to be sure, and eight sailors sat there instead of four. The very same step counts once.

<a id="p12"></a>

### 12. "Call new_area first", though the hall was just shown

Where: (`jobs.py`): an answer about what is missing also has to look at what is only shown so far, and name it. Small models believe every word of it.

<a id="p13"></a>

### 13. A spell that somebody was given is gone

Where: (`plans.py`): the toolset's window for levels writes each class anew. What a library gives comes after the levels.

<a id="p14"></a>

### 14. Pictures vanish from the page after an hour

Where: (`browser.py`): `tidy` throws away what no scene names. Whatever is new in a scene has to be found there, too.

<a id="p15"></a>

### 15. The picture of a finished scene is black

Where: (`world.js`): it was taken while the camera still stood outside.

<a id="p16"></a>

### 16. A tool of a library works, but with the preview on it is only "TypeError: seen() got multiple values for argument" ...

Where: (`tilesets/library.py`): what draws it took a parameter `name` of its own, and the tool has one, too, whose values all come by name. A function that gets the values of a tool has its own parameters before a `/`. Nobody had called `build_into` with the preview on since the tilesets became a library (test_a_building_is_shown_before_it_is_made).

<a id="p17"></a>

### 17. "AttributeError: 'NoneType' object has no attribute ..." when no module is open

Where: (`aurora_mcp.py`): what only goes into a hak needs no module, but its preview asked for the module's memory and file. Ask `its_module()`, never `session.module` alone. `test_nothing_falls_over_that_is_called_too_early` calls each tool of the libraries, and `shelving.too_early` any other.

<a id="p18"></a>

### 18. "KeyError: 'castlehall.git'"

Where: (`plans.py`, `jobs.py`): a small model names an area that isn't there yet, and learns nothing from a bare fault. `whereto.no_area` says which there are and how it is made.

<a id="p19"></a>

### 19. A model that isn't there ends in "FileNotFoundError"

Where: (`glb.py`): the file of a user is asked for before it is read, and the answer says what to give instead.

<a id="p20"></a>

### 20. Two swords of one wish look the same after the yes, or a loop plays the growl of another sound

Where: (`hakbox.py`, `modelbox.py`): who looked for a free number asked the hak on the disk, and before the yes nothing of the wish is in it. Each change of own armor also left its 478 files behind for good. Makers ask `hakbox.all_names` and `all_files`, which know both; `test_nobody_who_makes_something_asks_the_disk_alone`, `test_two_of_a_kind_stay_two_and_a_change_leaves_nothing_behind`.

<a id="p21"></a>

### 21. An own sword that comes before the first area of a module is made twice, and its hak keeps the files of the first

Where: (`jobs.py`): after the yes the hak was written, then `brought` asked where players begin in the new area, and there was none ("list index out of range"). Then each step was made once more, with the next free numbers. Taking somebody from another module into an empty one failed the same way. Without any area `brought` writes into the closed module now. Tests: class `Empty` in `test_whole.py`.

<a id="p22"></a>

### 22. A statue is called `thorn` when it is made at once, and `thorn2` when it was shown first

Where: (`sculpting/studio.py`): it left out the files of its own hak when it asked which names are taken, so a sword Thorn in there could lose its pictures to it. Whatever lies in the hak counts. Test: `test_one_called_like_a_sword_gets_files_of_its_own`.

<a id="p23"></a>

### 23. Somebody is shown, the user says yes, and only then it is told that the module has no area

Where: (`jobs.py`): the toolset raises levels in a window that needs an open area, and what is only shown needs none. Their sword lay in the hak by then. `needs_area` says it before anything is shown or written, and a module on paper refuses it, too. Test: `test_who_needs_an_area_is_told_so_before_anybody_says_yes`.

<a id="p24"></a>

### 24. "No picture: nothing is called ..." for what a tool of a library has just taken out, though its words are right

Where: (`aurora_mcp.py`): a library draws its last step by doing it once more, and on the stage it was done already. `shown_so_far` calls `sees` on `one.earlier`, the wish without its last step. A fault in the drawing costs the picture and not the wish; kept results and tests still see it (`rehearsal.strict`).

<a id="p25"></a>

### 25. A model was changed in Blender, and "That is step 1 of preview 1 already"

Where: (`aurora_mcp.py`): it is saved under its old name, so the call was the same to the letter, and nobody saw the new shape before the yes. A step also goes by what lies behind its words (`behind`): the files that it names, what the user said of their world, and what a maker adds with `shelf.Maker.behind`. `test_the_same_words_for_another_model_show_it_again`.

<a id="p26"></a>

### 26. In fast mode the toolset is closed, opened and imports more often than in the usual way

Where: (`aurora_mcp.py`): after a yes a whole wish came in at once, but in fast mode each call, and each library that took over some of its words, went by itself: six imports for four sailors, three haks for a king and his cook. A call is now played on paper first, `do_steps` takes whole tools and brings all of them in at once, and `trips.py` counts it. `test_no_library_makes_a_trip_too_many` tells when a library gets more.

<a id="p27"></a>

### 27. In fast mode a wish that was one `do_steps` opens the module twice

Where: (`made_together` in `aurora_mcp.py`): all steps up to the first one that can't be played on paper come in together, and what follows is another trip. `add_haks` between the models and `place` was such a step, though its hak came along anyway, and the guides say to do it in this order. `trips.py` counts the trips; `test_a_hak_that_is_added_between_them_costs_no_trip`.

<br>

<div align="center">

⬅️ [Pitfalls: Files and haks](Pitfalls-Files-and-haks)  ·  🏠 [Home](Home)  ·  [Pitfalls: On paper, kept results and tests](Pitfalls-On-paper-kept-results-and-tests) ➡️

</div>
