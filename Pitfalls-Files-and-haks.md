<img src="images/header-Pitfalls-Files-and-haks.svg" alt="Pitfalls: Files and haks: 21 things that went wrong once, and what keeps them away" width="100%">

21 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. ["No coat", and the armor still has it](#p1)
2. [A 0 that was never written](#p2)
3. [A file of the game holds what belongs to another one](#p3)
4. [A blueprint isn't found although it was just made](#p4)
5. [What only the user has counts as a part of the game](#p5)
6. ["Blacklake" isn't found in the game's own modules](#p6)
7. [A row that was added is gone, or moved](#p7)
8. ["No creature 'Wolf' that is one whole model", though the guide names it](#p8)
9. [A new wolf, spider or skeleton is in no palette, and place doesn't find it](#p9)
10. [A monster can't be opened in the toolset, and edit_blueprint takes it for one of the game](#p10)
11. ["No tileset is called ..." for one that was made a moment ago](#p11)
12. [Everything takes long in a big module, and nothing on paper shows why](#p12)
13. [Now and then somebody is level 1 again, though the levels were just made](#p13)
14. [A question about a big module takes seconds, and the same one again takes as long](#p14)
15. [Going through all areas takes twice as long as soon as somebody keeps what was read](#p15)
16. [With a big hak in the module everything takes long, or the hak is "in use by the toolset or the game" though neither runs](#p16)
17. [After the yes the new one is in the palette, and in the game it is still the old one](#p17)
18. [An own sword gets a longer blade, and its magic is gone, or the one in the shop is still the short one](#p18)
19. [A sword that got magic later is sold and found without it, or edit_blueprint takes it for one of the game](#p19)
20. [A wolf is made larger, and its level, its talk and its portrait are gone](#p20)
21. [Changed and saved, and in the game it is as before](#p21)

<a id="p1"></a>

### 1. "No coat", and the armor still has it

Where: (`armor` in `modelbox.py`): made once more, a thing keeps what it has and gets what is new. The game's older armors have no field for a coat at all, so nothing said that the coat is off, and the one from before stayed. A piece that neither the new one nor its model names is 0 now. `test_made_once_more_it_keeps_its_look_and_what_it_got_since`.

<a id="p2"></a>

### 2. A 0 that was never written

Where: (`libraries/loading/waiting.py`): when the toolset saves an area, it adds fields such as `SunFogAmount` with a 0. Compared with what was planned, each area looked different right after it was made. Whoever compares how two things look counts a 0 like nothing.

<a id="p3"></a>

### 3. A file of the game holds what belongs to another one

Such as "There is no class 'fighter'. There are: Acid Fog, Aid ..." (`terrain.py`): the readers of the library `nwn` go to a place and then read, and two threads share one open file. All of them read in turn now, `test_two_who_read_at_once_get_what_they_asked_for`. Whoever opens game files past these readers needs a lock, too.

<a id="p4"></a>

### 4. A blueprint isn't found although it was just made

Where: (`rehearsal.py`): it lies in a hak, or is only shown so far, and is no file of the module. Ask the palette's list, which has them all.

<a id="p5"></a>

### 5. What only the user has counts as a part of the game

Where: (`release.py`, `rulebook.py`): the game's own way to find a file also looks into the user's folders. Ask where it lies before you leave it out of something.

<a id="p6"></a>

### 6. "Blacklake" isn't found in the game's own modules

Where: (`parcel.py`): names there are numbers of the game's texts. `palette.spoken` gives the words.

<a id="p7"></a>

### 7. A row that was added is gone, or moved

Where: (`hakbox.py`, `modelbox.py`): creatures, items and doors remember its number. `modelbox.put_row` finds the row of an earlier version again.

<a id="p8"></a>

### 8. "No creature 'Wolf' that is one whole model", though the guide names it

Where: (`skeletons.py`): the game's table calls it Dog_Wolf, and a stone golem Golem_Stone. Creatures are found as people call them; `test_a_creature_is_found_as_people_call_it`.

<a id="p9"></a>

### 9. A new wolf, spider or skeleton is in no palette, and `place` doesn't find it

Where: (`skeletons.py`): it took over the abilities of the first blueprint with that body, and that one only comes when a ranger or a spell calls it. Its folder of the palette (253, 254) doesn't exist, and the toolset shows such a blueprint nowhere, without a word. Only examples that the palette shows are taken; `test_its_example_is_one_that_the_palette_shows`. Paper hides them now, too (`paper.py`).

<a id="p10"></a>

### 10. A monster can't be opened in the toolset, and edit_blueprint takes it for one of the game

Where: (`aurora_mcp.py`): made at once its blueprint went into the hak, made after a yes into the module. `into_hak(..., blueprints=...)` brings it into the module both times; `test_a_blueprint_comes_into_the_module_and_only_the_rest_into_the_hak`.

<a id="p11"></a>

### 11. "No tileset is called ..." for one that was made a moment ago

Where: (`tilebook.py`, `tilesets/library.py`): the module does not have its hak yet, or it is only shown so far. `tilebook.every` counts what stands on the stage, too, and `with_own` puts the hak that is written into before those of the module (test_a_new_tileset_and_what_is_built_in_it_are_one_wish).

<a id="p12"></a>

### 12. Everything takes long in a big module, and nothing on paper shows why

Where: (`module_check.py`): whoever wants to know anything asks for the files of the module (`check.files()`, `own_files()`, `module_haks()`), a `make_person` about a hundred times, and each time all of it came from the disk. During one call of a tool it is read once now, and again if its file has changed (`read_once`). On paper the module lies in memory, so measure such things with a real file: `test_so_does_every_tool_that_a_client_calls`.

<a id="p13"></a>

### 13. Now and then somebody is level 1 again, though the levels were just made

Where: (`module_check.py`): two saves came within the same tick of the clock, the file had the same size and the same time, and what was read before the second one counted on. What was read of a file younger than 0.1 s isn't kept (`SETTLED`): `test_two_saves_within_the_same_moment_are_told_apart`.

<a id="p14"></a>

### 14. A question about a big module takes seconds, and the same one again takes as long

Where: (`module_check.load_gff`): each area and each blueprint was read anew for everybody who asked, in our kept results 28,778 times for 1,208 different files. What was read is put away by the contents of the file (`gfftree.py`, at most 32 MB of files), and each gets a tree of their own: `test_whoever_changes_what_he_got_changes_it_for_nobody_else`. Whoever reads them past `load_gff`, with `gff.read`, waits each time.

<a id="p15"></a>

### 15. Going through all areas takes twice as long as soon as somebody keeps what was read

Where: (`gfftree.py`): Python's collector comes by after every 2,000 new objects, so in the middle of a file, and each of its full rounds goes through all that is kept. It rests now while a file is read (`at_rest`), and what is kept lies in few and flat tuples: `test_the_collector_of_python_waits_until_a_file_is_read`. A sampler that looks from another thread points to the wrong lines, those that let go of the lock; `gc.callbacks` tells it.

<a id="p16"></a>

### 16. With a big hak in the module everything takes long, or the hak is "in use by the toolset or the game" though neither runs

Where: (`terrain.found_file`, `stage.py`): for each file that somebody looked for, the list of all files in each hak was read again, `name in erf.Reader(...)` reads even the file itself, and a preview held its haks open. `hakfile.Hak` reads the list once for as long as the hak stays as it is, and opens it only to take something out: `test_its_list_is_read_once_for_all_who_look_for_a_file`, `test_nobody_finds_it_in_use`.

<a id="p17"></a>

### 17. After the yes the new one is in the palette, and in the game it is still the old one

Where: (`at_once` in `aurora_mcp.py`): a hak of ours had its blueprint from an earlier version. The module got the new one, the hak kept the old one, and the game looks into the haks first. `brought_in(..., later=...)` changes both. `test_what_a_hak_has_from_before_is_made_anew_there_too_when_a_whole_wish_comes_in`.

<a id="p18"></a>

### 18. An own sword gets a longer blade, and its magic is gone, or the one in the shop is still the short one

Where: (`modelbox.py`): who had made it before was asked of the hak only, and since blueprints come into the module it lies there. So it counted as a new one: with another number, and with a plain blueprint in place of the one that somebody had changed. A thing of another kind could take its code, too, and its pictures with it. `made_before(hak, code, own)` asks the module first, and `blueprint(..., was=...)` changes only what the call says; `test_an_own_sword_that_is_made_once_more_keeps_its_look_and_its_magic`.

<a id="p19"></a>

### 19. A sword that got magic later is sold and found without it, or edit_blueprint takes it for one of the game

Where: (`guests.py`): it was made before its hak was in the module, so its blueprint lay in the hak, and there it stayed. The toolset changes the one of the module, and the game takes the one of the hak. It is only a guest there now: with `add_haks` it goes into the module itself, and the hak lets go of it, if the toolset has it open as soon as that is closed; `test_a_sword_that_got_magic_later_is_sold_and_found_with_it`.

<a id="p20"></a>

### 20. A wolf is made larger, and its level, its talk and its portrait are gone

Where: (`libraries/monsters/monsters.py`): `make_monster` with the same code wrote a new blueprint over the one that somebody had changed. It asks for that one first now, as swords and towers do (`modelbox.made_before`), and only its look and its name are new. A program that makes a blueprint asks what is there under that name; `test_made_once_more_it_stays_the_same_monster`.

<a id="p21"></a>

### 21. Changed and saved, and in the game it is as before

Where: (`guests.py`): one of the module's haks has a blueprint of the same name. The toolset shows and changes the one of the module, and the game looks into the haks first (nwn.wiki, "Content Load Order"). `edit_blueprint` and `check_haks` say so now, and how that hak gets rid of its copy; `test_what_the_game_never_takes_is_told`.

<br>

<div align="center">

🏠 [Home](Home)  ·  [Pitfalls: Shown first, then made](Pitfalls-Shown-first-then-made) ➡️

</div>
