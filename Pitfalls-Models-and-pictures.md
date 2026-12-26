<img src="images/header-Pitfalls-Models-and-pictures.svg" alt="Pitfalls: Models and pictures: 26 things that went wrong once, and what keeps them away" width="100%">

26 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. [TypeError: can only concatenate str after a monster was written into the hak](#p1)
2. [Torn black clouds came out violet](#p2)
3. [A painted night sky had stripes of brown, green and blue](#p3)
4. [A painting full of colors that nobody painted](#p4)
5. [A model is white when it is read again](#p5)
6. [A face stands on its head](#p6)
7. [Clothes stay where they were when somebody moves](#p7)
8. [Shoulders of an own model are as large as a door, or as small as a coin](#p8)
9. [A sword from Blender is 3 m long](#p9)
10. [A part of a body is silver in the toolset](#p10)
11. [The golden head of a staff stays gray, though the answer says golden](#p11)
12. [A tag on the phone is on the thing beside the one that was touched](#p12)
13. [A quick finger's tap is lost](#p13)
14. [The page for the phone reads its grid wrongly](#p14)
15. [A hall is as small as a stamp in its picture](#p15)
16. [The picture of new people shows their clothes](#p16)
17. [A walk goes along a bare wall](#p17)
18. [Numbers cover the picture on the phone](#p18)
19. [An inside on the phone is a black hole](#p19)
20. [The same preview stands there twice](#p20)
21. [An empty gray box in the list on the phone](#p21)
22. [Tags that were set elsewhere vanish](#p22)
23. ["There is no building in the file: every object is called place_, door ..." though only the name of the model was wrong](#p23)
24. [People in own armor take long in fast mode, and part of it goes into pictures that nobody gets](#p24)
25. [A suit of armor takes long, though its pictures are small](#p25)
26. [The first picture of a room shows an empty corner, and the page says that all its people are seen](#p26)

<a id="p1"></a>

### 1. `TypeError: can only concatenate str` after a monster was written into the hak

Where: (`into_hak` in `aurora_mcp.py`): in fast mode, with no module open, it gave a text instead of a list, and the tool added its film to it. For whoever hands it a model it is a list in any case now, and a text for all others. Test: `test_fast_and_with_no_module_open_it_answers_too`.

<a id="p2"></a>

### 2. Torn black clouds came out violet

Where: (`libraries/skies/brush.py`): a color that is nearly black still has a hue, and the sky took over that hue. Whatever is darker than an eighth counts as black now. Test: test_what_is_black_stays_black

<a id="p3"></a>

### 3. A painted night sky had stripes of brown, green and blue

Where: (`softly.py`): the .dds of the game rounds the colors of every 4 x 4 dots to 32 steps of red and blue. A dark sky has only some twenty of them from top to bottom. `gamepictures.dds(soft=True)` mixes two colors in each such piece, so that they are right together. Only for pictures whose colors change slowly. Test: test_a_dark_sky_gets_no_stripes

<a id="p4"></a>

### 4. A painting full of colors that nobody painted

Where: (`libraries/loading/strips.py`): a filter that gives each spot the value that most around it have does so for red, green and blue apart, and mixes them anew. So it goes over the numbers of a palette: there each number is one paint.

<a id="p5"></a>

### 5. A model is white when it is read again

Where: (`glb.py`): its pictures lie beside it and aren't found from another folder. Take the model and `stage.Pictures`.

<a id="p6"></a>

### 6. A face stands on its head

Where: (`easel.py`): one reader counts a picture from above, the other from below. In a `Surface` that is settled.

<a id="p7"></a>

### 7. Clothes stay where they were when somebody moves

Where: (`easel.py`): what hangs on bones moves by how far each bone went from where it stood when the model was made, not from where it stands in the pose.

<a id="p8"></a>

### 8. Shoulders of an own model are as large as a door, or as small as a coin

Where: (`modelbox.py`, `modelbook.py`): the model wasn't built at the figure's scale. `make_armor` asks when a piece is far off what the game has, `test_a_shoulder_as_large_as_a_door_is_asked_about`.

<a id="p9"></a>

### 9. A sword from Blender is 3 m long

Where: (`modelbox.py`): nothing had said how long the game's are, 1.1 m for a longsword. `make_item` asks, `test_a_sword_as_long_as_a_house_is_asked_about`.

<a id="p10"></a>

### 10. A part of a body is silver in the toolset

Where: (`modelbox.py`): its picture has another name than its model. See the guide.

<a id="p11"></a>

### 11. The golden head of a staff stays gray, though the answer says golden

Where: (`smithy.py`): the color went to the material "main", and the head of many a staff and club is only fittings. Whatever is there takes the color; `test_the_head_of_a_staff_looks_as_it_was_said`.

<a id="p12"></a>

### 12. A tag on the phone is on the thing beside the one that was touched

Where: (`scan.js`, `album.js`): the page knows only a grid, a cell of it is as wide as a fingertip. The exact look later keeps to the name that the page has said, if that thing or piece is right beside the point (`Album.touched`). Else the user reads "left thigh" and the agent hears "pelvis".

<a id="p13"></a>

### 13. A quick finger's tap is lost

Where: (`phone/index.html`): a browser sends no click for a tap that comes right after a swipe. The page takes the finger's `pointerup`, and swallows the click that may follow it, for that would go to the new tag. A test that waits a fixed time after a tap is right only on a fast computer: wait for what it should bring.

<a id="p14"></a>

### 14. The page for the phone reads its grid wrongly

Where: (`scan.js`, `phone/index.html`): one packs, the other unpacks. Change both. `phone_taps.mjs` runs the very lines of `scan.js` in its test.

<a id="p15"></a>

### 15. A hall is as small as a stamp in its picture

Where: (`inside.js`, `World.into`): all rooms from above, with black around them, show nobody's face. The first picture of an area inside is a look into the room that matters (`scenes.main_room`), at eye height, toward its people, a throne or an altar, and no wall in between. "From above" comes after it.

<a id="p16"></a>

### 16. The picture of new people shows their clothes

Where: (`tryout.worth_a_look`): files come in the order of the alphabet, so five gowns stood before the six who wear them. People first, all that fit, and clothes alone only when nobody made in the same wish wears them.

<a id="p17"></a>

### 17. A walk goes along a bare wall

Where: (`viewpoint.tour`, `phone.way_through`): the farthest spot of an area is a corner. The walk begins at the door of the room that matters, goes to its people and ends before its heart, and looks at them on the way, but never through a wall.

<a id="p18"></a>

### 18. Numbers cover the picture on the phone

Where: (`phone/index.html`, `Album.seen`): 16 circles lay over a hall, most of them on one another. They begin switched off, those that would touch give way to what is nearer to the eye, and what is behind a wall has none. The user's own tags always show.

<a id="p19"></a>

### 19. An inside on the phone is a black hole

Where: (`Album.lent`, `World.softly`, `World.opened`): candles are too dark for daylight, pure black looks broken, and the black tops of walls and arches lie across the rooms from above. The album lifts the light up to what it measured, puts a dark tone of that light behind it, and cuts off what is higher than a door. The area itself stays as it is.

<a id="p20"></a>

### 20. The same preview stands there twice

Where: (`Phone.write`): an earlier step of a wish is no other plan. Only the newest of one number and one name stays, but tags that were set on the earlier one are still read (`older`).

<a id="p21"></a>

### 21. An empty gray box in the list on the phone

Where: (`Phone.with_photos`): nobody takes a small picture of what is only planned. The photo of its preview does it.

<a id="p22"></a>

### 22. Tags that were set elsewhere vanish

Where: (`page.js`): an open page and the hidden one keep their own list, and write it over the file. The hidden one reads the file anew before each picture, the open one is told `tags`.

<a id="p23"></a>

### 23. "There is no building in the file: every object is called place_, door ..." though only the name of the model was wrong

Where: (`hardplaces.py`): `modelbox.of_game` has an empty list for a name that the game does not know, and the next check was meant for a .glb with nothing but helps in it. Whoever asks it for a name that somebody typed raises `modelbox.not_there(name)`, which names similar ones (test_a_building_is_set_into_a_cliff).

<a id="p24"></a>

### 24. People in own armor take long in fast mode, and part of it goes into pictures that nobody gets

Where: (`aurora_mcp.py`): each piece was drawn from both sides before he wore it, and only he himself is shown. Whoever lends `made_for` to a library says whether anybody sees a picture (`tools.pictures`). `test_no_picture_is_drawn_that_nobody_sees`.

<a id="p25"></a>

### 25. A suit of armor takes long, though its pictures are small

Where: (`relief.py`, `glb.py`): for each rivet the whole page was blurred, and each dot of a face was reckoned with sums that are the same for its whole row. Measure with cProfile before you look for it. Both must stay the same to the dot: `test_a_blur_is_worked_out_only_where_something_is`, `test_each_dot_is_what_the_plain_sums_say`.

<a id="p26"></a>

### 26. The first picture of a room shows an empty corner, and the page says that all its people are seen

Where: (`test_smallgame.tileset`): the page asks from somebody to the eye whether a wall is between them, for a wall of the game is only seen from its room. The walls of our made-up keep faced the rock, so it looked through them: `test_each_tile_is_seen_and_walked_on`.

<br>

<div align="center">

⬅️ [Pitfalls: On paper, kept results and tests](Pitfalls-On-paper-kept-results-and-tests)  ·  🏠 [Home](Home)  ·  [Pitfalls: Models from Blender](Pitfalls-Models-from-Blender) ➡️

</div>
