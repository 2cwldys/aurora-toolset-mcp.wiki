<img src="images/header-Pitfalls-Models-from-Blender.svg" alt="Pitfalls: Models from Blender: 80 things that went wrong once, and what keeps them away" width="100%">

80 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. [The cloth of a robe hung on five bones, and the hips had no hold on it](#p1)
2. [An arch at the right side of a tower looked to the front and hung in the air](#p2)
3. [There is air between a bird and the stump it sits on, and a larger stump grows into it](#p3)
4. [A cart that lost a wheel stands on the tip of its shaft, and the rest of it is in the air](#p4)
5. [A statue hangs in the air, and so does the stump under it](#p5)
6. [A stone statue in a picture is all grain, and nobody sees its shape](#p6)
7. [An icon has specks of a dye that nobody wears](#p7)
8. [Stripes and zigzags on a twisted or round piece in a picture](#p8)
9. ["Make the dome rough by 2 cm" is refused: no material is known in it](#p9)
10. [Feet under a body go into the ground](#p10)
11. [Six lamp posts instead of one](#p11)
12. [Spikes in a row over an arch, or a gem on a round lid, hang in the air](#p12)
13. [A hollow vase is closed again when its top is cut off](#p13)
14. [Half a heart, and stars, crescents and crystals smaller than asked](#p14)
15. ["Add a thingy on top of the lid" adds a box called top](#p15)
16. [A twisted round pillar looks like a plain one](#p16)
17. ["Move the ball on top of the body" is advised again and again, and never helps](#p17)
18. [A piece that was bent far is black, and one looks into it](#p18)
19. [Of an X that is cut out only one line is there](#p19)
20. [A lattice hovers over an arched lid like a tray](#p20)
21. ["Cut off the top of everything" takes something off each piece](#p21)
22. [A model of the game turns inside out, or "it doesn't reach body", as soon as it is changed](#p22)
23. [Spikes on top of a throne float above its seat](#p23)
24. [A chest has two bodies in one another and a lattice of 2 m](#p24)
25. ["Black Iron Chest" goes on with the chest of last week](#p25)
26. [The 9B sculpts, says "looks good", asks for the name of the module, and nothing stands anywhere](#p26)
27. [A chest from the game was there to begin with, and a small model stacks two boxes instead](#p27)
28. ["On the lid" of a box without a lid, "small feet at the corners", "a lid on the body"](#p28)
29. ["block floats: move the block on top of the body"](#p29)
30. [A wolf without paws and a horse with hooves in the air](#p30)
31. [A dragon of the game lies on its belly with folded wings, and a bear shows its back](#p31)
32. [An oven becomes half as large because a chimney was put on it, and the lamp's crystal hangs inside its foot](#p32)
33. [All checks of a wish are green, and on the ground lies a plate of 2 x 2 m](#p33)
34. [A small model says begin="nothing" in three of five wishes, and gets a bare cylinder as a lamp post](#p34)
35. [22 of 22 checks are green, and the oven has no opening and the crystal lies at the foot of the lamp](#p35)
36. [A twisted pillar of the game looks crumpled](#p36)
37. [The tip of a lamp post of several pieces is somewhere at its foot](#p37)
38. ["Cut an arched opening at the front" is refused with "say which piece", and nothing after it is done](#p38)
39. [An arched opening in the oven of the game is a gap without walls, or no arch is seen](#p39)
40. ["add cracks to the body, stone" puts a block of stone on the feet of a statue](#p40)
41. [A statue that is made rough gets 7000 triangles](#p41)
42. ["tilt the chimney" tilts the whole oven](#p42)
43. ["tilt the chimney slightly to the right" is refused](#p43)
44. [A black iron chest is one black box without bands and lock](#p44)
45. [Red bricks are as red as a lipstick](#p45)
46. [Cracks in a pillar are bumps that nobody takes for cracks](#p46)
47. [A "Round Brick Oven" has the corners of the oven of the game](#p47)
48. [The crystal of a lamp stands half inside its lantern](#p48)
49. [A spear "in the right hand" floats beside the statue](#p49)
50. [The top of a chimney flickers in black triangles](#p50)
51. [One sentence that nobody understands, and four good ones after it are not done](#p51)
52. [All checks of a trial are green, and the owner would not put the thing into the module](#p52)
53. [A hole through the front of a chest of the game "doesn't reach body"](#p53)
54. [The inside of a crack has the color of the marble](#p54)
55. [A small model builds four pillars and a stone roof around an altar that was only to carry a crystal](#p55)
56. ["A red and white tent" is a red light on a stick, fifteen times as large](#p56)
57. [A bookshelf without books](#p57)
58. [All points for something that nobody would take](#p58)
59. [The same call thirteen times after NOT DONE](#p59)
60. [A cart loses its wheel, and pieces of its iron ring hang in the air](#p60)
61. ["Hangs 3.38 m above the ground: move it down", of a chandelier](#p61)
62. [A dragon on a fountain is a shield called Bulwark of the Great Dragon](#p62)
63. [A gold star is left out because it is "inside" of the banner](#p63)
64. [Six candles in a circle on a table are one candle at its edge](#p64)
65. ["The game has nothing that is called like chapel", and an altar was wanted](#p65)
66. [A small model says "from scratch" by itself, and a throne is a block of marble](#p66)
67. ["The rowboat is in the area now", and nothing is there](#p67)
68. [The top of a silver pedestal is half brass](#p68)
69. ["The game has no cup"](#p69)
70. [A tomb is a death knight, and a pile of gold is sand](#p70)
71. ["A sheriff's office with a desk" becomes a block with a flat top](#p71)
72. [Three of three points for sand with a helmet on it](#p72)
73. [It was sculpted and never stood anywhere](#p73)
74. [A lion lies on its side in a fountain](#p74)
75. ["a x2_easy_crate2": no shape is named in it](#p75)
76. [A twisted pillar has gaps under its top](#p76)
77. [A crown floats over a head](#p77)
78. [The altar of a chapel is a hand of stone](#p78)
79. [A broken boat only has cracks](#p79)
80. [The shafts of a wagon go through the ground when they are laid down](#p80)

<a id="p1"></a>

### 1. The cloth of a robe hung on five bones, and the hips had no hold on it

Where: (`modelbox.mesh`): a compiled model has room for four bones at each corner. `robes.py` took the four nearest of the legs and wrote the hips behind them, so just   their share was left out by the game, and what stays isn't a whole any more. Nothing here saw it: our own pictures use all five. Moonglow's check named it in a second. The engine keeps the `strongest()` four of whatever a library hands over, and shares the rest out.

<a id="p2"></a>

### 2. An arch at the right side of a tower looked to the front and hung in the air

Where: (`chisel.py`): what is made standing is made as seen from the front, and only flat shapes were turned to their side. An arch turns now, leans as   the wall does (`against()`), and stands on the ground if somebody can walk through it. In a sentence "on the left side of" means the wall, and "on the left of" the ground beside it.

<a id="p3"></a>

### 3. There is air between a bird and the stump it sits on, and a larger stump grows into it

Where: (`laid` and `size` in `libraries/sculpting/chisel.py`): what is put under everything reached only as high as the lowest spot of the rest, and that was the tip of the tail, which hangs behind the stump. `air` measures the gap where both are above each other, and the stump goes up by it. What it bears (`bears`) goes up and down with its top when it gets another size. Test: test_a_stump_touches_the_belly_and_a_larger_one_lifts_the_bird

<a id="p4"></a>

### 4. A cart that lost a wheel stands on the tip of its shaft, and the rest of it is in the air

Where: (`lose` in `libraries/sculpting/chisel.py`): it was turned by a fixed angle to one side and then set on its lowest point. `rest` looks for the pose in which it really lies: the side of its convex hull with the weight above it that is nearest to how it stood. Test: test_a_wheel_is_lost_with_its_iron_and_the_cart_leans

<a id="p5"></a>

### 5. A statue hangs in the air, and so does the stump under it

Where: (`mends` in `libraries/sculpting/studio.py`): the raven of the game flies 1.3 m high in its own file. What hangs there in the original was taken for right, as with a chandelier. A statue stands on the ground, and what was put under everything stands on it, too. The answer says by how much it was set down. The stump also was wider than the spread wings: `footing` measures the feet. Test: test_a_statue_of_what_flies_stands_on_the_ground, test_what_stands_under_a_bird_is_as_wide_as_its_feet_need

<a id="p6"></a>

### 6. A stone statue in a picture is all grain, and nobody sees its shape

Where: (`glb.py`): `draw` took single dots of a large picture for a small face. It takes a smaller copy of the picture there, as the game does; `test_a_grain_stays_a_grain_and_becomes_no_noise`.

<a id="p7"></a>

### 7. An icon has specks of a dye that nobody wears

Where: (`glb.py`): the numbers of the dyes were mixed like colors, and between 1 and 3 lies 2. `soft=False` mixes nothing; the kept result `together/tiefling_sorcerer` showed it.

<a id="p8"></a>

### 8. Stripes and zigzags on a twisted or round piece in a picture

Where: (`glb.py`): `draw` gives each face one light, but the game lets it run over the corners. Draw round shapes with `even=True`; `test_bending.py` looks at it.

<a id="p9"></a>

### 9. "Make the dome rough by 2 cm" is refused: no material is known in it

Where: (`libraries/sculpting/steps.py`): the pattern of the verb ended with the word "rough", so "by 2 cm" fell through to painting. `test_sculpting.py` says that sentence.

<a id="p10"></a>

### 10. Feet under a body go into the ground

Where: (`libraries/sculpting/chisel.py`): the body stood on 0, and what is put under it began below. What gets feet is lifted; `test_feet_lift_what_stands_on_them`.

<a id="p11"></a>

### 11. Six lamp posts instead of one

Where: (`libraries/sculpting/steps.py`): of a rod along spots, "6 cm thick" was read as six rods, for such a shape has no word before which the number stands. `test_a_piece_has_a_shape_a_size_a_place_and_a_material`.

<a id="p12"></a>

### 12. Spikes in a row over an arch, or a gem on a round lid, hang in the air

Where: (`libraries/sculpting/chisel.py`): they were put at the height of the box around the piece, not on its skin. They sink now until they touch, but not into what is hollow; `test_what_lies_on_a_round_thing_touches_it`.

<a id="p13"></a>

### 13. A hollow vase is closed again when its top is cut off

Where: (`libraries/sculpting/chisel.py`): filling the edge of a cut also fills the opening. Whole pieces are cut as solids; `test_what_is_cut_out_is_gone_and_leaves_no_hole_in_the_skin`.

<a id="p14"></a>

### 14. Half a heart, and stars, crescents and crystals smaller than asked

Where: (`libraries/sculpting/chisel.py`): an outline that doesn't reach all sides doesn't fill its size by itself. `test_each_shape_is_whole_and_as_large_as_asked` measures every shape in the real Blender.

<a id="p15"></a>

### 15. "Add a thingy on top of the lid" adds a box called top

Where: (`libraries/sculpting/steps.py`): the words of the place were searched for a shape, too. `test_it_goes_on_with_what_is_there_and_keeps_only_what_was_done`.

<a id="p16"></a>

### 16. A twisted round pillar looks like a plain one

Where: (`libraries/sculpting/chisel.py`): nobody sees a smooth cylinder turn. It gets four ribs, and the answer says so; `test_a_twist_is_seen_on_what_is_round_and_a_lamp_hangs_from_the_tip`.

<a id="p17"></a>

### 17. "Move the ball on top of the body" is advised again and again, and never helps

Where: (`libraries/sculpting/chisel.py`): the body was bent away from the middle of its box. The ball goes to its highest spot now, and "at the tip of" finds the end of a bent piece. The same test.

<a id="p18"></a>

### 18. A piece that was bent far is black, and one looks into it

Where: (`libraries/sculpting/chisel.py`): Blender guesses which side is outside. A solid with a negative volume is turned around. The same test.

<a id="p19"></a>

### 19. Of an X that is cut out only one line is there

Where: (`libraries/sculpting/chisel.py`): bars that cross are no single solid, and one lay a little lower. Each is cut by itself, all equally deep; `test_what_is_cut_out_is_gone_and_leaves_no_hole_in_the_skin`.

<a id="p20"></a>

### 20. A lattice hovers over an arched lid like a tray

Where: (`libraries/sculpting/chisel.py`): it was laid flat on the highest line. It follows the arch now, a little smaller so that it doesn't hang down the sides; `test_a_lattice_follows_an_arched_lid_and_a_flat_one_leaves_it_flat`.

<a id="p21"></a>

### 21. "Cut off the top of everything" takes something off each piece

Where: (`libraries/sculpting/chisel.py`): each was cut at its own top. It is one cut through all; `test_one_cut_goes_through_all_pieces`.

<a id="p22"></a>

### 22. A model of the game turns inside out, or "it doesn't reach body", as soon as it is changed

Where: (`libraries/sculpting/chisel.py`): the game's models are open where nobody looks, so Blender can't tell their outside and cuts nothing out of them. Their faces keep their sides, and what is cut is closed first. Look at a picture of a changed thing of the game after each new verb.

<a id="p23"></a>

### 23. Spikes on top of a throne float above its seat

Where: (`libraries/sculpting/chisel.py`): the middle of its box is not where its top is. What is put on top goes to the highest spot.

<a id="p24"></a>

### 24. A chest has two bodies in one another and a lattice of 2 m

Where: (`libraries/sculpting/studio.py`): a small model had the same wish as days before, built a body, and it came on top of the old sculpture. Steps that build a body which is there begin anew, `test_it_begins_with_the_nearest_thing_of_the_game`.

<a id="p25"></a>

### 25. "Black Iron Chest" goes on with the chest of last week

Where: (`libraries/sculpting/studio.py`): the same name goes on by design, and nobody was told. The answer says so first, with how to start anew.

<a id="p26"></a>

### 26. The 9B sculpts, says "looks good", asks for the name of the module, and nothing stands anywhere

Where: (`studio.py`): the answer said `area=...` and no more. `onward` names the very next calls, and that the user isn't asked. The name of the thing in `begin` counts as its name, `test_it_begins_with_the_nearest_thing_of_the_game`.

<a id="p27"></a>

### 27. A chest from the game was there to begin with, and a small model stacks two boxes instead

Where: (`libraries/sculpting/begun.py`): it builds a body in its first step, whatever the text of the tool says, and then the program left it alone. Now such a body becomes the nearest thing of the game in the size and material of the step, and only `begin="nothing"` or "from scratch" begins empty; `test_who_builds_a_body_gets_the_one_of_the_game`.

<a id="p28"></a>

### 28. "On the lid" of a box without a lid, "small feet at the corners", "a lid on the body"

Where: (`libraries/sculpting/steps.py`, `begun.py`, `chisel.py`): a lattice of 2 m lay on the ground, the feet were cubes of 0.5 m (and "all" was read out of "small"), and the lid was a cube, too. What belongs to a missing piece goes to the whole thing, and what nobody gave a size is made for the side it lies on; `test_what_has_no_size_or_no_place_of_its_own_gets_one_that_fits`, `test_additions_fit_what_they_are_put_on`.

<a id="p29"></a>

### 29. "block floats: move the block on top of the body"

Where: (`libraries/sculpting/studio.py`): in the game's own chest the iron bands touch nothing, and the advice would have spoiled it. Only what a step added or moved is asked about. What no step asked for is mended before it is shown: a piece hidden inside another, a thing that hangs after its feet were removed; `test_it_mends_by_itself_what_nobody_asked_for`, `test_what_hangs_in_the_original_is_no_fault`.

<a id="p30"></a>

### 30. A wolf without paws and a horse with hooves in the air

Where: (`modelbook.py`): what is too small to be told alone goes to the body, but went to a copy of its list and was lost. `test_small_pieces_go_to_the_body_and_not_away`.

<a id="p31"></a>

### 31. A dragon of the game lies on its belly with folded wings, and a bear shows its back

Where: (`modelbook.py`): so its file has it. Its bones are set to the movement in which it rests in the game, and it looks to the front as every other thing; `test_a_creature_stands_as_in_the_game`.

<a id="p32"></a>

### 32. An oven becomes half as large because a chimney was put on it, and the lamp's crystal hangs inside its foot

Where: (`libraries/sculpting/begun.py`): the size of the built body was compared by its whole height, and "the tip of the post" became a small piece of the original. Longest side against the same side, and a tip is that of all of it; `test_who_builds_a_body_gets_the_one_of_the_game`.

<a id="p33"></a>

### 33. All checks of a wish are green, and on the ground lies a plate of 2 x 2 m

Where: (`libraries/sculpting/studio.py`): they only read the words of the steps. The outline and size of what came out are compared with the game's own thing now, `test_a_slab_is_no_chest_whatever_its_steps_say`.

<a id="p34"></a>

### 34. A small model says begin="nothing" in three of five wishes, and gets a bare cylinder as a lamp post

Where: (`libraries/sculpting/begun.py`): the example in the tool's own text had it. "nothing" only forgets the sculpture of before now; to do without the game's thing takes "from scratch", which nobody says by chance. And what somebody chose as `begin` gets the material of its name, too: a "Black Iron Chest" stayed brown. `test_only_from_scratch_begins_empty`.

<a id="p35"></a>

### 35. 22 of 22 checks are green, and the oven has no opening and the crystal lies at the foot of the lamp

Where: (`libraries/sculpting/steps.py`, `studio.py`): "at the bottom front" was cut from below, and "the tip of the Black Iron Lamp Post" meant nothing, so the crystal stood on the ground. Both are understood, what stands inside the rest without a place goes on top, and the trials look where pieces are and of what: `test_the_trials_see_what_the_words_hide`, `test_the_whole_name_means_all_of_it`. Look at the pictures of a trial, never only at its points.

<a id="p36"></a>

### 36. A twisted pillar of the game looks crumpled

Where: (`libraries/sculpting/chisel.py`): its square foot and head were turned with it, and its shaft has only a few long triangles. Only the shaft between foot and head turns, with more corners and four ribs; `test_the_foot_of_a_pillar_stays_when_its_shaft_turns`.

<a id="p37"></a>

### 37. The tip of a lamp post of several pieces is somewhere at its foot

Where: (`libraries/sculpting/chisel.py`): each piece was looked at alone, so the longest one won. They are one way from the foot to the end now, `test_a_crystal_hangs_at_the_end_of_a_post_of_several_pieces`.

<a id="p38"></a>

### 38. "Cut an arched opening at the front" is refused with "say which piece", and nothing after it is done

Where: (`libraries/sculpting/chisel.py`): the original has several pieces, and the steps knew only of one body. It goes into the body, `test_an_opening_at_the_front_goes_into_the_body`. An oven that was built 2 m high was also compared with the original together with its chimney, and came out knee-high; `test_who_builds_a_body_gets_the_one_of_the_game`.

<a id="p39"></a>

### 39. An arched opening in the oven of the game is a gap without walls, or no arch is seen

Where: (`sculpting/chisel.py`, `front_of`): it was measured by the whole oven, but its front is narrower, and it has a square opening already. Now what one sees from that side counts, an arch goes round the opening that is there, and one with measures larger than that front is made to fit and says so (`test_the_mouth_of_an_oven_fits_its_front`, `test_an_arch_goes_round_an_opening_that_is_there`).

<a id="p40"></a>

### 40. "add cracks to the body, stone" puts a block of stone on the feet of a statue

Where: (`sculpting/steps.py`): "body" is also a word for a box, and it was read as the thing to add. What stands behind "to the" is a place. Cracks make the surface uneven, moss, rust and snow change the material (`test_a_piece_is_cut_bent_and_painted`, `test_cracks_make_the_skin_uneven_and_add_no_piece`).

<a id="p41"></a>

### 41. A statue that is made rough gets 7000 triangles

Where: (`sculpting/chisel.py`, `rough`): each of its twenty pieces was divided as finely as a single thing. They share the room now.

<a id="p42"></a>

### 42. "tilt the chimney" tilts the whole oven

Where: (`sculpting/begun.py`): the oven of the game has its own chimney, so the new one was left out, and its name then stood for everything. It stands for that piece of the original now.

<a id="p43"></a>

### 43. "tilt the chimney slightly to the right" is refused

Where: (`sculpting/steps.py`): only a number of degrees was understood. "Slightly" is 8 degrees (`test_a_piece_is_cut_bent_and_painted`).

<a id="p44"></a>

### 44. A black iron chest is one black box without bands and lock

Where: (`sculpting/dress.py`): the new material went onto everything. What the original is made of is told apart now by where each triangle lies on the game's pictures, a material goes to the most of it, and what the makers painted (joints, rivets) stays under it. A picture that holds several materials side by side needs a row in `SIDE_BY_SIDE` (`test_a_chest_is_wood_with_bands_and_a_lock`).

<a id="p45"></a>

### 45. Red bricks are as red as a lipstick

Where: (`sculpting/dress.py`, `natural`): a named color was taken as it is. Stone, bricks, wood and metal stay within what the game's own pictures of them have; "bright" is the way out (`test_colors_are_those_of_such_things_in_the_game`).

<a id="p46"></a>

### 46. Cracks in a pillar are bumps that nobody takes for cracks

Where: (`sculpting/chisel.py`, `crack`): "crack" only made the surface uneven. Now it is a narrow jagged groove that is dark inside, where the piece really is wide enough, and one of a few triangles is not counted (`test_cracks_are_dark_grooves_and_add_no_piece`).

<a id="p47"></a>

### 47. A "Round Brick Oven" has the corners of the oven of the game

Where: (`sculpting/begun.py`, `shaped`): the word stood only in the name, and no step made it round. Round, twisted, leaning, cracked in a name are steps now, and each is measured on the mesh afterwards (`test_the_shape_in_the_name_is_a_step`, `test_round_is_round_and_what_changes_nothing_is_said`).

<a id="p48"></a>

### 48. The crystal of a lamp stands half inside its lantern

Where: (`sculpting/chisel.py`, `below_the_end`): it was hung on the middle of the end. It hangs under what is there now, and what is mostly inside of the rest is told as LOOK (`test_what_hangs_from_a_lantern_hangs_below_it`).

<a id="p49"></a>

### 49. A spear "in the right hand" floats beside the statue

Where: (`sculpting/chisel.py`, `hand_of`): it was read as the right side of the picture, and a statue of one piece has no hand by name. The hand is found by its place now, and a figure's right is the left of the picture (`test_a_figure_without_hands_holds_things_where_its_hands_are`).

<a id="p50"></a>

### 50. The top of a chimney flickers in black triangles

Where: (`sculpting/chisel.py`, `closed`): a black square that is painted there was taken for a hole and filled a second time (`test_what_is_flat_is_not_filled_a_second_time`).

<a id="p51"></a>

### 51. One sentence that nobody understands, and four good ones after it are not done

Where: (`sculpting/studio.py`): the first bad one stopped all. It is named NOT DONE now, and the others are done; only a step that failed on the mesh itself still stops what builds on it.

<a id="p52"></a>

### 52. All checks of a trial are green, and the owner would not put the thing into the module

Where: (`sculpting/library.py`): they looked for words in the steps. They look at the finished mesh now: no fault left, several materials, really twisted, really round (`test_the_trials_see_what_the_words_hide`).

<a id="p53"></a>

### 53. A hole through the front of a chest of the game "doesn't reach body"

Where: (`sculpting/chisel.py`, `closed`): the rim on top of the body has a notch for the lock, so Blender didn't close it, and out of what is open nothing is cut. Such a rim gets a fan around its middle (`test_what_is_flat_is_not_filled_a_second_time`).

<a id="p54"></a>

### 54. The inside of a crack has the color of the marble

Where: (`sculpting/chisel.py`, `cut_by`): Blender gives the walls of a cut the first material of the piece by number. It takes the one of the tool now (`test_cracks_are_dark_grooves_and_add_no_piece`).

<a id="p55"></a>

### 55. A small model builds four pillars and a stone roof around an altar that was only to carry a crystal

Where: (`sculpting/wish.py`): it copied the examples of the tool's text and built anew what the original has. It hands over the user's own words as the name now, and the code makes the steps on the original, which stays whole (`test_a_wish_becomes_steps_and_what_has_no_place_is_named`).

<a id="p56"></a>

### 56. "A red and white tent" is a red light on a stick, fifteen times as large

Where: (`sculpting/wish.py`, `two_colors`): the name was cut off at "and", and only the color was left to look for. Two colors before a noun belong to it and become stripes now (`test_a_wish_is_told_from_a_name`).

<a id="p57"></a>

### 57. A bookshelf without books

Where: (`sculpting/dress.py`): the picture of the books was taken for the most of the shelf, and dark walnut was painted over it. Books keep their picture now, and the cloth of a bed is cloth and no stone (`test_books_and_blankets_are_told_from_the_wood`).

<a id="p58"></a>

### 58. All points for something that nobody would take

Where: (`sculpting/wish.py`, `unfit`): a ring on the head of a statue and a lattice behind a shelf were counted as work done. What has no word in the wish, and a word that nobody made or named, fail the trial now. The first ten of a small model are the cases (`test_the_first_ten_of_a_small_model_fail_the_strict_check`).

<a id="p59"></a>

### 59. The same call thirteen times after NOT DONE

Where: (`sculpting/studio.py`, `FAILED`): each time the same answer came back. The second time it says that it fails again and what to do instead, and a wish that is made already is not made again (`test_the_same_call_is_not_done_twice`).

<a id="p60"></a>

### 60. A cart loses its wheel, and pieces of its iron ring hang in the air

Where: (`sculpting/chisel.py`, `lose`): the iron is a surface of its own a little farther out. All of that place goes, and the cart leans on what is left (`test_a_wheel_is_lost_with_its_iron_and_the_cart_leans`).

<a id="p61"></a>

### 61. "Hangs 3.38 m above the ground: move it down", of a chandelier

Where: (`sculpting/studio.py`, `faults`): the original hangs there. Only what is lower or higher than the original is told now, and a size only if a step changed it (`test_what_the_original_has_is_no_fault`).

<a id="p62"></a>

### 62. A dragon on a fountain is a shield called Bulwark of the Great Dragon

Where: (`sculpting/wish.py`, `known`): any thing with that word in its name was taken. The word has to be what the thing is, and for an animal its statue is taken (`test_a_wish_becomes_steps_and_what_has_no_place_is_named`).

<a id="p63"></a>

### 63. A gold star is left out because it is "inside" of the banner

Where: (`sculpting/chisel.py`, `work`): whether something is inside was asked of a flat cloth, too, which has no inside. What is thinner than 6 cm is not asked any more.

<a id="p64"></a>

### 64. Six candles in a circle on a table are one candle at its edge

Where: (`sculpting/chisel.py`, `repeat`): the circle was as wide as the table, below each was nothing, and all went to the highest spot. On top of something the circle is as much smaller as they are wide (`test_a_roof_stands_over_a_well_and_candles_are_counted`).

<a id="p65"></a>

### 65. "The game has nothing that is called like chapel", and an altar was wanted

Where: (`sculpting/wish.py`, `thing_of`): a small model hands over the place with the thing, and then builds a chapel of boxes by itself. The place is taken off now and named in the answer (`test_the_place_is_no_part_of_the_thing`).

<a id="p66"></a>

### 66. A small model says "from scratch" by itself, and a throne is a block of marble

Where: (`sculpting/studio.py`, `done`): it copied the words of the tool's text in five of thirty wishes. The first call with a wish begins with the game's own thing all the same and says so; only the same call once more builds from nothing (`test_the_same_call_is_not_done_twice`).

<a id="p67"></a>

### 67. "The rowboat is in the area now", and nothing is there

Where: (`sculpting/studio.py`): the next call stood in the middle of a long answer. The answer ends with "IT IS NOT IN THE MODULE YET" and that call now.

<a id="p68"></a>

### 68. The top of a silver pedestal is half brass

Where: (`sculpting/dress.py`, `regions`): the two triangles of one flat side lay on two materials of the game's picture. The larger decides for both (`test_one_flat_side_is_of_one_material`).

<a id="p69"></a>

### 69. "The game has no cup"

Where: (`sculpting/wish.py`, `known`): it is called a goblet there, and the table for that was not asked. Gold bands go around a pillar and fittings to the corners of a bench, too, if the original has none of its own (`test_a_wish_becomes_steps_and_what_has_no_place_is_named`).

<a id="p70"></a>

### 70. A tomb is a death knight, and a pile of gold is sand

Where: (`sculpting/begun.py`, `nearest`): the original was chosen by a word that both names share. Now it has to be the same kind of thing (`such`), and if the game has none, it is built from plain shapes and the answer says so (`test_only_a_thing_of_the_same_role_is_an_original`, `test_what_the_game_has_nothing_like_is_built_from_plain_shapes`).

<a id="p71"></a>

### 71. "A sheriff's office with a desk" becomes a block with a flat top

Where: (`sculpting/wish.py`, `a_place`): office, salon and lab weren't in the list of places, so nothing was begun with. What the game has no such thing for is a place now if a real thing is in it (`test_a_place_is_told_without_a_list_of_places`).

<a id="p72"></a>

### 72. Three of three points for sand with a helmet on it

Where: (`sculpting/wish.py`, `points`): the check began with the steps. It begins with the wish now: each thing, its number, color and place is a point, and what the tool left out is a lost one (`test_the_points_begin_with_the_wish`).

<a id="p73"></a>

### 73. It was sculpted and never stood anywhere

Where: (`sculpting/studio.py`, `done`): four times of twenty the small model stopped after the picture. A wish that names its place is brought there by the same call, and is still shown first (`test_a_wish_with_its_place_is_brought_there_at_once`).

<a id="p74"></a>

### 74. A lion lies on its side in a fountain

Where: (`sculpting/steps.py`, `shaped`): what is long is laid on its flat side as a sword, and a lion with its tail is long. A statue or a creature stands as it is.

<a id="p75"></a>

### 75. "a x2_easy_crate2": no shape is named in it

Where: (`sculpting/steps.py`, `words_of`): the underlines of a blueprint became spaces. A blueprint keeps its name (`test_a_blueprint_is_read_whole_and_a_color_is_no_name`).

<a id="p76"></a>

### 76. A twisted pillar has gaps under its top

Where: (`sculpting/chisel.py`, `twist`): the shaft had turned its head by 120 degrees, and the slab on it is another piece. A square head comes round by quarter turns only.

<a id="p77"></a>

### 77. A crown floats over a head

Where: (`sculpting/chisel.py`, `placed`): it was put on the highest point. It fits itself around what is narrower than it is (`test_a_crown_sits_around_a_head_and_lies_on_a_lid`).

<a id="p78"></a>

### 78. The altar of a chapel is a hand of stone

Where: (`sculpting/begun.py`, `ODD`): several things of the game are called altar or door, and the first one was taken. The odd ones come last unless the wish has their word.

<a id="p79"></a>

### 79. A broken boat only has cracks

Where: (`sculpting/chisel.py`, `breaks`): thin boards have no room for a groove. They get a jagged hole, and the walls behind it a back (`test_a_broken_crate_has_a_hole_with_walls_behind_it`).

<a id="p80"></a>

### 80. The shafts of a wagon go through the ground when they are laid down

Where: (`chisel.py`): each piece turned about its middle. What stands upright now tilts on its foot, `test_what_stands_upright_tilts_on_its_foot`.

<br>

<div align="center">

⬅️ [Pitfalls: Models and pictures](Pitfalls-Models-and-pictures)  ·  🏠 [Home](Home)  ·  [Pitfalls: The user's words](Pitfalls-The-user-s-words) ➡️

</div>
