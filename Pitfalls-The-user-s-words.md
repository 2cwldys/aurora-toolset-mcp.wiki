<img src="images/header-Pitfalls-The-user-s-words.svg" alt="Pitfalls: The user&#x27;s words: 84 things that went wrong once, and what keeps them away" width="100%">

84 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. [The next wish undid the hall that was just made](#p1)
2. ["No", "wait" and "what did you just do?" let it go on](#p2)
3. [What was written before the stop answered it](#p3)
4. [An agent answered by waiting](#p4)
5. [Only a click counted, and there was nothing to click](#p5)
6. [The second press of Ctrl+Alt+End did nothing](#p6)
7. [The agent's program was started again, and knew nothing of the stop](#p7)
8. [It could not be taken back, and the stop was over all the same](#p8)
9. [An answer that nobody got](#p9)
10. [The key was pressed, and a large area was planned to its end](#p10)
11. [The card covered what it asks about](#p11)
12. [A page that was opened later showed no question](#p12)
13. [One step was named, and three went back](#p13)
14. ["yes: button" counted no longer for a moment](#p14)
15. [The innkeeper's daughter was gone as soon as his wife stood "beside him"](#p15)
16. ["A jester juggles before them", and he juggled in the middle of the room](#p16)
17. [Two guards were one guard called Two](#p17)
18. ["Not used: 'loyal'", as if the king's servants lacked something](#p18)
19. ["Two guards stand beside the thrones" were two of the four servants before them](#p19)
20. ["Two guards, a cook and a merchant with her daughter" had women at the door and a man with a daughter](#p20)
21. [The king's wife was gone as soon as two of his servants did something else](#p21)
22. [Several sentences in one line made one person](#p22)
23. ["The king" was not found when he is King Aldric](#p23)
24. [Two guards in a second area had nothing to do](#p24)
25. [What several do was understood of one alone](#p25)
26. [The merchant with a daughter became a man](#p26)
27. ["King Aldric, an old king and Queen Mira" was one person](#p27)
28. ["An old man at the table" was called Old Table](#p28)
29. ["Servants pour wine for the king" was a king](#p29)
30. [A group in one word was one person called Couple or Mob](#p30)
31. [A list that ends in "with" fell together](#p31)
32. ["The guards in red cloaks" added a guard beside the two who stood there](#p32)
33. ["His loyal servants" were one servant](#p33)
34. [Somebody with a verb was nobody](#p34)
35. [Whoever came after "the king sits on his throne" was lost](#p35)
36. ["The king and the queen" was a king alone](#p36)
37. ["The first is a kitchen, the last a treasury" hardly ever comes out in a plan with ten rooms](#p37)
38. [An altar in the last chamber makes a temple of the whole keep](#p38)
39. ["Two guards in the last chamber" makes one more chamber, and no guards](#p39)
40. [What one sentence set is gone after the next](#p40)
41. ["More dangerous" doubled the loot](#p41)
42. [Half of a long wish is missing, and nobody says so](#p42)
43. [A second wish in the same sentence is lost](#p43)
44. [A word that people leave out is gone when a sentence is taken apart](#p44)
45. [A wish for one room changes the whole area](#p45)
46. [All traps lie behind the entrance](#p46)
47. ["The king is there", and it is his guard](#p47)
48. [A king's dining hall is no dining hall, and a hall full of plates holds no food](#p48)
49. ["Cook: work at the stove", and he stands at the fireplace of the king's hall](#p49)
50. [Each step takes seven seconds longer](#p50)
51. [A choice "is there" because some talk has two answers](#p51)
52. ["From the first chamber to the last" ends in the first one](#p52)
53. ["A drunk at the bar, a cook at the stove" is one person](#p53)
54. ["A table and two chairs" are four chairs](#p54)
55. ["The big iron chest" isn't there, although the Iron Chest is](#p55)
56. ["Along the walls" is looked for as a room](#p56)
57. ["In the last chamber" is told as not used, and everybody stands in the middle of the area](#p57)
58. [A small word is told as one that nobody could use](#p58)
59. [One person becomes two](#p59)
60. ["She says 'Eat!'" makes a man](#p60)
61. [The first word that sounds like a place wins](#p61)
62. [One sentence about five things is kept as one](#p62)
63. ["/fast" is taken for the answer to a question](#p63)
64. [A pattern never fits](#p64)
65. [A weapon that shines, or glows faintly in blue, has no light](#p65)
66. [Words of the user swallow what comes after them](#p66)
67. [Dozens of previews stand as "Not made yet"](#p67)
68. [The page for the phone says "show me X", and that leads nowhere](#p68)
69. [Own races, classes, feats and tables stand nowhere](#p69)
70. [The agent says that the phone plays a sound](#p70)
71. [A sound of the game would go to the phone](#p71)
72. [A dialog is closed, opened again, and has forgotten where it came from](#p72)
73. [The list on the phone lacks the preview that was just made](#p73)
74. ["Show me the conversation Ann" makes a person called that](#p74)
75. [An area is called {'id': '64324'}](#p75)
76. [Something that was just written into a scene is gone again](#p76)
77. [An older preview counts as the newest, now and then](#p77)
78. [The search says that there is nothing, and there is](#p78)
79. [A tag that was removed comes back](#p79)
80. ["crows now and then" becomes two things, "crows now" and "then"](#p80)
81. [What one tool can't use is lost, although another could](#p81)
82. ["The deeper the harder" gave traps in any order](#p82)
83. ["A knight in spiked black plate with a sword" wears the plate of the game](#p83)
84. [A knight "in runed steel plate" wears the plate of the game, dyed, and "a jeweled longsword" is a plain one](#p84)

<a id="p1"></a>

### 1. The next wish undid the hall that was just made

Where: (`local_agent/agent.py`): after a yes, every line of the user went along with `resume` as an answer to a stop that there never was, and "the player shall bring it back" was read as "take it back". Their line goes along only after a stop. `held.meant` looks at how a sentence begins, and what it doesn't know is something else: nothing is taken back in doubt. Tests: `test_a_wish_takes_nothing_back`.

<a id="p2"></a>

### 2. "No", "wait" and "what did you just do?" let it go on

Where: (`held.py`, `meant`): whatever was said ended the stop. Now each of these is a word of its own that ends nothing: the agent answers, and stays stopped. Of two words the more careful one counts, whoever heard them (`both`).

<a id="p3"></a>

### 3. What was written before the stop answered it

Where: (`inbox.py`, `take(since=...)`): a line from `tell.cmd`, or typed ahead in the local agent's window, lay there and was heard first. Only what came after the stop is an answer to it. All else is still told, as a wish. Neither is `tell.cmd` a click: any program can call it.

<a id="p4"></a>

### 4. An agent answered by waiting

Where: (`held.py`, `Hurry.heard`): the seconds in which nobody can have answered ran from the stop, and `resume` itself waits for a while. Whoever called it twice was believed. They run anew from each refusal. For a preview they run from the moment it is on the page, not from the moment it began to be drawn.

<a id="p5"></a>

### 5. Only a click counted, and there was nothing to click

Where: (`aurora_mcp.py`, `waits_for_word`, `waits_for_yes`): after three made-up answers a chat is no way out any more, but no page had been opened, for the usual way needs none. The third time the page opens, and the refusal speaks of the button only.

<a id="p6"></a>

### 6. The second press of Ctrl+Alt+End did nothing

Where: (`panic.py`): somebody pressed *Go on*, saw what it did and pressed again, but the first press was still counted as the same one. Each time the keys go down it is a new stop, and what was said until then counts no longer. Where nothing was stopped there is no tone either.

<a id="p7"></a>

### 7. The agent's program was started again, and knew nothing of the stop

Where: (`held.py`, `Stop.look`): some programs start their servers anew by themselves. A stop lies in a file of its own in `agent_data/stopped`, locked by the program that stands still. Can the next one lock it, the first has ended, and it takes its place. After a day it is over.

<a id="p8"></a>

### 8. It could not be taken back, and the stop was over all the same

Where: (`aurora_mcp.py`, `resume`): the word was used up before it was done. First the work, then the end of the stop, and the word stays until then.

<a id="p9"></a>

### 9. An answer that nobody got

Where: (`aurora_mcp.py`, `unheard`): a program that waits a minute for a tool gave up while the user thought. They pressed the button, and the agent heard "Ready.". What they said is told once more, until something else is called.

<a id="p10"></a>

### 10. The key was pressed, and a large area was planned to its end

Where: (`progress.py`, `ENDS`): only what clicks looked at the key. Each line about how far it is looks at it now, at most once a second, so a long step only has to say how far it is.

<a id="p11"></a>

### 11. The card covered what it asks about

Where: (`page.js`, `lookfirst`): it lay over the room, and the button to *Everything* was hidden below it, but whether a step goes back can only be said by somebody who sees it. *Look first* makes it small. Test in a real browser: `page_card.mjs`.

<a id="p12"></a>

### 12. A page that was opened later showed no question

Where: (`server.mjs`, `pageserver.py`): a new page got the last line that was sent, and that was a scene by then. Scene and question are kept apart, and each new page gets both. A change to one of the two servers belongs into the other, too.

<a id="p13"></a>

### 13. One step was named, and three went back

Where: (`held.py`, `Step.told`): what isn't saved in between lies in one file with what came before. All of it is named, also what the user had done in the toolset by hand and not saved.

<a id="p14"></a>

### 14. "yes: button" counted no longer for a moment

Where: (`settings.py`, `Unread`): another program held `settings.txt`, so it was read as empty, and the next setting that was kept wrote the usual choices over it. A file that can't be read is asked again, then the stricter choice counts, and nothing is written into it.

<a id="p15"></a>

### 15. The innkeeper's daughter was gone as soon as his wife stood "beside him"

Where: (`whereto.py`): "him" counted as one more person, so "and their daughter" seemed to go on about that one. A word such as him or them brings nobody new, and "a crown on him" is no person.

<a id="p16"></a>

### 16. "A jester juggles before them", and he juggled in the middle of the room

Where: (`libraries/people/groups.py`): each line is read alone, and there nobody knows who "them" is. `Told.whom` puts "the guests" there. If two lines in a row say "him", both mean the same one: "a jester dances before him, two guards stand behind him".

<a id="p17"></a>

### 17. Two guards were one guard called Two

Where: (`libraries/people/people.py`): "Marta sits at the table" gives a name, and so did "Two guards stand there", for "guards" is also what Marta does. A number, "the", "every" or "loyal" is no name, and "guards stand" is two words for people: `are_guards`.

<a id="p18"></a>

### 18. "Not used: 'loyal'", as if the king's servants lacked something

Where: (`libraries/people/people.py`): nobody can see what somebody is like. Such words stand in `CHARACTER`, and the answer says that they can show only in what somebody says.

<a id="p19"></a>

### 19. "Two guards stand beside the thrones" were two of the four servants before them

Where: (`libraries/people/groups.py`): guard and cook are also what somebody does, so "two guards" read like "two guard". Several do it without an s and one does it with one: "two guard the door", "one guards the door".

<a id="p20"></a>

### 20. "Two guards, a cook and a merchant with her daughter" had women at the door and a man with a daughter

Where: (`libraries/people/people.py`): "her" went to the first of the list. `hers` looks at whoever stands right before it.

<a id="p21"></a>

### 21. The king's wife was gone as soon as two of his servants did something else

Where: (`libraries/people/groups.py`): "the king, his wife and his four servants" became "the king, his wife", and a comma alone joins what one person is. A list that loses its last one needs its "and" back: `Told.ended`.

<a id="p22"></a>

### 22. Several sentences in one line made one person

Where: (`libraries/people/groups.py`): "The king sits on his throne. Two guards stand at the door." was a king with the rest left over. `Told.sentences` reads them as a story: a sentence goes on about somebody who was told of, about a part of them ("two of them", "the others"), or begins somebody new. With `name=` all of it stays about that one.

<a id="p23"></a>

### 23. "The king" was not found when he is King Aldric

Where: (`whereto.py`): the rule for looks compared whole names, and the one for deeds was better. There is one rule for both now, `meant_by`, and `those_said` for a whole line. If "the guard" may be one of two, one more is made, and the answer says why.

<a id="p24"></a>

### 24. Two guards in a second area had nothing to do

Where: (`aurora_mcp.py`): their blueprint was there already, so this was taken for a change of looks, and they stood in the middle of the hall. What counts is whether any of them stand in that area.

<a id="p25"></a>

### 25. What several do was understood of one alone

Where: (`libraries/life/doing.py`): the patterns knew "pours" and "plays", and not "servants pour" and "two bards play". So they stood there, and the answer said "Not used". The other form counts only behind several people: "guests with bread and drink" carry it.

<a id="p26"></a>

### 26. The merchant with a daughter became a man

Where: (`libraries/people/people.py`): "her" was all that said so, and it went with the daughter into a line of its own. `hers` puts "female" before the trade first.

<a id="p27"></a>

### 27. "King Aldric, an old king and Queen Mira" was one person

Where: (`libraries/people/people.py`): behind a name and who that is, only "a" and a number began somebody else. Another name and "her husband" do, too.

<a id="p28"></a>

### 28. "An old man at the table" was called Old Table

Where: (`libraries/people/people.py`): where no table stands, the place stays in the sentence, and a word that nobody knew became the name. Only words before the place can be a name now. "Table" is told as not used.

<a id="p29"></a>

### 29. "Servants pour wine for the king" was a king

Where: (`libraries/people/people.py`): the last trade in a sentence counted, wherever it stood, so "a cook for the king" was one, too, and "a farmer feeds a wolf" was a wolf. `who_ends` finds where the words end that say who somebody is: before what they do, and before where they are. "A smith" behind "who works as" still counts.

<a id="p30"></a>

### 30. A group in one word was one person called Couple or Mob

Where: (`libraries/people/groups.py`): couple, family, crowd, gang, crew and court stand in tables there, with who they are. One more word is one more entry.

<a id="p31"></a>

### 31. A list that ends in "with" fell together

Where: (`whereto.py`): in "a nobleman, a noblewoman and two children with their servants" the last joint was "with", so the comma counted as in "an old man, a farmer", which is one person. Any "and" behind the comma makes it a list.

<a id="p32"></a>

### 32. "The guards in red cloaks" added a guard beside the two who stood there

Where: (`aurora_mcp.py`): "the" was read as "a". Whoever stands in that area under this name is meant, and gets the cloak. In another area it is somebody else, or a second inn would dress the innkeeper of the first.

<a id="p33"></a>

### 33. "His loyal servants" were one servant

Where: (`libraries/people/people.py`): only numbers made several. A plural without a number is three now, and the answer says how to get more.

<a id="p34"></a>

### 34. Somebody with a verb was nobody

Where: (`libraries/people/people.py`): "an old woman sells bread" was refused as a thing, for the bread was all that the sentence seemed to be about. A being with what it does behind it is somebody. "The guard towers" and "a knight statue" are still things.

<a id="p35"></a>

### 35. Whoever came after "the king sits on his throne" was lost

Where: (`libraries/people/people.py`): "on his" was taken for a picture on clothes, as in "a dragon on his robe", so the king was nobody, and a line is split only behind somebody. Now it depends on what stands behind "on his": something that is worn, or not.

<a id="p36"></a>

### 36. "The king and the queen" was a king alone

Where: (`whereto.py`): a line was split only before a number or "a", so "the queen", "his squire" and "loyal servants" fell away, some of them without a word. `whereto.People` splits before "the", "his" and a plural, too. It leaves a line whole that is about others already: "the guard follows the king and the queen".

<a id="p37"></a>

### 37. "The first is a kitchen, the last a treasury" hardly ever comes out in a plan with ten rooms

Where: (`rooms.py`): which one is the last is known only when all passages are there, and one plan in ninety has both by chance. Rooms on the same ground trade their places (`Draft.trade`), and stairs count when the plans are compared. If no plan has it, that is told.

<a id="p38"></a>

### 38. An altar in the last chamber makes a temple of the whole keep

Where: (`interiors.py`): what the rooms without a name are was read from all of the words. Now only what is said about the whole place counts there (`Kind.whole`), and what is said about one room tells what that one is (`HINTS`): with a throne it is the throne room.

<a id="p39"></a>

### 39. "Two guards in the last chamber" makes one more chamber, and no guards

Where: (`rooms.py`): every word for a room counted as a room to be built, also in "in each chamber", "in the kitchen" and "from chamber to chamber", and what should be there was lost without a word. `phrases.py` first says which room a part is about, and what nobody can place is told. Tests: `test_a_place_in_the_words_is_no_room_more`, `test_everything_comes_into_the_room_it_was_said_for`.

<a id="p40"></a>

### 40. What one sentence set is gone after the next

Where: (`grading.py`, `rising.py`): the last chamber was made for level 8, and "one more trap in each room", without a level, made it as easy as the others again. What a sentence decides about a part of an area is written down with the area, and a later sentence that doesn't speak of it keeps it.

<a id="p41"></a>

### 41. "More dangerous" doubled the loot

Where: (`grading.py`): "more" was read as "more loot", whatever stood behind it. A word that only says how much belongs to the word behind it: read both together.

<a id="p42"></a>

### 42. Half of a long wish is missing, and nobody says so

Where: (`demands.py`): a wish of three sentences holds thirty demands, and a small model kept those of the first. `demands.heard` takes them from the wish itself, only in the user's words, and what no library understands stays in the list as open. Test: `test_what_no_library_hears_stays_in_the_list`.

<a id="p43"></a>

### 43. A second wish in the same sentence is lost

Where: (`grading.py`, `snares.py`): "fit for level 5, but the last chamber for level 8" gave all of it one level, "fit for level 5 and put two traps in the hall" only set the traps, "two traps without gas" none, and "level 5 and 3 traps" was level 4. A sentence is read clause by clause, each with its own rooms, level and number, and what a reader has not used goes on to the next one (`Said.rest`).

<a id="p44"></a>

### 44. A word that people leave out is gone when a sentence is taken apart

Where: (`snares.py`): "two traps in the hall, one at the entrance of room 5" was read for each level on its own, and "one at the entrance" was no trap any more, but made room 5 the only one with loot. `in_full` writes the word in before anything is split. And "on the way to room 6" lies in other rooms, so it is not about room 6 (`its_rooms`).

<a id="p45"></a>

### 45. A wish for one room changes the whole area

Where: (`roomsense.py`): "make the kitchen harder" in a keep without a kitchen made all of it harder, for a word that nobody knew was simply left out. A room that isn't there is told, and nothing is changed: `numbered(…, anywhere=True)`.

<a id="p46"></a>

### 46. All traps lie behind the entrance

Where: (`snares.py`): the narrowest spot comes first, and in a corridor every spot is as narrow as the next, so the nearest ones won. `shared_out` cuts the way into as many parts as there are traps.

<a id="p47"></a>

### 47. "The king is there", and it is his guard

Where: (`proof.py`): a word that stands somewhere in a name, or in the sentence that somebody was made from, is not yet who was asked for. "The King's Guard" and "a maid who serves the king" are no kings, and "no guards" is only right if none is there. What no file can tell counts as open. Tests: `test_a_kings_guard_is_no_king`, `test_how_many_are_there`.

<a id="p48"></a>

### 48. A king's dining hall is no dining hall, and a hall full of plates holds no food

Where: (`fittings.py`): one throne made it a throne room, and a plate with stew is called a plate. A room is what stands in it, a thing also what else it goes by. Before a check says that something is missing, try it on a scene that was seen to be right. Tests: `test_a_room_is_what_stands_in_it`, `test_names_that_say_it_in_another_way`.

<a id="p49"></a>

### 49. "Cook: work at the stove", and he stands at the fireplace of the king's hall

Where: (`living.py`): what stands in for a stove counted as much as the stove itself, because most of the others were in that room. The count of the wish found it. Test: `test_servants_come_to_the_king_and_a_cook_stays_in_the_kitchen`.

<a id="p50"></a>

### 50. Each step takes seven seconds longer

Where: (`demands.py`): each of thirty checks read the same area file again, and it is counted after each call. Checks read with `demands.opened`, which keeps a file until it changes. Test: `test_a_file_is_read_once_for_all_checks`.

<a id="p51"></a>

### 51. A choice "is there" because some talk has two answers

Where: (`deeds.py`): "the king lets him go or not" was found in a talk about supper, and by the word "not". A check says "there" only for what it has seen; what only a reader can tell stays open. Try each new check on a scene without the thing as well. Test: `test_what_a_talk_is_about`.

<a id="p52"></a>

### 52. "From the first chamber to the last" ends in the first one

Where: (`roomsense.py`): people leave out what they have just said. `spelled_out` says it in full, "to the last chamber", before a sentence is taken apart. "To the last king" is no room: what comes behind decides.

<a id="p53"></a>

### 53. "A drunk at the bar, a cook at the stove" is one person

Where: (`whereto.py`): a comma mostly tells more about the same one, "an old man, a farmer". If each part has a place of its own, they are two.

<a id="p54"></a>

### 54. "A table and two chairs" are four chairs

Where: (`interiors.py`): a new table brings chairs along, and then nobody misses the two. Who names a number means all of them: first the table with so many, then the rest.

<a id="p55"></a>

### 55. "The big iron chest" isn't there, although the Iron Chest is

Where: (`whereto.py`): people say more than a name has. Words before the name may be left out, first of all none.

<a id="p56"></a>

### 56. "Along the walls" is looked for as a room

Where: (`housing.py`): which room it is and how something lies in it are two things. `furniture.LIES` takes the second one out first.

<a id="p57"></a>

### 57. "In the last chamber" is told as not used, and everybody stands in the middle of the area

Where: (`roomsense.py`): what only the area can tell is no pattern for each reader of a sentence. The engine puts the number in, "in room 5", before anybody reads it, and all of them know numbers.

<a id="p58"></a>

### 58. A small word is told as one that nobody could use

Where: (`people.py`): "Not used: 'in'" makes a small model try again. What means nothing alone stands in one list, `IDLE`, for all readers of a sentence.

<a id="p59"></a>

### 59. One person becomes two

Where: (`people.py`): "King Aldric, an old king with a white beard" is a name, and then who that is.

<a id="p60"></a>

### 60. "She says 'Eat!'" makes a man

Where: (`dialogs.py`): the line to say was taken out together with the word before it. Only the line goes, the rest tells who it is.

<a id="p61"></a>

### 61. The first word that sounds like a place wins

Where: (`insides.py`): "the street before the tavern" was built as a tavern, a harbor tavern as a harbor. What stands before, behind and outside of something decides.

<a id="p62"></a>

### 62. One sentence about five things is kept as one

Where: (`worlds.py`): take it apart where it begins to tell of something else.

<a id="p63"></a>

### 63. "/fast" is taken for the answer to a question

Where: (`agent.py`): a command is one everywhere, also while something is asked.

<a id="p64"></a>

### 64. A pattern never fits

Where: (`people.py`): `\\d` in a raw string looks for a backslash. Try each new pattern with a sentence that has to fit.

<a id="p65"></a>

### 65. A weapon that shines, or glows faintly in blue, has no light

Where: (`smithy.py`): only a few words in one order were known as light. The words for a light, its color and its strength are read apart from each other now; `test_light_is_meant_however_it_is_said`.

<a id="p66"></a>

### 66. Words of the user swallow what comes after them

Where: (`phonetags.py`): quotes come bent from a phone and masked from JSON, and the next quote of the JSON looks like one of theirs. Words in a line for a program stand in braces, and braces are taken out of them. Test: `test_a_line_is_understood_however_it_comes`.

<a id="p67"></a>

### 67. Dozens of previews stand as "Not made yet"

Where: (`switcher.py`, `previews`): every look at the same area is a preview of its own, and only the last one still means anything. An earlier one, or one that was made since, is a group behind the others and says which came after it.

<a id="p68"></a>

### 68. The page for the phone says "show me X", and that leads nowhere

Where: (`phone/index.html`, `phone.py`): it has no way back to the PC, so whatever can be read has to be on it. All texts lie in one file of their own (`read-*.js`), which is loaded with the first tap, so that the page itself opens quickly. `reading.js` draws them there as at the PC.

<a id="p69"></a>

### 69. Own races, classes, feats and tables stand nowhere

Where: (`libraries/rules/rulelist.py`): only what has a look came into the list. What a library makes, it lists itself (`switcher.SHOWS`), with `text` if it is read; the engine knows none of them.

<a id="p70"></a>

### 70. The agent says that the phone plays a sound

Where: (`aurora_mcp.py`, `played`): nothing plays there. In mobile mode the answer of a tool speaks of the phone, never of the page at the PC.

<a id="p71"></a>

### 71. A sound of the game would go to the phone

Where: (`soundlist.py`, `clips`): one that was made into a loop lies in the user's own hak like all others. Only what the hak says is free, or `own.json` of the library says is made here or the user's, leaves the computer. What nobody knows stays.

<a id="p72"></a>

### 72. A dialog is closed, opened again, and has forgotten where it came from

Where: (`phone/index.html`, `card`): `close` is told later, when it is open again. What has to be fresh is set when it opens.

<a id="p73"></a>

### 73. The list on the phone lacks the preview that was just made

Where: (`switcher.py`, `whole`): the list is written by a thread, and the page for the phone doesn't wait for it. Whoever needs all of it asks for `whole()`.

<a id="p74"></a>

### 74. "Show me the conversation Ann" makes a person called that

Where: (`aurora_mcp.py`, `shown_of_list`): `preview` knew only things with a look by their name. Whatever the list on the page has, it is asked for with exactly the words that the page tells the user (`switcher.called`), and `Switcher.named` understands them. A plain wish such as "wolves" stays a wish.

<a id="p75"></a>

### 75. An area is called {'id': '64324'}

Where: (`switcher.py`, `About.read`): in modules of the game a name may be only a number of its list of texts. `palette.spoken` reads both.

<a id="p76"></a>

### 76. Something that was just written into a scene is gone again

Where: (`flags.py`, `WRITES`): the page sent its tags at the same moment, and both had read the file before either wrote it. Reading and writing are one step now. Change a scene only with `flags.changed`.

<a id="p77"></a>

### 77. An older preview counts as the newest, now and then

Where: (`flags.py`, `changed`): the file that was written last is the newest one, and Windows gives two quick writes the same time. Each write is later than the one before now. What is only added to a preview, such as the list of what was asked for, says `newest=False`.

<a id="p78"></a>

### 78. The search says that there is nothing, and there is

Where: (`switcher.js`, `hits`): it only showed the open tab. While words stand in the field, the hits of all tabs are shown under the names of their tabs.

<a id="p79"></a>

### 79. A tag that was removed comes back

Where: (`phonetags.py`): the store of the page says all its tags with every message. What was read once is remembered and skipped, unless it is different.

<a id="p80"></a>

### 80. "crows now and then" becomes two things, "crows now" and "then"

Where: (`rooms.py`): the words for rooms were cut at each "and". Look for sayings that hold the word at which you cut; `test_a_sound_that_the_engine_cannot_use_is_made_here`.

<a id="p81"></a>

### 81. What one tool can't use is lost, although another could

Where: (`aurora_mcp.py`): loot in the words for a hall was only named as not understood. A library says with `takes` what is its own; `test_what_the_engine_cannot_use_goes_to_this_library`.

<a id="p82"></a>

### 82. "The deeper the harder" gave traps in any order

Where: (`snares.py`): a part of a sentence that a reader does not know was passed over without a word. Now they are sorted by harm along the way, and "never on the way in" keeps more ground free. (Test: test_the_deeper_the_harder.)

<a id="p83"></a>

### 83. "A knight in spiked black plate with a sword" wears the plate of the game

Where: (`armory.py`): a sword is also a sign of ours for the chest, so the armor was about a sword, and then it was no armor. "With a ragged cloak and a sword" had the sword on the cloak and nothing in the hand, "with blue eyes" an eye on the chest. What somebody can also hold, wear or have is an emblem only where the words say so (`is_theirs`); new signs of that sort belong into `BESIDE`.

<a id="p84"></a>

### 84. A knight "in runed steel plate" wears the plate of the game, dyed, and "a jeweled longsword" is a plain one

Where: (`armory.py`, `smithy.py`): our own names say "Runed", "Jeweled" and "Gold Trimmed", and nobody had looked whether these words are understood when somebody says them back. Tests give each name back to the library that made it; `paintbox.RUNED` is the one list of such words for runes.

<br>

<div align="center">

⬅️ [Pitfalls: Models from Blender](Pitfalls-Models-from-Blender)  ·  🏠 [Home](Home)  ·  [Pitfalls: People and their things](Pitfalls-People-and-their-things) ➡️

</div>
