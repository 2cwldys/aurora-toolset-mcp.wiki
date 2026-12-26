<img src="images/header-Pitfalls-A-place-and-who-and-what-is-in-it.svg" alt="Pitfalls: A place, and who and what is in it: 39 things that went wrong once, and what keeps them away" width="100%">

39 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. ["At the bar" led to a barrel again](#p1)
2. [Chests and traps for level 5, and goblins for level 1 beside them](#p2)
3. [Twenty goblins by one fire were as easy as one of them](#p3)
4. [A cocoon isn't found, though there is one](#p4)
5. [Rooms behind a door count as "nobody gets there on foot", or a way leads over a fence](#p5)
6. [The preview showed no sky](#p6)
7. [Players see black behind the last tile of a new area](#p7)
8. ["Other music plays there", about the tune that was made for it](#p8)
9. [The tune that the user had liked was another one in their crypt](#p9)
10. ["Next to the bar": "nothing in the tavern is called 'the bar'", though a bar stands there](#p10)
11. ["IT IS BROUGHT INTO Hall", and nothing stands there](#p11)
12. ["Next to the bar": "nothing in the tavern is called 'the bar'", or the barkeep stands by the barrels](#p12)
13. [A word means one thing inside and another outside](#p13)
14. ["Servants" was asked for, and none is in the hall](#p14)
15. [A new module can't be saved after a hak came into it](#p15)
16. [The same step of making is tried sixty times](#p16)
17. [A crate lies 3.5 m under water](#p17)
18. [The picture of who comes in is black](#p18)
19. [A harbor without water](#p19)
20. ["Nothing is called Pier", or "3 fit Boat", and nobody was placed](#p20)
21. ["A net hanging from a post" becomes a post](#p21)
22. ["No pews is there" in a chapel full of them](#p22)
23. [A trial says a dog is missing, and there he lies](#p23)
24. [One popup is answered 55 times, for the same call is made 55 times](#p24)
25. [After the check the model does what an answer told it, and it is not run](#p25)
26. ["A dog next to the crate, a crate" places no dog, or puts him into the crate](#p26)
27. [A beggar calls where seagulls were wished for](#p27)
28. [Fishermen "on the quay" mend their nets in the middle of a street](#p28)
29. ["A crate that fell open, spilling old fish" becomes an old man](#p29)
30. ["No room for: Boat", and three of them lie there](#p30)
31. ["No free seat for Villager", in a snowy street](#p31)
32. ["The module start location is placed in an invalid location", and nothing is saved](#p32)
33. [Players begin in the middle of a village, though its plan tells a way in](#p33)
34. [Guards "at the gate" stand before the door of some house](#p34)
35. [Snow falls on green grass](#p35)
36. ["No well is there for Guard", beside the well](#p36)
37. ["Not understood: a stream", and a bridge that leads nowhere](#p37)
38. [What was made for a new hall lies in its middle, one thing in the other and all of it in the rock, and the answer says that nothing more is to do](#p38)
39. [Players stand in the wall when the game begins, though the hall has rooms](#p39)

<a id="p1"></a>

### 1. "At the bar" led to a barrel again

Where: (`jobs.py`): once `best` took the article away by itself, "the bar" was found as the beginning of Barrel, before anybody asked for what furnish calls a bar. Whoever has better words for a thing than the beginning of another one asks with `as_said=True`. Two branches were right by themselves, and wrong together: only the tests of the merged state show that. Test: `test_what_furnish_calls_a_thing_finds_it`.

<a id="p2"></a>

### 2. Chests and traps for level 5, and goblins for level 1 beside them

Where: (`newcomers.py`): grade changed nobody who stands somewhere, for they could be the user's own work. Whoever came with the same wish isn't: `bench.this_wish()` has the files from before its first step, also when it goes on after a stop. They get levels now, or somebody stronger of the palette takes the place. Test: `test_whoever_came_with_the_wish_fits_after_one_yes`

<a id="p3"></a>

### 3. Twenty goblins by one fire were as easy as one of them

Where: (`yardstick.py` of levels): the level of an area was the middle of its single creatures, and an encounter counted without how many it brings. Eight chapters of the game's own campaigns came out three levels too low like that, and an ambush that a trigger calls was no fight at all. Whoever stands within 15 m of one another is one fight now, twice as many are two steps more, encounters at one spot begin together, and a trigger that calls enemies says how hard they are (`yardstick.CALLS`). Tests: `test_who_stands_together_fights_together`, `test_two_of_a_kind_are_two_steps`, `test_six_at_once_are_weaker_ones`.

<a id="p4"></a>

### 4. A cocoon isn't found, though there is one

Where: (`jobs.py`): people and models say "a cocoon", and the palette calls it Cocoon. If nothing has the name with its article, `best` looks once more without it, so "the Old Web" is still found by its whole name first. Test: test_whole_jobs_find_what_is_meant

<a id="p5"></a>

### 5. Rooms behind a door count as "nobody gets there on foot", or a way leads over a fence

Where: (`ways.py`, `walk.py`): a way was looked for on a grid of 1 to 3 m. Its points fell beside the doorways: of a dungeon of the game with 6,341 m² only 137 were found, and of three more areas a third to a half was missing. In a graveyard it stepped over the wall. So "the last chamber" and traps on the way were wrong. The grid is 0.71 m now, 14 steps to a tile: shorter than the room that somebody needs, so no step goes over anything, and equal tiles are looked at once. Tests: `test_people_get_through_every_doorway`, `test_nobody_steps_over_a_fence`.

<a id="p6"></a>

### 6. The preview showed no sky

Where: (`previewer/page/heaven.js`): nobody saw before the yes what hangs over their area. The page draws the game's own models now, for each time of the day, and the camera behind a player may look up. `preview(area="NAME > sky")`. Tests: test_an_area_has_the_sky_that_a_player_sees, test_the_page_shows_the_sky_of_the_hour_and_lets_one_look_up

<a id="p7"></a>

### 7. Players see black behind the last tile of a new area

Where: (`plans.py`, `moods.sky_over`): the toolset gives each area outside the sky of its ground, and a plan gave it none. So an area that was shown first and made after the yes had none either. A plan has the same sky as the toolset now, and it goes with the weather. "No sky" leaves it out. Test: test_outside_there_is_a_sky_from_the_start

<a id="p8"></a>

### 8. "Other music plays there", about the tune that was made for it

Where: (`libraries/sounds/listened.py`): rows were compared with those that the game has for a tavern, and a row of one's own is none of these. Whatever stands behind the last row of the game was put there on purpose. `test_listened.py`.

<a id="p9"></a>

### 9. The tune that the user had liked was another one in their crypt

Where: (`libraries/music/playing.py`): "organ music" says no kind of music, so the place helps, and without an area there is no place. If a tune of these words lies in the hak already, it is the one that was listened to, and it stays: `placed`. What goes on from it, "slower", keeps its kind too. `test_what_was_heard_without_an_area_is_what_the_area_gets`.

<a id="p10"></a>

### 10. "Next to the bar": "nothing in the tavern is called 'the bar'", though a bar stands there

Where: (`jobs.py`, `called_so`): "bar" was found, but not with the word that everybody puts before it, and "hearth" is what `furnish` calls a fireplace. A name is looked for as it was said, then without "the" or "a", then as furniture that goes by another word. Whoever was to stand there stayed in the palette. Test: `test_what_furnish_calls_a_thing_finds_it`.

<a id="p11"></a>

### 11. "IT IS BROUGHT INTO Hall", and nothing stands there

Where: (`studio.py` of the library sculpting): it only listened for a fault, and "Not placed: there is no floor in hall yet" is an answer like any other. What another tool says about its own work is read before one says that it is done. `test_a_wish_with_its_place_is_brought_there_at_once`.

<a id="p12"></a>

### 12. "Next to the bar": "nothing in the tavern is called 'the bar'", or the barkeep stands by the barrels

Where: (`jobs.py`, `called_so`): nothing was found with the word "the", which everybody puts before it. Without it "bar" was found, but as the beginning of "Barrel", and "hearth" is what `furnish` calls a fireplace. A name is looked for as it was said, then without "the" or "a", by whole words; then as furniture that goes by that word or another for it, and last by parts of words. Test: `test_what_furnish_calls_a_thing_finds_it`.

<a id="p13"></a>

### 13. A word means one thing inside and another outside

Where: (`libraries/life/company.py`): "near the inn" was the table of the smith, for in a tavern "the inn" is its bar and its tables. In a street it is the building, and if none stands there, the answer says so.

<a id="p14"></a>

### 14. "Servants" was asked for, and none is in the hall

Where: (`company.py`, `wanted.py`): "serves food at the table" was heard as "at the table" only, and somebody with a name had no trade any more. Tests: `test_who_serves_the_table_is_at_the_table`, `test_the_program_fills_the_hall_itself`.

<a id="p15"></a>

### 15. A new module can't be saved after a hak came into it

Where: (`jobs.py`): the toolset refuses every module without an area, and a thing from a hak was imported before the first area was in. While there is none, it is written into the closed file. Test: class `Empty` in `test_whole.py`.

<a id="p16"></a>

### 16. The same step of making is tried sixty times

Where: (`agent.py`): what stops the same way twice ends there. Test: `test_making_that_fails_twice_ends_there`.

<a id="p17"></a>

### 17. A crate lies 3.5 m under water

Where: (`jobs.py`): the ground of a harbor is the bottom of the sea. Test: `test_a_crate_does_not_go_under_water`.

<a id="p18"></a>

### 18. The picture of who comes in is black

Where: (`viewpoint.py`, `scenes.py`): the camera stood behind the wall of the room. It is kept inside.

<a id="p19"></a>

### 19. A harbor without water

Where: (`rooms.py`): "a small harbor" meant nothing to the rooms, so three boats cut three holes into a street, and people stood where nobody can walk. Words that need water bring it. Test: `test_a_harbor_has_water`.

<a id="p20"></a>

### 20. "Nothing is called Pier", or "3 fit Boat", and nobody was placed

Where: (`jobs.py`): next to a pier is the edge of the water, and of several boats the one with the least beside it is taken, with a word about the others. Tests: `test_next_to_the_pier_is_the_edge_of_the_water`, `test_next_to_finds_the_building`.

<a id="p21"></a>

### 21. "A net hanging from a post" becomes a post

Where: (`things/maker.py`): the last shape in a sentence was taken for the thing, also behind "near", "beside" or "hanging from". Test: `test_where_a_thing_is_does_not_make_it_another_one`.

<a id="p22"></a>

### 22. "No pews is there" in a chapel full of them

Where: (`furniture.py`): when one file stands for two names, each of them has to be in `ALIKE` both ways. Test: `test_the_pews_of_a_chapel_are_its_benches`.

<a id="p23"></a>

### 23. A trial says a dog is missing, and there he lies

Where: (`trials.py`): a check read only names, and he was called Barnaby. Another one was content though nobody could walk to two people. A check looks at what a player would see. "In the snow" was right for flakes over green grass. Test: `test_a_dog_with_a_name_is_a_dog`.

<a id="p24"></a>

### 24. One popup is answered 55 times, for the same call is made 55 times

Where: (`agent.py`): the program followed "goes on with step 1" for ever, answers were compared letter by letter though they count the times before, and a model that was refused could ask on and on. The same call with the same answer gets no third try, whoever makes it, numbers aside; after two refusals the program ends the wish and says what stood in the way. Tests: `test_the_same_failure_gets_no_third_try`, `test_a_step_that_stops_the_same_way_twice_ends_there`.

<a id="p25"></a>

### 25. After the check the model does what an answer told it, and it is not run

Where: (`agent.py`): one call was "enough", so nobody got a line to say. A call that an answer wrote out is run once. Test: `test_a_call_that_an_answer_wrote_out_is_never_too_much`.

<a id="p26"></a>

### 26. "A dog next to the crate, a crate" places no dog, or puts him into the crate

Where: (`meant.py`, `jobs.py`): one call was worked off line by line, and what it had placed was known by its spot only. What others stand beside comes first now. Tests: `test_what_others_stand_beside_comes_first`, `test_what_can_be_placed_is_placed_and_the_rest_is_named`.

<a id="p27"></a>

### 27. A beggar calls where seagulls were wished for

Where: (`soundbook.py`, `ambience.py`): three sounds in one sentence were looked for as one, and "calling" was all that fitted. A list is several sounds, and a gull is a seagull. Test: `test_a_list_of_sounds_is_several_sounds`.

<a id="p28"></a>

### 28. Fishermen "on the quay" mend their nets in the middle of a street

Where: (`company.py`, `doing.py`): a quay is a tile and no thing, so nothing had that name. Such words mean the edge of the water, and who fishes works there. Test: `test_nets_are_mended_at_the_water`.

<a id="p29"></a>

### 29. "A crate that fell open, spilling old fish" becomes an old man

Where: (`aurora_mcp.py`): every line for make_person was taken for somebody. One about a thing is left out, and the answer names the call for it. Test: the calls beside "Who shall it be" in `test_harness.py`.

<a id="p30"></a>

### 30. "No room for: Boat", and three of them lie there

Where: (`plans.py`): one library found no room, the next one did. What was built in the end is not told as missing. Test: `test_what_was_built_was_understood`.

<a id="p31"></a>

### 31. "No free seat for Villager", in a snowy street

Where: (`company.py`): a trade that sits by habit was told as a wish that failed. Outdoors only a seat that was asked for is missing. Test: `test_villagers_outside_need_no_seat`.

<a id="p32"></a>

### 32. "The module start location is placed in an invalid location", and nothing is saved

Where: (`plans.py`): the middle of an area can be a wood, with the clearing beside it. The next spot counts where one can stand, and who names a bad spot is told a free one. Test: `test_players_never_begin_where_nobody_can_walk`.

<a id="p33"></a>

### 33. Players begin in the middle of a village, though its plan tells a way in

Where: (`rooms.py`, `plans.py`): only a way in with a door counted, and outdoors it is a room by itself. Test: `test_who_comes_to_a_village_begins_at_its_way_in`.

<a id="p34"></a>

### 34. Guards "at the gate" stand before the door of some house

Where: (`living.py`, `company.py`): every door was a gate. Outdoors a gate, an entrance or an exit is where players come in. Test: `test_the_gate_of_a_village_is_no_house_door`.

<a id="p35"></a>

### 35. Snow falls on green grass

Where: (`housing.py`): a small model names the tileset "Rural" for a cold world, and what was named used to count. What the user didn't name gives way to the climate of their world, and the answer says so. Test: `test_a_new_area_belongs_to_the_users_world`.

<a id="p36"></a>

### 36. "No well is there for Guard", beside the well

Where: (`living.py`, `jobs.py`): a well, an inn or a bridge outdoors can be a tile or cross the edges of tiles, and then no list of objects has it. Test: `test_a_well_in_the_ground_is_a_place_too`.

<a id="p37"></a>

### 37. "Not understood: a stream", and a bridge that leads nowhere

Where: (`rooms.py`, `hamlet.py`): only rivers, lakes and ponds were water, with one place on one side of it. Test: `test_a_stream_is_water_and_a_bridge_leads_to_its_other_side`.

<a id="p38"></a>

### 38. What was made for a new hall lies in its middle, one thing in the other and all of it in the rock, and the answer says that nothing more is to do

Where: (`walk.py`, `jobs.py`): a new area inside is all wall until it gets rooms. Whoever found no floor got a row of spots from the middle on, free or not. Now nothing is placed where no floor is, and `new_area` and the answer name the one call that makes rooms; where only some of several things find room, it says how many. `test_nothing_is_put_into_a_wall`, `test_people_stand_beside_each_other`.

<a id="p39"></a>

### 39. Players stand in the wall when the game begins, though the hall has rooms

Where: (`jobs.py`, `rehearsal.py`): the first area has its start as soon as it is made. Before its rooms it is all wall, so the start lay in that wall, and there it stayed when the rooms came; a wish that was shown in two steps kept the start of the first one. It goes to the way in together with the rooms now, and the answer says so. `test_players_begin_on_the_floor_that_comes_later`.

<br>

<div align="center">

⬅️ [Pitfalls: People and their things](Pitfalls-People-and-their-things)  ·  🏠 [Home](Home)  ·  [Pitfalls: Local models and other clients](Pitfalls-Local-models-and-other-clients) ➡️

</div>
