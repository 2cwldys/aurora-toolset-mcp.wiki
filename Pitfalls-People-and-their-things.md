<img src="images/header-Pitfalls-People-and-their-things.svg" alt="Pitfalls: People and their things: 72 things that went wrong once, and what keeps them away" width="100%">

72 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. [A new field of a voice would have renamed every line that users have in their haks](#p1)
2. [The second one with "white gloves" has brown hands](#p2)
3. [edit_blueprint puts boots on somebody, and nobody sees them](#p3)
4. [Somebody gets another shirt, and nobody sees their own boots any more](#p4)
5. ["Two daggers" are those that a henchman of the game wants back](#p5)
6. ["Black instead" for the boots of one changes the armor of two](#p6)
7. ["White gloves" are not used, or worn and nobody sees them](#p7)
8. ["A man in the spikyguard armor" wears the plate of the game](#p8)
9. [A chief of level 8 was measured as a commoner](#p9)
10. ["Two sweep the floor and two bow" left two servants idle](#p10)
11. ["The guards salute whoever comes in" saluted nobody](#p11)
12. ["When somebody comes near, and two children play beside her" lost the children](#p12)
13. ["A guard follows the king and the queen" made one more queen](#p13)
14. ["The guards salute the king. A cook works in the kitchen." had the cook salute](#p14)
15. [Two methods with one name in a class](#p15)
16. ["There and back" is one way](#p16)
17. [No seat isn't always a mistake](#p17)
18. [A crowd that isn't called by a trade stands in rows](#p18)
19. ["Two nobles talk beside the throne" sat on a bench at the other wall](#p19)
20. ["Two guards stand behind the king" stood at the door](#p20)
21. [A merchant stood in the kitchen, because a cook was in the same sentence](#p21)
22. ["Two servants bow to the king" stood there, and "bow" was not used](#p22)
23. [The king's guards stood before his table with their backs to the guests](#p23)
24. ["Not used: noble's", and nobody had said that](#p24)
25. [An item called "in Dark Red Cloak"](#p25)
26. [A woman in a vest over a shirt wore a dress, and a cook had no apron](#p26)
27. [The eighth villager changed clothes between the picture and the yes](#p27)
28. ["NOT as said: no seat is free for the queen", though nobody said that she sits](#p28)
29. [A merchant's daughter stood in another room, all alone](#p29)
30. [All of a crowd have one portrait](#p30)
31. [All dwarf women have a beard, and an old dwarf has none](#p31)
32. [An old woman gets a young head as soon as all get dark red coats](#p32)
33. ["A woman in a brown coat over a white shirt" wears a robe, with "coat" and "over" left over](#p33)
34. ["A long green coat" has bare legs under it, and hundreds of new models lie in the hak](#p34)
35. ["A beggar in rags" ends in "A miscsmall can't be worn there"](#p35)
36. [A man stands there in the robe of a woman](#p36)
37. ["KeyError: 'Half-Elf'" for "a half-elf woman in a green coat"](#p37)
38. [Twelve villagers are twelve times the same man with bare legs](#p38)
39. [A whole crowd has one face, and its women stand there without a head](#p39)
40. ["Cook Marta" and "Old Marta: an innkeeper" are men, "Captain Elsbeth" is an Elsbeth Captain, and a captain without a name a Stranger](#p40)
41. ["KeyError: ''" or "StopIteration" for every person in a module with tables of its own](#p41)
42. ["Fifteen soldiers" became a single one](#p42)
43. [Who sleeps in one room and works in another only sleeps](#p43)
44. ["Four cooks in the kitchen" are one person called Four, who cooks](#p44)
45. [A kobold with a torch can't be made](#p45)
46. [A patrol from one room to another goes around in one of them](#p46)
47. [A village has two wells](#p47)
48. ["If somebody draws a weapon, the guards say 'Put that away!'" made two more guards](#p48)
49. ["The guard greets dwarves with 'Well met!'" asked for two dwarves and a well](#p49)
50. ["The guards attack anyone who draws a weapon" had them attack everybody](#p50)
51. ["The shop is open from eight to six" gave six people a shop](#p51)
52. ["The guards no longer greet dwarves" was answered with "no reactions any more", though they had others](#p52)
53. ["Sleeps at night and works at the field from 6 to 18" never slept](#p53)
54. [A village square is three tiles wide](#p54)
55. ["A smithy" isn't understood outdoors, and a market gets bookcases on the grass](#p55)
56. ["A beggar at the inn" stands in the middle of the village](#p56)
57. [Children who play sound like a lute](#p57)
58. ["In room 2" is another room than the one the answer called room 2](#p58)
59. [Nobody counts as of the same kind although only the head differs](#p59)
60. [Two guards of the same level and values have different feats, or a guard of level 3 epic ones](#p60)
61. [Two guards walk to one post, and a door stands without one](#p61)
62. [Four guards are four times the same man](#p62)
63. [Rooms of a new tileset have walls of 6 m, or 90 triangles a tile where the game has 200](#p63)
64. [A new monster wasn't made because nobody had said what it moves like](#p64)
65. [Who shall be naked wears the outfit of a commoner](#p65)
66. [The door of a small bedroom is locked](#p66)
67. [Somebody who "sweeps between the table and the fireplace" stands at a wall, and no word tells it](#p67)
68. [A queen sits on a bench at the wall, 12 m away from her king](#p68)
69. [A second copy of somebody with a name walks to the post of the first](#p69)
70. [A cloak or a suit that gets another color has lost its magic, its price and its tag](#p70)
71. ["A king in royal robes" wears the robe of a conjurer, though his own one was made](#p71)
72. ["Dark red" for a cloak with a name is refused, or the cloak has lost its hood and its trim](#p72)

<a id="p1"></a>

### 1. A new field of a voice would have renamed every line that users have in their haks

Where: (`libraries/speech/casting.py`): the name of a sound is made from all that makes it sound as it does, and so from every field of the voice. What was spoken before would count as new. `who` and `born` follow from the same words as the others, so they are left out of it. Test: `test_what_was_spoken_before_keeps_its_name`.

<a id="p2"></a>

### 2. The second one with "white gloves" has brown hands

Where: (`equipment/outfits.py`, `equipment/dressing.py`): the palette had "White Gloves" since the first one, so the words were taken for that name, and a thing with a name is left to the wardrobe, which only puts it on. Small things that were made here are no names for a sentence any more (`rows_of`), and one that the user gave a name, "the Boots of the Night", goes by its file name (`by_code`): whoever gets it, by sentence or by `wears=[...]`, has it on the clothes as well (`once_more`), and a later change of it reaches the clothes of all who wear it (`worn_with`). Tests: `test_everybody_with_white_gloves_shows_them`, `test_boots_that_were_made_alone_are_seen_on_whoever_gets_them`. Whoever stands in an area has the things themselves in the file and not only their names, so there it is `TemplateResRef` that names the clothes (`code_of`).

<a id="p3"></a>

### 3. `edit_blueprint` puts boots on somebody, and nobody sees them

Where: (`armed` in `aurora_mcp.py`): what a library does for whoever gets something by a sentence, `shelf.Giver.before`, was asked by `make_person` alone, so clothes got the feet of such boots there and nowhere else. `edit_blueprint`, `set_properties` and their previews ask it, too: `test_a_library_sees_what_somebody_gets_by_its_name`.

<a id="p4"></a>

### 4. Somebody gets another shirt, and nobody sees their own boots any more

Where: (`equipment/dressing.py`): the boots were still worn, but the game shows them only as the feet of what is on the body, and the new shirt has feet of its own. New clothes get the pieces for the boots, gloves and belt that are kept, and no model is made again: `once_more`, `test_another_shirt_keeps_the_boots`.

<a id="p5"></a>

### 5. "Two daggers" are those that a henchman of the game wants back

Where: (`wardrobe.py`): the palette of the game has two things with the name "Dagger", and the first one lies under "Plot Item", so nobody can sell it. What such a henchman looks for (`nw_hen_...`) is only taken if nothing else has that name: `wardrobe.found`, `test_a_dagger_is_no_henchmans`.

<a id="p6"></a>

### 6. "Black instead" for the boots of one changes the armor of two

Where: (`equipment/outfits.py`): both had "Boots with Spurs", and a name that means several things was taken for the name of a whole set. A thing gets the name of its wearer in front now if that name is there already, and several of one name are changed one by one: `test_the_boots_of_two_are_told_apart`.

<a id="p7"></a>

### 7. "White gloves" are not used, or worn and nobody sees them

Where: (`equipment/dressing.py`): the game shows boots, gloves, bracers and a belt only as pieces of what somebody wears on the body, and that kept its own hands. The pieces of the game that show such a thing are put into those clothes now, only they in that color, and it needs no model: `in_its_color`, `test_white_gloves_are_seen_without_a_new_model`.

<a id="p8"></a>

### 8. "A man in the spikyguard armor" wears the plate of the game

Where: (`equipment/dressing.py`): the armor is called "Spikyguard", and nothing is called "spikyguard armor", so the words went on to those who know the armor of the game. A word behind the name of a thing of this module that only says what kind of thing it is counts as part of its name now: `by_name`, `test_an_armor_is_worn_by_its_name`.

<a id="p9"></a>

### 9. A chief of level 8 was measured as a commoner

Where: (`yardstick.py` of levels): the challenge of a creature is worked out by the toolset when it is saved there. Whoever was just made, or was made without the toolset, still has the 0.25 of the blueprint they were copied from. So fights with them counted as easy. `ratings.py` works it out as the toolset does, by BioWare's own description of the file, and whoever comes out more than two steps harder than their file says counts like that (`yardstick.challenge`): of the 647 creatures of the game that is a single one. Tests: `test_whom_nobody_has_saved_in_the_toolset_yet_counts_with_their_levels`, `test_how_hard_somebody_is`.

<a id="p10"></a>

### 10. "Two sweep the floor and two bow" left two servants idle

Where: (`groups.py`): only "the others" were the rest of a group. A second number is one more part of it now.

<a id="p11"></a>

### 11. "The guards salute whoever comes in" saluted nobody

Where: (`reacting.py`): the script waited for somebody by the name of Come.

<a id="p12"></a>

### 12. "When somebody comes near, and two children play beside her" lost the children

Where: (`reacting.py`): what isn't understood behind a "when" went to the end of the sentence. It ends before the next person now.

<a id="p13"></a>

### 13. "A guard follows the king and the queen" made one more queen

Where: (`reacting.py`): only the first one was taken as whom, and "and the queen" was left over as somebody new. The same with "bows to the king and queen".

<a id="p14"></a>

### 14. "The guards salute the king. A cook works in the kitchen." had the cook salute

Where: (`reacting.py`): the words of a reaction became signs at the end of the text, before anybody told its people apart. Each half was tested alone, and both were right. A sign stays where its words stood now, behind a verb for whoever looks for one, and a test reads who has it.

<a id="p15"></a>

### 15. Two methods with one name in a class

Where: (`libraries/people/groups.py`): the second replaced the first without a word, and "is it a woman?" could no longer be answered with "nobody said". One that has three answers has a name of its own.

<a id="p16"></a>

### 16. "There and back" is one way

Where: (`libraries/life/doing.py`): behind "walks from the quay to the inn" the words "and back" were told as not used, though every patrol comes back.

<a id="p17"></a>

### 17. No seat isn't always a mistake

Where: (`libraries/life/living.py`): a beggar in the street stood up because no chair was there. Who begs, plays or is a prisoner sits on the ground, and outside everybody does who is no lord. At a table nobody does.

<a id="p18"></a>

### 18. A crowd that isn't called by a trade stands in rows

Where: (`libraries/life/doing.py`): "twelve people live there" stood in three straight lines, because nobody knew what "people" do. Words for anybody at all (people, folk, onlookers, neighbors) count as guests and mingle.

<a id="p19"></a>

### 19. "Two nobles talk beside the throne" sat on a bench at the other wall

Where: (`libraries/life/living.py`): nobles sit as a rule, and a throne is a seat, so the nearest free seat was looked for. Beside, before and behind a throne people stand.

<a id="p20"></a>

### 20. "Two guards stand behind the king" stood at the door

Where: (`libraries/life/company.py`): the king of the same text wasn't placed yet when their turn came. Who stands before, behind or beside somebody waits for that one now, also over several steps.

<a id="p21"></a>

### 21. A merchant stood in the kitchen, because a cook was in the same sentence

Where: (`libraries/life/living.py`): the room for all who have no place of their own is the one that suits most of them, and the cook's stove counted, too, though the kitchen was said for the cook alone. Only those without a room count now.

<a id="p22"></a>

### 22. "Two servants bow to the king" stood there, and "bow" was not used

Where: (`libraries/life/doing.py`): the script has had the movement for long, but only for a line such as "*bows*". `GESTURES` turns the words into that line: bow, curtsy, salute, wave, greet, yawn, cough, whistle.

<a id="p23"></a>

### 23. The king's guards stood before his table with their backs to the guests

Where: (`libraries/life/company.py`): chairs took the places at both sides of the throne, and the next free spot was in front. They stand behind the chairs now. Two thrones count as one thing, or one guard stands between king and queen.

<a id="p24"></a>

### 24. "Not used: noble's", and nobody had said that

Where: (`libraries/people/people.py`): it was a word of the outfit that the library had chosen itself, in a game whose palette has no such tunic. Only words of the user belong there.

<a id="p25"></a>

### 25. An item called "in Dark Red Cloak"

Where: (`libraries/people/people.py`): the words that join clothes to somebody were only looked for behind a space, and a line about somebody who is there begins with them: "king: in a dark red cloak".

<a id="p26"></a>

### 26. A woman in a vest over a shirt wore a dress, and a cook had no apron

Where: (`libraries/people/people.py`): all her clothes in words became a dress. Only a tunic does now, and a vest, a shirt, a coat, an apron or trousers stay what they are.

<a id="p27"></a>

### 27. The eighth villager changed clothes between the picture and the yes

Where: (`shelf.py`): `face_given` took the first number whose looks fit, and "a woman" fits many. Of several that fit it takes the one that says most.

<a id="p28"></a>

### 28. "NOT as said: no seat is free for the queen", though nobody said that she sits

Where: (`libraries/life/company.py`): what somebody does by habit was told like a wish. A small model then tries to mend what is fine. `note(..., said=False)` for all that nobody asked for.

<a id="p29"></a>

### 29. A merchant's daughter stood in another room, all alone

Where: (`libraries/people/groups.py`, `whereto.py`): each of a line got the best free place for itself. Who belongs to somebody stays beside them now, if no place and no deed was said: family, animals, a squire. Servants and guards keep places of their own.

<a id="p30"></a>

### 30. All of a crowd have one portrait

Where: (`portraits/sitting.py`): each wears the item of the first one in colors of their own, and only its name was compared. `test_the_same_clothes_in_other_colors_are_another_look`.

<a id="p31"></a>

### 31. All dwarf women have a beard, and an old dwarf has none

Where: (`people.py`): `a | b - c` takes `c` only from `b`, so her wish kept the beard of her husband. And a wish that no head fulfils was dropped as a whole, now only the part that none has. `test_dwarves_keep_their_beards_and_their_women_have_none`.

<a id="p32"></a>

### 32. An old woman gets a young head as soon as all get dark red coats

Where: (`people.py`): "dark" is a kind of face, too, and "long" one of hair. `looks_said` takes only words that speak of heads: `test_only_words_about_heads_choose_a_head`.

<a id="p33"></a>

### 33. "A woman in a brown coat over a white shirt" wears a robe, with "coat" and "over" left over

Where: (`people.py`): the last word is what the thing is, so it was a shirt, and the shirt of a woman became a dress. All of the phrase counts now.

<a id="p34"></a>

### 34. "A long green coat" has bare legs under it, and hundreds of new models lie in the hak

Where: (`equipment/armory.py`): the library for armor of an own shape took it, though the game has a coat. What is there goes before what has to be made: `test_a_coat_of_the_game_goes_first`.

<a id="p35"></a>

### 35. "A beggar in rags" ends in "A miscsmall can't be worn there"

Where: (`jobs.py`): the "Rags" of the palette are something to carry. What can't be worn there isn't meant if a library makes such clothes: `test_the_rags_of_the_palette_are_nothing_to_wear`.

<a id="p36"></a>

### 36. A man stands there in the robe of a woman

Where: (`jobs.py`): "Gray Rags" were there already, made for her. An item of the same name only counts if it was made for somebody like the wearer, see `Cut.fitted`: `test_what_was_made_for_a_woman_is_not_for_a_man`.

<a id="p37"></a>

### 37. "KeyError: 'Half-Elf'" for "a half-elf woman in a green coat"

Where: (`people.py`): one of several tables had no row for that race. Tables with the same keys need a test that compares them: `test_every_race_can_be_somebody`.

<a id="p38"></a>

### 38. Twelve villagers are twelve times the same man with bare legs

Where: (`people/crowds.py`, `equipment/plainwear.py`): a copy wore what its blueprint wears, and the palette has hardly any clothes for plain people that cover the legs. They are put together from pieces of the game now, and each of a crowd has other ones. Look at the picture before you take an outfit from the palette. `test_what_a_man_wears_becomes_hers`.

<a id="p39"></a>

### 39. A whole crowd has one face, and its women stand there without a head

Where: (`shelf.py`): a head stands in a file twice, and the game goes by `xAppearance_Head` where it is there. The copies got only the first number. `shelf.another` says of the second one what a library says of the first, for all libraries. `test_a_crowd_is_men_and_women_young_and_old`, and a crowd from before is mended when it changes.

<a id="p40"></a>

### 40. "Cook Marta" and "Old Marta: an innkeeper" are men, "Captain Elsbeth" is an Elsbeth Captain, and a captain without a name a Stranger

Where: (`people.py`, `first_name`, `titled`): a name such as Marta was only looked at when it stood at the very beginning, and Elsbeth not at all, for only the last letter counted. The first word of a name that is no trade, no rank and no age counts now, and a list has the usual names that end otherwise. What the sentence says of somebody always comes first. Tests: `test_a_first_name_tells_a_woman_wherever_it_stands`, `test_a_name_after_a_title`.

<a id="p41"></a>

### 41. "KeyError: ''" or "StopIteration" for every person in a module with tables of its own

Where: (`people.py`): no row of its classes had a name, and a pattern made of no words fits everywhere; or its item palette had no plain clothes, and `next()` had nothing to give. What comes from somebody's own files can be empty: `(?!)` is a pattern that finds nothing, and `next(..., None)` is asked about.

<a id="p42"></a>

### 42. "Fifteen soldiers" became a single one

Where: (`naming.py`, `people.py`): numbers in words ended at ten or twelve, and an unknown one was taken for a part of the name. They go to twenty now; people of one sentence are twelve at most. Tests: `test_numbers_in_words_go_to_twenty`, `test_things.py`.

<a id="p43"></a>

### 43. Who sleeps in one room and works in another only sleeps

Where: (`doing.py`): what counts most was taken, and the other room forgotten. With two places it is meant for the night and for the day.

<a id="p44"></a>

### 44. "Four cooks in the kitchen" are one person called Four, who cooks

Where: (`doing.py`): the same word is what they are and what one of them does. Of several nobody says it with an s at its end.

<a id="p45"></a>

### 45. A kobold with a torch can't be made

Where: (`jobs.py`): its blueprint holds a crossbow, and that needs both hands. What was asked for stays, what came by itself goes, and the answer tells it.

<a id="p46"></a>

### 46. A patrol from one room to another goes around in one of them

Where: (`living.py`): the only floor they knew was that of their own room. Rooms beyond it come as one free spot each, `halls`.

<a id="p47"></a>

### 47. A village has two wells

Where: (`plans.py`): before furniture comes into a room, tiles with things of their own are changed for plain ones, and a well that was planned there went with them, so another one was built. What stands there with a name is no furniture. Test: test_a_well_stays_when_furniture_comes.

<a id="p48"></a>

### 48. "If somebody draws a weapon, the guards say 'Put that away!'" made two more guards

Where: (`reacting.py`, `responding.py`): each line of `make_person` was somebody, and what the line said about when was lost. Reactions are taken out of the sentence before anybody reads who it is, and "the guards" of a line go to those of the lines before, or to those who stand there. "everybody" is all of them. Tests: `test_a_weapon_in_the_hall`, `test_who_somebody_is_stays_in_the_sentence`.

<a id="p49"></a>

### 49. "The guard greets dwarves with 'Well met!'" asked for two dwarves and a well

Where: (`demands.py`, `reacted.py`): every library hears its own nouns, also in what somebody says. The words of a reaction are one demand, heard before all others (`demands.WHOLE`), and stand blank for them. Tests: `test_what_belongs_together_is_heard_by_one`, `test_each_of_the_seven_sentences_is_one`.

<a id="p50"></a>

### 50. "The guards attack anyone who draws a weapon" had them attack everybody

Where: (`reacting.py`): "anyone" was understood, and "who draws a weapon" was left over. Whom somebody attacks is only taken when all the words about them are understood, else it is named as not used. Test: `test_what_happens_and_what_they_do_then`.

<a id="p51"></a>

### 51. "The shop is open from eight to six" gave six people a shop

Where: (`reacting.py`): the line before was "at noon they all come to the long table", and a line without a name goes to the one before. It never goes to everybody now, and a shop goes to a trader. Seen only in the real toolset, for the tests said one sentence at a time. Test: `test_whose_shop_it_is`.

<a id="p52"></a>

### 52. "The guards no longer greet dwarves" was answered with "no reactions any more", though they had others

Where: (`responding.py`): the answer told what was asked for, not what is there. It reads the files before and after now, and names what is gone. Test: `test_what_is_taken_away_is_told`.

<a id="p53"></a>

### 53. "Sleeps at night and works at the field from 6 to 18" never slept

Where: (`reacting.py`): the hours belonged to the longest part before them that made sense, and the night went with it. A part with a night of its own isn't taken for hours. Test: `test_rain_hours_and_the_shop`.

<a id="p54"></a>

### 54. A village square is three tiles wide

Where: (`rooms.py`): it was a room as any other. A square has a side of its own, and gets smaller only if the area is. Test: test_a_square_has_room_for_a_market.

<a id="p55"></a>

### 55. "A smithy" isn't understood outdoors, and a market gets bookcases on the grass

Where: (`rooms.py`, `interiors.py`): no tileset for outside has such a building, and a market was taken for a shop. Both are ground with furniture now. Tests: test_a_smithy_works_under_the_open_sky, test_a_market_has_tables_with_goods.

<a id="p56"></a>

### 56. "A beggar at the inn" stands in the middle of the village

Where: (`doing.py`): only what furniture is called was known as a place. Buildings that do stand there are handed over, `here`. Test: test_a_building_that_stands_there_is_a_place.

<a id="p57"></a>

### 57. Children who play sound like a lute

Where: (`living.py`): "plays" alone means a bard. A child makes music only with a word for it. Test: test_children_who_play_are_no_bards.

<a id="p58"></a>

### 58. "In room 2" is another room than the one the answer called room 2

Where: (`rehearsal.py`, `aurora_mcp.py`): numbers were kept by the toolset's driver only, and each step of a preview has a new one. What a step finds out while it plans goes into the wish, `Rehearsal.rooms`, and into the driver after the yes. Test: test_a_room_keeps_the_number_that_the_user_was_told.

<a id="p59"></a>

### 59. Nobody counts as of the same kind although only the head differs

Where: (`levels.py`): a head stands in a file twice, as `Appearance_Head` and as `xAppearance_Head`. Compare real files of the toolset before you list fields; the same test holds both.

<a id="p60"></a>

### 60. Two guards of the same level and values have different feats, or a guard of level 3 epic ones

Where: (`levels.py`, `jobs.py`): the toolset's Levelup Wizard chooses at random. `levels.Feats` puts the first ones there that the game's package for the class recommends and feat.2da allows; all other fields are the same each time. People of one kind get a copy of the first one's levels. With a template the wizard's choice stays, for nobody can tell its feats from those of the template. `test_feats_of_levels_are_allowed_and_always_the_same`, `test_the_window_gives_the_same_levels_only_once`.

<a id="p61"></a>

### 61. Two guards walk to one post, and a door stands without one

Where: (`living.py`): the game finds the posts and rounds of somebody by the tag. The last of several had kept the one that the palette gives, and the next one from the palette has it, too. Each of several gets a tag of their own; `test_whoever_comes_later_gets_nobody_elses_post`.

<a id="p62"></a>

### 62. Four guards are four times the same man

Where: (`people.py`): copies are as their blueprint. `Folk.another` gives each a head of their own.

<a id="p63"></a>

### 63. Rooms of a new tileset have walls of 6 m, or 90 triangles a tile where the game has 200

Where: (`tilesets.py`): nobody had said what is usual. `compared` names the game's nearest tileset with its measures and asks; it changes nothing, `test_a_new_tileset_is_told_beside_one_of_the_game`.

<a id="p64"></a>

### 64. A new monster wasn't made because nobody had said what it moves like

Where: (`monsters.py`): one had to know the game's own label, `Dog_Wolf`. The nearest creature is now taken from its name and told; adjectives choose none, `test_the_nearest_creature_lends_its_bones`.

<a id="p65"></a>

### 65. Who shall be naked wears the outfit of a commoner

Where: (`people.py`): nothing said and nothing wanted are two things.

<a id="p66"></a>

### 66. The door of a small bedroom is locked

Where: (`living.py`): a room of one tile was taken for no room. Only a door with nothing behind it is locked.

<a id="p67"></a>

### 67. Somebody who "sweeps between the table and the fireplace" stands at a wall, and no word tells it

Where: (`company.py`): two places were only read for a patrol. Both ends count for whatever somebody does; `test_who_is_between_two_things_stands_there`.

<a id="p68"></a>

### 68. A queen sits on a bench at the wall, 12 m away from her king

Where: (`company.py`): the throne is his, and the next free seat counted, however far it is. Now she stands beside him, and the answer says how a second throne comes there; `test_a_queen_stays_beside_her_king`.

<a id="p69"></a>

### 69. A second copy of somebody with a name walks to the post of the first

Where: (`jobs.py`): both have the tag of the blueprint, and the game finds posts by it. `place` gives the copy a tag of its own if a post hangs on it; `test_a_second_one_from_the_palette_gets_no_post_of_the_first`.

<a id="p70"></a>

### 70. A cloak or a suit that gets another color has lost its magic, its price and its tag

Where: (`equipment/tailor.py`): the same name again made it anew from the one of the game. What somebody may have given it stays now (`GIVEN`). Its tag was that of what it was made from, so a script found both. `test_another_color_takes_nothing_away`.

<a id="p71"></a>

### 71. "A king in royal robes" wears the robe of a conjurer, though his own one was made

Where: (`equipment/armory.py`, `wardrobe.py`): its file was called `robe`, and that word means a thing of the game. A name of one such word gets a "my" before it: `wardrobe.unmistakable`, `test_a_file_name_is_no_word_of_the_game`.

<a id="p72"></a>

### 72. "Dark red" for a cloak with a name is refused, or the cloak has lost its hood and its trim

Where: (`equipment/tailor.py`, `equipment/cloaks.py`): make_thing says that the same name changes that thing, and only the sentence was looked at. "A dark green cloak" is a plain one, and the colors of the old one were read from its name, though "Watch Cloak" tells none. The sentence is read now as if it was said to whoever wears the thing, and what isn't said is taken from the item: `test_a_color_is_enough_for_a_thing_with_a_name`.

<br>

<div align="center">

⬅️ [Pitfalls: The user's words](Pitfalls-The-user-s-words)  ·  🏠 [Home](Home)  ·  [Pitfalls: A place, and who and what is in it](Pitfalls-A-place-and-who-and-what-is-in-it) ➡️

</div>
