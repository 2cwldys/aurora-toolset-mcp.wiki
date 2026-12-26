<img src="images/header-Pitfalls-A-place-and-who-and-what-is-in-it.svg" alt="Pitfalls: A place, and who and what is in it: 26 things that went wrong once, and what keeps them away" width="100%">

26 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. ["Next to the bar": "nothing in the tavern is called 'the bar'", or the barkeep stands by the barrels](#p1)
2. [A word means one thing inside and another outside](#p2)
3. ["Servants" was asked for, and none is in the hall](#p3)
4. [A new module can't be saved after a hak came into it](#p4)
5. [The same step of making is tried sixty times](#p5)
6. [A crate lies 3.5 m under water](#p6)
7. [The picture of who comes in is black](#p7)
8. [A harbor without water](#p8)
9. ["Nothing is called Pier", or "3 fit Boat", and nobody was placed](#p9)
10. ["A net hanging from a post" becomes a post](#p10)
11. ["No pews is there" in a chapel full of them](#p11)
12. [A trial says a dog is missing, and there he lies](#p12)
13. [One popup is answered 55 times, for the same call is made 55 times](#p13)
14. [After the check the model does what an answer told it, and it is not run](#p14)
15. ["A dog next to the crate, a crate" places no dog, or puts him into the crate](#p15)
16. [A beggar calls where seagulls were wished for](#p16)
17. [Fishermen "on the quay" mend their nets in the middle of a street](#p17)
18. ["A crate that fell open, spilling old fish" becomes an old man](#p18)
19. ["No room for: Boat", and three of them lie there](#p19)
20. ["No free seat for Villager", in a snowy street](#p20)
21. ["The module start location is placed in an invalid location", and nothing is saved](#p21)
22. [Players begin in the middle of a village, though its plan tells a way in](#p22)
23. [Guards "at the gate" stand before the door of some house](#p23)
24. [Snow falls on green grass](#p24)
25. ["No well is there for Guard", beside the well](#p25)
26. ["Not understood: a stream", and a bridge that leads nowhere](#p26)

<a id="p1"></a>

### 1. "Next to the bar": "nothing in the tavern is called 'the bar'", or the barkeep stands by the barrels

Where: (`jobs.py`, `called_so`): nothing was found with the word "the", which everybody puts before it. Without it "bar" was found, but as the beginning of "Barrel", and "hearth" is what `furnish` calls a fireplace. A name is looked for as it was said, then without "the" or "a", by whole words; then as furniture that goes by that word or another for it, and last by parts of words. Test: `test_what_furnish_calls_a_thing_finds_it`.

<a id="p2"></a>

### 2. A word means one thing inside and another outside

Where: (`libraries/life/company.py`): "near the inn" was the table of the smith, for in a tavern "the inn" is its bar and its tables. In a street it is the building, and if none stands there, the answer says so.

<a id="p3"></a>

### 3. "Servants" was asked for, and none is in the hall

Where: (`company.py`, `wanted.py`): "serves food at the table" was heard as "at the table" only, and somebody with a name had no trade any more. Tests: `test_who_serves_the_table_is_at_the_table`, `test_the_program_fills_the_hall_itself`.

<a id="p4"></a>

### 4. A new module can't be saved after a hak came into it

Where: (`jobs.py`): the toolset refuses every module without an area, and a thing from a hak was imported before the first area was in. While there is none, it is written into the closed file. Test: class `Empty` in `test_whole.py`.

<a id="p5"></a>

### 5. The same step of making is tried sixty times

Where: (`agent.py`): what stops the same way twice ends there. Test: `test_making_that_fails_twice_ends_there`.

<a id="p6"></a>

### 6. A crate lies 3.5 m under water

Where: (`jobs.py`): the ground of a harbor is the bottom of the sea. Test: `test_a_crate_does_not_go_under_water`.

<a id="p7"></a>

### 7. The picture of who comes in is black

Where: (`viewpoint.py`, `scenes.py`): the camera stood behind the wall of the room. It is kept inside.

<a id="p8"></a>

### 8. A harbor without water

Where: (`rooms.py`): "a small harbor" meant nothing to the rooms, so three boats cut three holes into a street, and people stood where nobody can walk. Words that need water bring it. Test: `test_a_harbor_has_water`.

<a id="p9"></a>

### 9. "Nothing is called Pier", or "3 fit Boat", and nobody was placed

Where: (`jobs.py`): next to a pier is the edge of the water, and of several boats the one with the least beside it is taken, with a word about the others. Tests: `test_next_to_the_pier_is_the_edge_of_the_water`, `test_next_to_finds_the_building`.

<a id="p10"></a>

### 10. "A net hanging from a post" becomes a post

Where: (`things/maker.py`): the last shape in a sentence was taken for the thing, also behind "near", "beside" or "hanging from". Test: `test_where_a_thing_is_does_not_make_it_another_one`.

<a id="p11"></a>

### 11. "No pews is there" in a chapel full of them

Where: (`furniture.py`): when one file stands for two names, each of them has to be in `ALIKE` both ways. Test: `test_the_pews_of_a_chapel_are_its_benches`.

<a id="p12"></a>

### 12. A trial says a dog is missing, and there he lies

Where: (`trials.py`): a check read only names, and he was called Barnaby. Another one was content though nobody could walk to two people. A check looks at what a player would see. "In the snow" was right for flakes over green grass. Test: `test_a_dog_with_a_name_is_a_dog`.

<a id="p13"></a>

### 13. One popup is answered 55 times, for the same call is made 55 times

Where: (`agent.py`): the program followed "goes on with step 1" for ever, answers were compared letter by letter though they count the times before, and a model that was refused could ask on and on. The same call with the same answer gets no third try, whoever makes it, numbers aside; after two refusals the program ends the wish and says what stood in the way. Tests: `test_the_same_failure_gets_no_third_try`, `test_a_step_that_stops_the_same_way_twice_ends_there`.

<a id="p14"></a>

### 14. After the check the model does what an answer told it, and it is not run

Where: (`agent.py`): one call was "enough", so nobody got a line to say. A call that an answer wrote out is run once. Test: `test_a_call_that_an_answer_wrote_out_is_never_too_much`.

<a id="p15"></a>

### 15. "A dog next to the crate, a crate" places no dog, or puts him into the crate

Where: (`meant.py`, `jobs.py`): one call was worked off line by line, and what it had placed was known by its spot only. What others stand beside comes first now. Tests: `test_what_others_stand_beside_comes_first`, `test_what_can_be_placed_is_placed_and_the_rest_is_named`.

<a id="p16"></a>

### 16. A beggar calls where seagulls were wished for

Where: (`soundbook.py`, `ambience.py`): three sounds in one sentence were looked for as one, and "calling" was all that fitted. A list is several sounds, and a gull is a seagull. Test: `test_a_list_of_sounds_is_several_sounds`.

<a id="p17"></a>

### 17. Fishermen "on the quay" mend their nets in the middle of a street

Where: (`company.py`, `doing.py`): a quay is a tile and no thing, so nothing had that name. Such words mean the edge of the water, and who fishes works there. Test: `test_nets_are_mended_at_the_water`.

<a id="p18"></a>

### 18. "A crate that fell open, spilling old fish" becomes an old man

Where: (`aurora_mcp.py`): every line for make_person was taken for somebody. One about a thing is left out, and the answer names the call for it. Test: the calls beside "Who shall it be" in `test_harness.py`.

<a id="p19"></a>

### 19. "No room for: Boat", and three of them lie there

Where: (`plans.py`): one library found no room, the next one did. What was built in the end is not told as missing. Test: `test_what_was_built_was_understood`.

<a id="p20"></a>

### 20. "No free seat for Villager", in a snowy street

Where: (`company.py`): a trade that sits by habit was told as a wish that failed. Outdoors only a seat that was asked for is missing. Test: `test_villagers_outside_need_no_seat`.

<a id="p21"></a>

### 21. "The module start location is placed in an invalid location", and nothing is saved

Where: (`plans.py`): the middle of an area can be a wood, with the clearing beside it. The next spot counts where one can stand, and who names a bad spot is told a free one. Test: `test_players_never_begin_where_nobody_can_walk`.

<a id="p22"></a>

### 22. Players begin in the middle of a village, though its plan tells a way in

Where: (`rooms.py`, `plans.py`): only a way in with a door counted, and outdoors it is a room by itself. Test: `test_who_comes_to_a_village_begins_at_its_way_in`.

<a id="p23"></a>

### 23. Guards "at the gate" stand before the door of some house

Where: (`living.py`, `company.py`): every door was a gate. Outdoors a gate, an entrance or an exit is where players come in. Test: `test_the_gate_of_a_village_is_no_house_door`.

<a id="p24"></a>

### 24. Snow falls on green grass

Where: (`housing.py`): a small model names the tileset "Rural" for a cold world, and what was named used to count. What the user didn't name gives way to the climate of their world, and the answer says so. Test: `test_a_new_area_belongs_to_the_users_world`.

<a id="p25"></a>

### 25. "No well is there for Guard", beside the well

Where: (`living.py`, `jobs.py`): a well, an inn or a bridge outdoors can be a tile or cross the edges of tiles, and then no list of objects has it. Test: `test_a_well_in_the_ground_is_a_place_too`.

<a id="p26"></a>

### 26. "Not understood: a stream", and a bridge that leads nowhere

Where: (`rooms.py`, `hamlet.py`): only rivers, lakes and ponds were water, with one place on one side of it. Test: `test_a_stream_is_water_and_a_bridge_leads_to_its_other_side`.

<br>

<div align="center">

⬅️ [Pitfalls: People and their things](Pitfalls-People-and-their-things)  ·  🏠 [Home](Home)  ·  [Pitfalls: Local models and other clients](Pitfalls-Local-models-and-other-clients) ➡️

</div>
