<img src="images/header-Pitfalls-Shown-first-then-made.svg" alt="Pitfalls: Shown first, then made: 66 things that went wrong once, and what keeps them away" width="100%">

66 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. [Each preview of a sentence takes three seconds before anything is made](#p1)
2. [The page stays without its list of areas](#p2)
3. [The user turned on natural voices, and the preview says "that is step 2 already"](#p3)
4. [Whoever said no can't find the way back](#p4)
5. [A question that covers what it asks about](#p5)
6. [Three pictures of four columns, and a hole beside them](#p6)
7. [A click on a guard's sword says "It is not there any more"](#p7)
8. [What somebody wears is laid out beside them, but only the things of the game are there](#p8)
9. ["No shape is known in 'king's frost with a red glow'"](#p9)
10. [Four rooms got stronger goblins, and the answer told only of the first](#p10)
11. ["Made as shown", and the new sword had its old name, its old price and no magic](#p11)
12. [All previews of all agents were gone](#p12)
13. [Make it was pressed under the small hall, and the large one was made](#p13)
14. [Asked about a hall of 3 x 3, made one of 12 x 12](#p14)
15. [Their "no" ended no yes after a new start](#p15)
16. [make_it() made the dragon pit of another agent](#p16)
17. [One click for work by hand counted for the next wish as well](#p17)
18. [It was stopped while it was still being planned, and then stood on the page with a button](#p18)
19. ["With three moons" was "Which sky?"](#p19)
20. [One more of it somewhere else: "multiple values for keyword argument 'area'"](#p20)
21. [A sign that said "Yes, make it: make_it(1)" was taken for the user's click](#p21)
22. ["No! Forget the cellar", and the cellar was made](#p22)
23. [One click made forty rings](#p23)
24. [They said yes to the hall, and got a cellar as well](#p24)
25. [One click for work by hand counted all evening](#p25)
26. [Two agents, and the preview of one is gone](#p26)
27. [An agent that knows the page's address can press its buttons](#p27)
28. [A new tool that nobody sorted](#p28)
29. ["Take the last step back" would have taken back nothing](#p29)
30. [The stop was forgotten as soon as a module was opened](#p30)
31. [An agent showed something, said "yes, make it" in the same breath, and made it](#p31)
32. [The user stopped an agent, and it went on by itself](#p32)
33. [The second line of a long wish lay under the first tune](#p33)
34. [An area that is only shown so far has no AreaProperties](#p34)
35. ["No, of black iron", and the page still shows the oak chest](#p35)
36. ["Witch'S Kettle"](#p36)
37. [Nobody could lock a chest while new things are shown first](#p37)
38. [A hall with a loading screen of its own shows only that screen in its preview](#p38)
39. [The voices are made, and nobody could listen to them first](#p39)
40. [A conversation on the preview page covers its own title](#p40)
41. ["Preview 1, step 8: portrait ."](#p41)
42. [The light that shows what is new stands beside the elf who sits](#p42)
43. [What is a picture was lost on the way to the phone](#p43)
44. [Each other way was one more step](#p44)
45. [A candlestick stands right before the king in the picture](#p45)
46. ["That is step 1 of preview 1 already", though the thing has another shape now](#p46)
47. ["Give him a red beard" on the king is told as a spot on the ground](#p47)
48. [Something new is made at once, without being shown](#p48)
49. [A mistake in our own code looks like something that only the toolset can do](#p49)
50. [The same step twice](#p50)
51. ["Call new_area first", though the hall was just shown](#p51)
52. [A spell that somebody was given is gone](#p52)
53. [Pictures vanish from the page after an hour](#p53)
54. [The picture of a finished scene is black](#p54)
55. [A tool of a library works, but with the preview on it is only "TypeError: seen() got multiple values for argument" ...](#p55)
56. ["AttributeError: 'NoneType' object has no attribute ..." when no module is open](#p56)
57. ["KeyError: 'castlehall.git'"](#p57)
58. [A model that isn't there ends in "FileNotFoundError"](#p58)
59. [Two swords of one wish look the same after the yes, or a loop plays the growl of another sound](#p59)
60. [An own sword that comes before the first area of a module is made twice, and its hak keeps the files of the first](#p60)
61. [A statue is called thorn when it is made at once, and thorn2 when it was shown first](#p61)
62. [Somebody is shown, the user says yes, and only then it is told that the module has no area](#p62)
63. ["No picture: nothing is called ..." for what a tool of a library has just taken out, though its words are right](#p63)
64. [A model was changed in Blender, and "That is step 1 of preview 1 already"](#p64)
65. [In fast mode the toolset is closed, opened and imports more often than in the usual way](#p65)
66. [In fast mode a wish that was one do_steps opens the module twice](#p66)

<a id="p1"></a>

### 1. Each preview of a sentence takes three seconds before anything is made

Where: (`aurora_mcp.py`, `seen_words`): to find out whether the sentence is the name of a tileset, all of them were read, three dozen in the real game, and the cache holds sixteen. `tilebook.title()` knows the name after the first lines of the file. Only the one that was named is read whole.

<a id="p2"></a>

### 2. The page stays without its list of areas

Where: (`aurora_mcp.py`, `at_hand`): the switch for image help was sent before the list, and when reading the switch failed, the list never came. What everybody needs is sent first, and what only some need after it.

<a id="p3"></a>

### 3. The user turned on natural voices, and the preview says "that is step 2 already"

Where: (`aurora_mcp.py`, `behind`): the same call twice adds nothing, for small models call once more to be sure. But the words were the same and the voice was not. A tool of a library says with `goes_by` what else it goes by, and when that has changed, its step is done anew. Test: `test_the_same_words_are_new_once_they_go_by_something_else`.

<a id="p4"></a>

### 4. Whoever said no can't find the way back

Where: (`offers.py`): the first draft asked never again and told nobody how to turn it on later. Now a switch stays on the page, and the answer to a no names it.

<a id="p5"></a>

### 5. A question that covers what it asks about

Where: (`previewer/page/look.css`): the offer of help lies beside the picture and over nothing, with the class `beside`. Only what stops everything may lie over the page, and has a button to look first.

<a id="p6"></a>

### 6. Three pictures of four columns, and a hole beside them

Where: (`previewer/page/look.css`): `auto-fit` drops empty columns, but not one that a row over the whole width lies in, such as the button for others. The page says how many pictures there are.

<a id="p7"></a>

### 7. A click on a guard's sword says "It is not there any more"

Where: (`switcher.py`): the list of all there is holds what the module has, and the sword is one of the game's own. Whoever asks for such a thing by its code gets a row for it on the fly. Test: `test_a_thing_of_the_game_is_shown_though_it_is_in_no_list`.

<a id="p8"></a>

### 8. What somebody wears is laid out beside them, but only the things of the game are there

Where: (`scenes.py`): `together` is often called on another stage than the one that put the figure together, and that one knows nothing of files that are only shown so far. So the figure brings its plan along, bound to its own stage (`Piece.plan`). Test: `test_each_place_says_what_lies_there`.

<a id="p9"></a>

### 9. "No shape is known in 'king's frost with a red glow'"

Where: (`changed_look` in `aurora_mcp.py`): the preview made a sentence of an item's own name and of what changes, and the weapons only understood it if that name was a word for a weapon. The toolset itself asks for the file and says only what changes, so after a yes it would have worked. Both do the same now. A name is no description: what is the user's own is asked for by its file. Seen in the real toolset, for on paper the item was called Frostbite. Test: `test_a_weapon_of_ones_own_is_asked_for_by_its_file_and_not_by_the_words_of_its_name`.

<a id="p10"></a>

### 10. Four rooms got stronger goblins, and the answer told only of the first

Where: (`aurora_mcp.py`): what is done once more behind a later step told its first 300 letters, and those are mostly the same as before. Now it tells what it didn't say the time before. Test: `test_a_step_that_is_done_once_more_tells_what_is_new`

<a id="p11"></a>

### 11. "Made as shown", and the new sword had its old name, its old price and no magic

Where: (`changed_look` and `acted` in `aurora_mcp.py`): of an item only its look was played on the stage, and after the yes just that file came in. What no picture shows stands in `plan.unseen` now. Such a step is done by itself after the yes, in the item's own window, with all that was said, and the answer names it before. The name is set on the stage, too, so whoever carries it later in the same wish finds it. Beside it lay a second item with the colors, and a copy called "King's Blade" was written as `king's blade.uti`: `titled_copy` makes the file name for the stage and for the tool. Tests: `test_an_item_that_was_shown_first_keeps_its_name_its_price_and_its_magic`, `test_an_item_that_is_only_shown_so_far_gets_another_color_itself`.

<a id="p12"></a>

### 12. All previews of all agents were gone

Where: (`browser.py`, `Recipes.all`): another program held `shown.json` for a moment, that counted as an empty list, and the list was written with one row. "It can't be read" never means "there is nothing": whoever writes afterwards reads with `sure`, waits up to three seconds, and changes nothing if it stays like that.

<a id="p13"></a>

### 13. Make it was pressed under the small hall, and the large one was made

Where: (`browser.py`, `since`): the time in which a click may still mean the picture before began with the drawing, and a large picture takes longer than that. It begins when the page has said that the new one is drawn.

<a id="p14"></a>

### 14. Asked about a hall of 3 x 3, made one of 12 x 12

Where: (`aurora_mcp.py`, `asked_about`): while they were asked, only the number of its steps was kept. All of its steps are now, anew with each question, for a program may give up on one.

<a id="p15"></a>

### 15. Their "no" ended no yes after a new start

Where: (`aurora_mcp.py`, `called_off`): no module was open yet, so none of the previews was its own. The stop knows in which module it was. If nobody knows that, every yes ends: one question too many does less harm. A script that had begun counted as agreed as well (`halfway`), and `run_skill(start=3)` went on with it.

<a id="p16"></a>

### 16. `make_it()` made the dragon pit of another agent

Where: (`browser.py`, `Recipes.get`): what was shown while no module was open fitted into every module. Such a row says which server showed it, and only that one finds it without its number.

<a id="p17"></a>

### 17. One click for work by hand counted for the next wish as well

Where: (`held.py`, `UNTOLD`): a local agent tells the server what is wished, Claude's programs don't. There such a click ends after a minute without work, and after five in any case.

<a id="p18"></a>

### 18. It was stopped while it was still being planned, and then stood on the page with a button

Where: (`aurora_mcp.py`, `shown_so_far`): the plan of a large area takes a second or more. After it, the server looks once more whether it was stopped.

<a id="p19"></a>

### 19. "With three moons" was "Which sky?"

Where: (`shelf.Tool.onward`, `joins`): a step that replaces the one before for the same area takes that one away first, so a change found nothing to go on from. `onward(had, given)` of a tool makes one sentence of both. Tests: test_of_what_an_area_has_only_one_the_last_counts, test_what_is_only_shown_goes_on_in_one_sentence

<a id="p20"></a>

### 20. One more of it somewhere else: "multiple values for keyword argument 'area'"

Where: (`aurora_mcp.py`, `made_so`): what was shown at a place has that place in its step, and `make_it(2, area=...)` added the new one to it. The new place replaces the old one now. What only puts things of the game somewhere would do the same again at the same spot: that is refused before anybody is asked for a click (`not_again`).

<a id="p21"></a>

### 21. A sign that said "Yes, make it: make_it(1)" was taken for the user's click

Where: (`local_agent/agent.py`, `pressed_there`): its program looked for these words in what a tool answers, and a tool answers with whatever stands in a module. Such words are a hint at most. Whether somebody clicked, only the server knows, and it is asked.

<a id="p22"></a>

### 22. "No! Forget the cellar", and the cellar was made

Where: (`browser.py`, `Recipes.call_off`): the yes to the whole preview still stood in its row. Something else after a stop ends the yes to all that isn't made yet.

<a id="p23"></a>

### 23. One click made forty rings

Where: (`aurora_mcp.py`, `make_it`): with `yes: button` the click stayed in the row, and `make_it(2, area=...)` makes one more of it each time. It is used up when it is made.

<a id="p24"></a>

### 24. They said yes to the hall, and got a cellar as well

Where: (`aurora_mcp.py`, `asked_about`): the agent put it into the same preview while the question stood in their program. How many steps it had when they were asked is kept, from the first round of the question on: a client asks in two.

<a id="p25"></a>

### 25. One click for work by hand counted all evening

Where: (`aurora_mcp.py`, `still_by_hand`): each step made its time longer. It is for one wish, and for `held.WORK` seconds at most. Its clock is `time.monotonic`: the other one jumps when the computer's time is set.

<a id="p26"></a>

### 26. Two agents, and the preview of one is gone

Where: (`browser.py`, `Recipes`): both servers write into `shown.json`. The last one to write undid what the other had written, both gave out the same number while they drew, and "the last preview" was that of the other module. It is read and written under a lock, a number is given out once, and each preview knows its module.

<a id="p27"></a>

### 27. An agent that knows the page's address can press its buttons

Where: (`aurora_mcp.py`, `its_address`): it is told only while nobody has the page open, for then the user needs it. This keeps an agent from misunderstanding, not one that means harm: that one could write `settings.txt` as well.

<a id="p28"></a>

### 28. A new tool that nobody sorted

Where: (`held.py`, `FREE`): with `yes: button` it asks for a click for a mere look, or nobody knows that it changes something. `test_each_tool_is_known_as_harmless_as_shown_first_or_as_one_that_asks` names it.

<a id="p29"></a>

### 29. "Take the last step back" would have taken back nothing

Where: (`held.py`, `Before`): the copy from before each call was overwritten by the next call, which only showed something. A copy counts from the moment when the module really changed, also if it is saved later, and no longer when somebody else saved it in between. Tests: `test_only_a_step_that_changed_something_is_the_last_one`, `test_it_may_be_saved_later_and_not_by_somebody_else`.

<a id="p30"></a>

### 30. The stop was forgotten as soon as a module was opened

Where: (`open_module` in `aurora_mcp.py`): it cleared the key for the new window, and each tool asked for the stop itself, or did not. One place asks now, before every tool (`holds`), and only the word of the user ends it. Test: `test_no_tool_goes_around_it` calls all of them.

<a id="p31"></a>

### 31. An agent showed something, said "yes, make it" in the same breath, and made it

Where: (`make_it` in `aurora_mcp.py`): the server can not see the chat, so it took the words for those of the user. It knows when it was shown, though. For whoever wants to be sure there is `yes: button`: only a click counts then. Tests: `test_an_agent_that_says_yes_in_the_same_breath`, `test_with_the_button_nothing_changes_without_a_click`.

<a id="p32"></a>

### 32. The user stopped an agent, and it went on by itself

Where: (`held.py`): `resume` believed whoever called it, and an agent that is eager to finish calls it. A stop now waits for a word of the user: a button on the page, a question of their program, what they type into a local agent, or words that an agent passes on. Those are refused if they come faster than anybody reads (`Hurry`), and each time the wait grows. Tests: `test_words_that_come_too_soon_are_not_theirs`, `test_their_program_their_page_and_tell_know_it_from_them`.

<a id="p33"></a>

### 33. The second line of a long wish lay under the first tune

Where: (`previewer/page/page.js`): what is read or heard had a fixed place on the page, made for one line of words. The first cure measured the words too early, before the badge "nothing is made yet" stood above them. `under()` is now the last thing a new scene does, and it runs again when the window gets another size. Test: test_what_is_read_begins_below_the_words_at_the_top

<a id="p34"></a>

### 34. An area that is only shown so far has no `AreaProperties`

Where: (`libraries/music/playing.py`): its .git on the stage holds its things and nothing else, so its music can neither be read nor set there. Whoever sets music or sounds adds that part first. `test_a_part_of_the_wish_for_a_new_area` does it both ways: shown first, and made at once.

<a id="p35"></a>

### 35. "No, of black iron", and the page still shows the oak chest

Where: (`aurora_mcp.py`, `rehearsal.py`, `scenes.py`): a thing that is made once more keeps its row in the table, and its pictures keep their names. Only those were compared, so nothing was drawn anew, and a new drawing would have had the old pictures. What goes into a hak is another look now, also for the area of the wish in which it stands, and a model is known by what its pictures show. Test: test_a_thing_that_changes_is_drawn_again

<a id="p36"></a>

### 36. "Witch'S Kettle"

Where: (`rehearsal.py`, `jobs.py`): names were read in small letters, to compare them, and then every word got a capital again, also the one behind the apostrophe, and "of". A name is kept as it was written, and small letters are only for comparing. Test: test_a_new_blueprint_stands_in_its_palette

<a id="p37"></a>

### 37. Nobody could lock a chest while new things are shown first

Where: (`aurora_mcp.py`, `rehearsal.py`): a lock, a script or what a merchant sells has no look, and `edit_blueprint` answered with that instead of doing it. So no chest, door, merchant or waypoint could be changed or copied, except in fast mode. What has no look is done at once now. If the thing itself is only shown so far, it waits for the same yes. Test: test_a_lock_needs_no_look

<a id="p38"></a>

### 38. A hall with a loading screen of its own shows only that screen in its preview

Where: (`aurora_mcp.py`, `shown_so_far`): a page of its own is all there is to see if that tool was called, but the last step may also be what a library made of the rest of the words, or what is done once more after somebody came in. So the tool that was called decides, not the last step. Test: `test_it_comes_with_the_words_for_the_area`.

<a id="p39"></a>

### 39. The voices are made, and nobody could listen to them first

Where: (`aurora_mcp.py`): who stands in the hall gets the voice, too, so the area had changed, and the preview showed the hall once more in place of the page where each line is heard. A tool with `sees` that isn't for a hak alone always shows its own page now. Test: `test_a_page_of_its_own_comes_also_if_something_there_changes`.

<a id="p40"></a>

### 40. A conversation on the preview page covers its own title

Where: (`look.css`): in windows under 1560 points the text begins in the middle, right where a long title still stands. It begins lower there. Look at each page of the preview at 1280 points as well, for that is what a laptop has. Test: `test_preview.py`, the rules of look.css.

<a id="p41"></a>

### 41. "Preview 1, step 8: portrait ."

Where: (`rehearsal.py`, `in_short`): a step is named after who or what it is about, and `portrait` calls that `of`, which nobody had thought of. A tool whose first argument has a new name needs it in that row, or its step has none in the answer, on the page and in the history. Test: `test_steps_are_named_and_taken_out_again`.

<a id="p42"></a>

### 42. The light that shows what is new stands beside the elf who sits

Where: (`changes.py`, `for_page`): the module has somebody who sits next to the chair, and the page shows them on it, as the game does. The light looked for the very spot, found nobody there, and lit the floor. For people the nearest picture of the same person counts now. Test: `test_another_ground_and_light_are_told`.

<a id="p43"></a>

### 43. What is a picture was lost on the way to the phone

Where: (`phone.py`): of the facts beside a preview its page takes a name and words. A picture among them, such as what players see while an area loads, goes along as one more sheet.

<a id="p44"></a>

### 44. Each other way was one more step

Where: (`aurora_mcp.py`, `shelf.py`): "by night", then "rather at dusk", and after the yes both pictures would have been painted and made, one over the other. Of what an area has only one, the last call takes the place of the one before, and comes last. A library says so with `instead`.

<a id="p45"></a>

### 45. A candlestick stands right before the king in the picture

Where: (`inside.js`, `left`): what hides somebody was counted alike at any distance, and a thin thing as next to nothing. How wide a thing is and how near it stands decide now, so the eye goes a step aside.

<a id="p46"></a>

### 46. "That is step 1 of preview 1 already", though the thing has another shape now

Where: (`aurora_mcp.joins`): "sculpted Old Oak" stays the same words when `sculpt` gave it a new lid, and the guard against a step said twice only compared the words. A maker says with `behind` what it goes by besides them, and when that is another, the whole wish is drawn again. Test: `test_changed_before_the_yes_it_is_shown_again`.

<a id="p47"></a>

### 47. "Give him a red beard" on the king is told as a spot on the ground

Where: (`flags.py`, `phonetags.py`): his robe, he and the cook were shown side by side, and that picture is called like the first of them. A later one of the robe alone counted as its next version and took over the tags. Things shown side by side go on only to a picture that has all of them, and a tag never goes on without its thing.

<a id="p48"></a>

### 48. Something new is made at once, without being shown

Where: (`rehearsal.py`, `aurora_mcp.py`): shortly after a yes, known things need no look. What goes into a hak was taken for a known one, for only the files of the module were compared. Test: `test_a_yes_counts_for_repairs_and_not_for_the_next_wish`.

<a id="p49"></a>

### 49. A mistake in our own code looks like something that only the toolset can do

Where: (`aurora_mcp.py`): only `ToolError`, `ValueError` and `RuntimeError` are about the wish. All others are told as a fault of the tool.

<a id="p50"></a>

### 50. The same step twice

Where: (`aurora_mcp.py`): small models call it once more to be sure, and eight sailors sat there instead of four. The very same step counts once.

<a id="p51"></a>

### 51. "Call new_area first", though the hall was just shown

Where: (`jobs.py`): an answer about what is missing also has to look at what is only shown so far, and name it. Small models believe every word of it.

<a id="p52"></a>

### 52. A spell that somebody was given is gone

Where: (`plans.py`): the toolset's window for levels writes each class anew. What a library gives comes after the levels.

<a id="p53"></a>

### 53. Pictures vanish from the page after an hour

Where: (`browser.py`): `tidy` throws away what no scene names. Whatever is new in a scene has to be found there, too.

<a id="p54"></a>

### 54. The picture of a finished scene is black

Where: (`world.js`): it was taken while the camera still stood outside.

<a id="p55"></a>

### 55. A tool of a library works, but with the preview on it is only "TypeError: seen() got multiple values for argument" ...

Where: (`tilesets/library.py`): what draws it took a parameter `name` of its own, and the tool has one, too, whose values all come by name. A function that gets the values of a tool has its own parameters before a `/`. Nobody had called `build_into` with the preview on since the tilesets became a library (test_a_building_is_shown_before_it_is_made).

<a id="p56"></a>

### 56. "AttributeError: 'NoneType' object has no attribute ..." when no module is open

Where: (`aurora_mcp.py`): what only goes into a hak needs no module, but its preview asked for the module's memory and file. Ask `its_module()`, never `session.module` alone. `test_nothing_falls_over_that_is_called_too_early` calls each tool of the libraries, and `shelving.too_early` any other.

<a id="p57"></a>

### 57. "KeyError: 'castlehall.git'"

Where: (`plans.py`, `jobs.py`): a small model names an area that isn't there yet, and learns nothing from a bare fault. `whereto.no_area` says which there are and how it is made.

<a id="p58"></a>

### 58. A model that isn't there ends in "FileNotFoundError"

Where: (`glb.py`): the file of a user is asked for before it is read, and the answer says what to give instead.

<a id="p59"></a>

### 59. Two swords of one wish look the same after the yes, or a loop plays the growl of another sound

Where: (`hakbox.py`, `modelbox.py`): who looked for a free number asked the hak on the disk, and before the yes nothing of the wish is in it. Each change of own armor also left its 478 files behind for good. Makers ask `hakbox.all_names` and `all_files`, which know both; `test_nobody_who_makes_something_asks_the_disk_alone`, `test_two_of_a_kind_stay_two_and_a_change_leaves_nothing_behind`.

<a id="p60"></a>

### 60. An own sword that comes before the first area of a module is made twice, and its hak keeps the files of the first

Where: (`jobs.py`): after the yes the hak was written, then `brought` asked where players begin in the new area, and there was none ("list index out of range"). Then each step was made once more, with the next free numbers. Taking somebody from another module into an empty one failed the same way. Without any area `brought` writes into the closed module now. Tests: class `Empty` in `test_whole.py`.

<a id="p61"></a>

### 61. A statue is called `thorn` when it is made at once, and `thorn2` when it was shown first

Where: (`sculpting/studio.py`): it left out the files of its own hak when it asked which names are taken, so a sword Thorn in there could lose its pictures to it. Whatever lies in the hak counts. Test: `test_one_called_like_a_sword_gets_files_of_its_own`.

<a id="p62"></a>

### 62. Somebody is shown, the user says yes, and only then it is told that the module has no area

Where: (`jobs.py`): the toolset raises levels in a window that needs an open area, and what is only shown needs none. Their sword lay in the hak by then. `needs_area` says it before anything is shown or written, and a module on paper refuses it, too. Test: `test_who_needs_an_area_is_told_so_before_anybody_says_yes`.

<a id="p63"></a>

### 63. "No picture: nothing is called ..." for what a tool of a library has just taken out, though its words are right

Where: (`aurora_mcp.py`): a library draws its last step by doing it once more, and on the stage it was done already. `shown_so_far` calls `sees` on `one.earlier`, the wish without its last step. A fault in the drawing costs the picture and not the wish; kept results and tests still see it (`rehearsal.strict`).

<a id="p64"></a>

### 64. A model was changed in Blender, and "That is step 1 of preview 1 already"

Where: (`aurora_mcp.py`): it is saved under its old name, so the call was the same to the letter, and nobody saw the new shape before the yes. A step also goes by what lies behind its words (`behind`): the files that it names, what the user said of their world, and what a maker adds with `shelf.Maker.behind`. `test_the_same_words_for_another_model_show_it_again`.

<a id="p65"></a>

### 65. In fast mode the toolset is closed, opened and imports more often than in the usual way

Where: (`aurora_mcp.py`): after a yes a whole wish came in at once, but in fast mode each call, and each library that took over some of its words, went by itself: six imports for four sailors, three haks for a king and his cook. A call is now played on paper first, `do_steps` takes whole tools and brings all of them in at once, and `trips.py` counts it. `test_no_library_makes_a_trip_too_many` tells when a library gets more.

<a id="p66"></a>

### 66. In fast mode a wish that was one `do_steps` opens the module twice

Where: (`made_together` in `aurora_mcp.py`): all steps up to the first one that can't be played on paper come in together, and what follows is another trip. `add_haks` between the models and `place` was such a step, though its hak came along anyway, and the guides say to do it in this order. `trips.py` counts the trips; `test_a_hak_that_is_added_between_them_costs_no_trip`.

<br>

<div align="center">

⬅️ [Pitfalls: Files and haks](Pitfalls-Files-and-haks)  ·  🏠 [Home](Home)  ·  [Pitfalls: On paper, kept results and tests](Pitfalls-On-paper-kept-results-and-tests) ➡️

</div>
