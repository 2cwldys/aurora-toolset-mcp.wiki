<img src="images/header-Pitfalls-Files-and-haks.svg" alt="Pitfalls: Files and haks: 42 things that went wrong once, and what keeps them away" width="100%">

42 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. [A door led into somebody else's yard](#p1)
2. [The number of a faction is its place in the list](#p2)
3. [A number doesn't say which row it is](#p3)
4. [Three people had five guards on the second evening](#p4)
5. [The second evening asked what the first had settled](#p5)
6. [A row that was never sent counts as known](#p6)
7. [An empty area is every other empty area](#p7)
8. [Two doors lead to the first of two waypoints](#p8)
9. [An area is suddenly there twice, oldmill and oldmil2](#p9)
10. [The same people, and yet each differs](#p10)
11. [The toolset stays closed after a fault](#p11)
12. [What two people made the same came twice, or two of a thing became one](#p12)
13. [A number that counts something is a question that nobody can answer](#p13)
14. ["No coat", and the armor still has it](#p14)
15. [A 0 that was never written](#p15)
16. [A file of the game holds what belongs to another one](#p16)
17. [A blueprint isn't found although it was just made](#p17)
18. [What only the user has counts as a part of the game](#p18)
19. ["Blacklake" isn't found in the game's own modules](#p19)
20. [A row that was added is gone, or moved](#p20)
21. ["No creature 'Wolf' that is one whole model", though the guide names it](#p21)
22. [A new wolf, spider or skeleton is in no palette, and place doesn't find it](#p22)
23. [A monster can't be opened in the toolset, and edit_blueprint takes it for one of the game](#p23)
24. ["No tileset is called ..." for one that was made a moment ago](#p24)
25. [Everything takes long in a big module, and nothing on paper shows why](#p25)
26. [Now and then somebody is level 1 again, though the levels were just made](#p26)
27. [A question about a big module takes seconds, and the same one again takes as long](#p27)
28. [Going through all areas takes twice as long as soon as somebody keeps what was read](#p28)
29. [With a big hak in the module everything takes long, or the hak is "in use by the toolset or the game" though neither runs](#p29)
30. [After the yes the new one is in the palette, and in the game it is still the old one](#p30)
31. [An own sword gets a longer blade, and its magic is gone, or the one in the shop is still the short one](#p31)
32. [The same, while no module is open](#p32)
33. [An own chest is made once more without a lid, and its blueprint still opens it](#p33)
34. [A sword that got magic later is sold and found without it, or edit_blueprint takes it for one of the game](#p34)
35. [A second module gets the hak, and "No placeable is called 'Small Tower'"](#p35)
36. [A tower in another module changes along, or wears the pictures of a sword](#p36)
37. [An own chest gets another color, and its lock and its script are gone](#p37)
38. [Two modules with the same hak, each with its "Old Stool", and both stools look like the second](#p38)
39. [A black sword that came from another module gets a green glow, and is no longer black](#p39)
40. [A wolf is made larger, and its level, its talk and its portrait are gone](#p40)
41. ["One can open the chest now", and the one in the hall is still scenery](#p41)
42. [Changed and saved, and in the game it is as before](#p42)

<a id="p1"></a>

### 1. A door led into somebody else's yard

Where: (`places_in` in `exchange.py`): Ben packed the mill alone, and its new door leads to a waypoint in his yard. Anna had a waypoint with the same tag, so his door led to hers, without a word. A pack tells now which place a door means, also if the place isn't in it, and names those that are missing. Test: `test_a_door_to_a_place_that_comes_later`.

<a id="p2"></a>

### 2. The number of a faction is its place in the list

Where: (`in_place` in `exchange.py`): the list was merged by name, and new ones stood there in the order of the alphabet. The numbers fitted only because they had been given in that order, too, and a faction without a name was left at the end. Test: `test_the_same_number_and_the_same_name_for_different_things`.

<a id="p3"></a>

### 3. A number doesn't say which row it is

Where: (`things_in` in `exchange.py`): with a third person the last version that two of them share can have other numbers than both have now, and a throne looked like an altar without a question. Each row, text and faction gets its identity once, when it is first seen, and the history keeps it. Played with 700 random stories of two to four people, four of them are `test_whatever_they_do`.

<a id="p4"></a>

### 4. Three people had five guards on the second evening

Where: (`free` in `takeover.py`, `same_things` in `exchange.py`): each had made a `guard`, and who got which new name went by who came first. So two of them had the same two under each other's names. The name follows from the thing itself now, from its first version, and by that one it is known again under any name. Tests: `test_three_of_them_come_to_the_same`, `test_the_same_thing_under_two_names`.

<a id="p5"></a>

### 5. The second evening asked what the first had settled

Where: (`History.taken` in `exchange.py`): what comes out of taking in is a version that both have, but its bytes were never kept. So the next time was compared with an older one, and a field that only one of them had changed since then was a question, or fell back. It is kept now. Test: `test_the_next_evening_counts_from_the_last_one`.

<a id="p6"></a>

### 6. A row that was never sent counts as known

Where: (`exchange.py`): Ben got three rows of a table with an area, together with the mark of the whole table. When all of it came later, it "was there already". A part of a file goes along without the mark of the whole one. `test_a_part_brings_what_belongs_to_it_and_leaves_the_rest`.

<a id="p7"></a>

### 7. An empty area is every other empty area

Where: (`exchange.py`): what has another name now was found by its contents, and two new areas with nothing in them were taken for the same one. Only a name that was written down as changed counts as changed. `test_both_change_the_same_module_at_once_and_have_the_same_afterwards`.

<a id="p8"></a>

### 8. Two doors lead to the first of two waypoints

Where: (`tags` in `exchange.py`): two people had each made a WP_IN. File names and numbers get out of each other's way, and so must the tags that doors lead to.

<a id="p9"></a>

### 9. An area is suddenly there twice, `oldmill` and `oldmil2`

Where: (`one_thing` in `exchange.py`): both had it from the beginning, but no earlier version was known, so it passed for two things with one name. An area counts by its ground, and without an earlier version two that have most of their tiles or fields in common are one. `test_nobody_knows_how_it_began`.

<a id="p10"></a>

### 10. The same people, and yet each differs

Where: (`of_module` in `exchange.py`): what the toolset leaves out of an area when it saves it, such as `PaletteID`, stood in one copy and not in the other. And the toolset writes the same settings in other bytes than we do: a pack without anything new closed the toolset all the same. What is new goes by the marks, never by the bytes.

<a id="p11"></a>

### 11. The toolset stays closed after a fault

Where: (`reopened` in `aurora_mcp.py`): a hak was in use just when the module was closed for it, and nobody opened it again. It is opened in any case, then the fault is told.

<a id="p12"></a>

### 12. What two people made the same came twice, or two of a thing became one

Where: (`merging.py`): both copies put the same bed into a room, each behind another neighbor. What is new is counted over the whole list: the very same thing on both sides is one, but whoever put down two barrels keeps two. The same goes for rows of a table (`apart`). Kept away by `test_it_doesnt_matter_who_does_it`, 400 areas at random.

<a id="p13"></a>

### 13. A number that counts something is a question that nobody can answer

Where: (`talk` in `merging.py`): both added lines to a conversation, and "NumWords: 41 or 38?" came up. Such fields are left out and counted at the end.

<a id="p14"></a>

### 14. "No coat", and the armor still has it

Where: (`armor` in `modelbox.py`): made once more, a thing keeps what it has and gets what is new. The game's older armors have no field for a coat at all, so nothing said that the coat is off, and the one from before stayed. A piece that neither the new one nor its model names is 0 now. `test_made_once_more_it_keeps_its_look_and_what_it_got_since`.

<a id="p15"></a>

### 15. A 0 that was never written

Where: (`libraries/loading/waiting.py`): when the toolset saves an area, it adds fields such as `SunFogAmount` with a 0. Compared with what was planned, each area looked different right after it was made. Whoever compares how two things look counts a 0 like nothing.

<a id="p16"></a>

### 16. A file of the game holds what belongs to another one

Such as "There is no class 'fighter'. There are: Acid Fog, Aid ..." (`terrain.py`): the readers of the library `nwn` go to a place and then read, and two threads share one open file. All of them read in turn now, `test_two_who_read_at_once_get_what_they_asked_for`. Whoever opens game files past these readers needs a lock, too.

<a id="p17"></a>

### 17. A blueprint isn't found although it was just made

Where: (`rehearsal.py`): it lies in a hak, or is only shown so far, and is no file of the module. Ask the palette's list, which has them all.

<a id="p18"></a>

### 18. What only the user has counts as a part of the game

Where: (`release.py`, `rulebook.py`): the game's own way to find a file also looks into the user's folders. Ask where it lies before you leave it out of something.

<a id="p19"></a>

### 19. "Blacklake" isn't found in the game's own modules

Where: (`parcel.py`): names there are numbers of the game's texts. `palette.spoken` gives the words.

<a id="p20"></a>

### 20. A row that was added is gone, or moved

Where: (`hakbox.py`, `modelbox.py`): creatures, items and doors remember its number. `modelbox.put_row` finds the row of an earlier version again.

<a id="p21"></a>

### 21. "No creature 'Wolf' that is one whole model", though the guide names it

Where: (`skeletons.py`): the game's table calls it Dog_Wolf, and a stone golem Golem_Stone. Creatures are found as people call them; `test_a_creature_is_found_as_people_call_it`.

<a id="p22"></a>

### 22. A new wolf, spider or skeleton is in no palette, and `place` doesn't find it

Where: (`skeletons.py`): it took over the abilities of the first blueprint with that body, and that one only comes when a ranger or a spell calls it. Its folder of the palette (253, 254) doesn't exist, and the toolset shows such a blueprint nowhere, without a word. Only examples that the palette shows are taken; `test_its_example_is_one_that_the_palette_shows`. Paper hides them now, too (`paper.py`).

<a id="p23"></a>

### 23. A monster can't be opened in the toolset, and edit_blueprint takes it for one of the game

Where: (`aurora_mcp.py`): made at once its blueprint went into the hak, made after a yes into the module. `into_hak(..., blueprints=...)` brings it into the module both times; `test_a_blueprint_comes_into_the_module_and_only_the_rest_into_the_hak`.

<a id="p24"></a>

### 24. "No tileset is called ..." for one that was made a moment ago

Where: (`tilebook.py`, `tilesets/library.py`): the module does not have its hak yet, or it is only shown so far. `tilebook.every` counts what stands on the stage, too, and `with_own` puts the hak that is written into before those of the module (test_a_new_tileset_and_what_is_built_in_it_are_one_wish).

<a id="p25"></a>

### 25. Everything takes long in a big module, and nothing on paper shows why

Where: (`module_check.py`): whoever wants to know anything asks for the files of the module (`check.files()`, `own_files()`, `module_haks()`), a `make_person` about a hundred times, and each time all of it came from the disk. During one call of a tool it is read once now, and again if its file has changed (`read_once`). On paper the module lies in memory, so measure such things with a real file: `test_so_does_every_tool_that_a_client_calls`.

<a id="p26"></a>

### 26. Now and then somebody is level 1 again, though the levels were just made

Where: (`module_check.py`): two saves came within the same tick of the clock, the file had the same size and the same time, and what was read before the second one counted on. What was read of a file younger than 0.1 s isn't kept (`SETTLED`): `test_two_saves_within_the_same_moment_are_told_apart`.

<a id="p27"></a>

### 27. A question about a big module takes seconds, and the same one again takes as long

Where: (`module_check.load_gff`): each area and each blueprint was read anew for everybody who asked, in our kept results 28,778 times for 1,208 different files. What was read is put away by the contents of the file (`gfftree.py`, at most 32 MB of files), and each gets a tree of their own: `test_whoever_changes_what_he_got_changes_it_for_nobody_else`. Whoever reads them past `load_gff`, with `gff.read`, waits each time.

<a id="p28"></a>

### 28. Going through all areas takes twice as long as soon as somebody keeps what was read

Where: (`gfftree.py`): Python's collector comes by after every 2,000 new objects, so in the middle of a file, and each of its full rounds goes through all that is kept. It rests now while a file is read (`at_rest`), and what is kept lies in few and flat tuples: `test_the_collector_of_python_waits_until_a_file_is_read`. A sampler that looks from another thread points to the wrong lines, those that let go of the lock; `gc.callbacks` tells it.

<a id="p29"></a>

### 29. With a big hak in the module everything takes long, or the hak is "in use by the toolset or the game" though neither runs

Where: (`terrain.found_file`, `stage.py`): for each file that somebody looked for, the list of all files in each hak was read again, `name in erf.Reader(...)` reads even the file itself, and a preview held its haks open. `hakfile.Hak` reads the list once for as long as the hak stays as it is, and opens it only to take something out: `test_its_list_is_read_once_for_all_who_look_for_a_file`, `test_nobody_finds_it_in_use`.

<a id="p30"></a>

### 30. After the yes the new one is in the palette, and in the game it is still the old one

Where: (`at_once` in `aurora_mcp.py`): a hak of ours had its blueprint from an earlier version. The module got the new one, the hak kept the old one, and the game looks into the haks first. `brought_in(..., later=...)` changes both. `test_what_a_hak_has_from_before_is_made_anew_there_too_when_a_whole_wish_comes_in`.

<a id="p31"></a>

### 31. An own sword gets a longer blade, and its magic is gone, or the one in the shop is still the short one

Where: (`modelbox.py`): who had made it before was asked of the hak only, and since blueprints come into the module it lies there. So it counted as a new one: with another number, and with a plain blueprint in place of the one that somebody had changed. A thing of another kind could take its code, too, and its pictures with it. `made_before(hak, code, own)` asks the module first, and `blueprint(..., was=...)` changes only what the call says; `test_an_own_sword_that_is_made_once_more_keeps_its_look_and_its_magic`.

<a id="p32"></a>

### 32. The same, while no module is open

Where: (`guests.at_hand`): the blueprint lives in a module, and there is none to ask. So the sword got another number, and a sentence with the name of the first one made a second one. The makers get the blueprints as they were made then; `test_made_once_more_while_no_module_is_open_it_is_still_the_same_one`.

<a id="p33"></a>

### 33. An own chest is made once more without a lid, and its blueprint still opens it

Where: (`modelbox.placeable`): what a blueprint got since stays when its thing is made anew, and so did the script and the first state that had come with the lid. What comes with a movement goes with it; `test_a_placeable_opens`.

<a id="p34"></a>

### 34. A sword that got magic later is sold and found without it, or edit_blueprint takes it for one of the game

Where: (`guests.py`): it was made before its hak was in the module, so its blueprint lay in the hak, and there it stayed. The toolset changes the one of the module, and the game takes the one of the hak. It is only a guest there now: with `add_haks` it goes into the module itself, and the hak lets go of it; `test_a_sword_that_got_magic_later_is_sold_and_found_with_it`.

<a id="p35"></a>

### 35. A second module gets the hak, and "No placeable is called 'Small Tower'"

Where: (`guests.py`): its shape and pictures are in the hak, and its blueprint lives in the module it was made for. Nothing said so, and it looked as if the hak was broken. `add_haks`, `place`, `edit_blueprint` and `find_blueprints` name what lives elsewhere now, and the call that brings it. A copy of each blueprint as it was made is kept for that; if somebody changed the one in its own module since, it comes from there; `test_it_is_told_what_lives_elsewhere_and_gets_it_with_one_call`, `test_what_was_changed_since_comes_from_its_own_module`.

<a id="p36"></a>

### 36. A tower in another module changes along, or wears the pictures of a sword

Where: (`into_hak` in `aurora_mcp.py`): both modules have the hak, and a code that is free in the open one isn't free in there. Another kind of thing is refused now, and the same kind says LOOK, with the name of the one that changes along; `test_the_same_code_there_is_the_same_thing`.

<a id="p37"></a>

### 37. An own chest gets another color, and its lock and its script are gone

Where: (`libraries/things/workshop.py`): its blueprint lay in the hak, where the toolset can't open it, and each `make_thing` with the same name wrote a new one. It lives in the module now, and only what the sentence says is new; `test_made_once_more_it_keeps_what_it_got`. The same for what was sculpted (`studio.py`), `test_with_another_shape_it_keeps_what_it_got`.

<a id="p38"></a>

### 38. Two modules with the same hak, each with its "Old Stool", and both stools look like the second

Where: (`libraries/things/workshop.py`): a free name was only looked for among the blueprints of the hak, and not among its models. `modelbox.taken(hak, haks)` has the names of all files, so ask it as it is; `test_in_another_module_the_same_name_is_another_thing`.

<a id="p39"></a>

### 39. A black sword that came from another module gets a green glow, and is no longer black

Where: (`footprint.py`): the sentence that it was made from stands in its comment, and behind it "Brought from Ruby Hall ...". Weapons, armor, cloaks, things and sounds took all of it for the sentence, or for a new one. `footprint.wish_in(comment, mark)` reads the one line, `with_wish` changes it and keeps the rest; `test_what_was_taken_over_is_changed_as_at_home`.

<a id="p40"></a>

### 40. A wolf is made larger, and its level, its talk and its portrait are gone

Where: (`libraries/monsters/monsters.py`): `make_monster` with the same code wrote a new blueprint over the one that somebody had changed. It asks for that one first now, as swords and towers do (`modelbox.made_before`), and only its look and its name are new. A program that makes a blueprint asks what is there under that name; `test_made_once_more_it_stays_the_same_monster`.

<a id="p41"></a>

### 41. "One can open the chest now", and the one in the hall is still scenery

Where: (`followed` in `jobs.py`): a blueprint is only the pattern of what is placed later, and what stands in an area has all of its fields itself. So the hall showed the new look, for that is in a table and a picture, and kept the old name, no click and no inventory. It goes with its blueprint now, field by field, as people do. What somebody changed there stays and is told, and what has something in it stays a container; `test_what_stands_in_an_area_goes_with_it`.

<a id="p42"></a>

### 42. Changed and saved, and in the game it is as before

Where: (`guests.py`): one of the module's haks has a blueprint of the same name. The toolset shows and changes the one of the module, and the game looks into the haks first (nwn.wiki, "Content Load Order"). `edit_blueprint` and `check_haks` say so now, and how that hak gets rid of its copy; `test_what_the_game_never_takes_is_told`.

<br>

<div align="center">

🏠 [Home](Home)  ·  [Pitfalls: Shown first, then made](Pitfalls-Shown-first-then-made) ➡️

</div>
